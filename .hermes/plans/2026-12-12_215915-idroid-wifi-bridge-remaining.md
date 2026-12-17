# iDroid Wi-Fi köprüsü — kalan işler planı

> **Plan only.** Bu dosya yazılırken kod değiştirilmedi, build/install/test çalıştırılmadı.

**Goal:** iOS'ta Wi-Fi açıldığında sabit **“ANDROID”** ağının görünmesi, bağlı duruma
gelmesi (spinner değil, checkmark) ve host'un internetini kullanması; Wi-Fi kapatıldığında
iOS'un tamamen offline kalması. Host interneti Wi-Fi, cellular veya Ethernet üzerinden
gelebildiğinde de aynı davranış korunmalı.

**Architecture:** Gerçek bir iOS Wi-Fi sürücüsü yok. Mevcut `kernel/wifi.cpp` köprüsü,
Android'in bağlantı durumunu shared arena'da tutuyor; `wifid`/configd/Settings'e
`IO80211Controller` + `IO80211Interface` ve `SIOCGA80211`/`SIOCSA80211` ioctl'leriyle
görünüyor. Veri yolu değişmiyor: guest `connect()` çağrıları Android soketlerine proxy'leniyor.
Offline modu, guest Wi-Fi güç durumu ile host bağlantısını birleştirip `connect`/`sendto`
kapısında `ENETDOWN` döndürerek uygulanıyor.

**Tech Stack:** C++20 (`ikernel`), Android Java (`dev.idroid.panel`), Darwin ABI/IOKit/
Apple80211, `wifid`, `configd`, `SpringBoard`, adb + OCR ile UI doğrulama.

---

## 1. Mevcut durum (başlangıç noktası)

| Öğe | Durum |
| --- | --- |
| Branch | `wifi-bridge` |
| Base | upstream **v0.6** `bb5e85d` (fast-forward; ek merge commit'i yok) |
| Yerel değişiklikler | **Commit edilmedi**, staged: 15+ dosya (aşağıda) |
| Branch yedeği | `build/wifi-bridge-backup/wip.patch` (74 KB) |
| Kurulu APK | `0.6-dirty` (versionCode **310**) — cihazda kurulu |
| Firmware root | **23 GB**, korunuyor |
| GPU | `gpu-host` ayakta; `abort_with_payload` / `Metal failed` / `rt-refused` = 0 |
| Wi-Fi köprüsü | `files/wifi.sock` var; `--wifi-socket` ikernel'e geçiyor |
| Wi-Fi log | `wifi: on, associated, ssid="ANDROID", ip=192.168.0.11` |
| `wifid` | Çalışıyor (guest process'ler `libikernel.so` görünür; `/proc/*/cmdline` ile doğrulanır) |
| Settings | Wi-Fi açık, **ANDROID** görünüyor, açık ağ; ancak **spinner**, checkmark yok |
| Test edilmedi | Safari/App Store internet, Wi-Fi off → offline, tekrar on → geri dönüş |
| v0.6 notu | Upstream'de Wi-Fi ile ilgili yeni bir çalışma yok; bizim köprü hâlâ gerekli |

### Bilinen blokaj

`wifid` Wi-Fi'yi açtığında **`ASSOCIATE` (type 20)** gelmiyor; bunun yerine özel
`SIOCSA80211` set türleri geliyor. Gözlenenler:

`470`, `471` (len=1), `473` (len=4), `481`, `482`, `483`, `485`, `489` (len=16),
`496` (len=16), `512`, `531` (len=6), `564` (len=33), `572` (len=12), `582` (len=4),
ayrıca `SCAN_REQ=10` ve boot'ta `POWER=19 val=0`.

Sonuç: ağ listede görünüyor ama iOS bağlantıyı tamamlamıyor; spinner kalıyor.

### Şu anki geçici davranış (dikkat)

`kernel/wifi.cpp` içinde `SCAN_REQ` geldiğinde `set_guest_power(1)` çağrılıyor. Bu,
Wi-Fi kapalıyken `wifid` tarama yaparsa köprüyü yanlışlıkla **online** yapabilir. Planın
5. görevi bunu `POWER` / `SIOCSIFFLAGS` tabanlı hale getirmek.

### Alınmış kararlar

| Karar | Seçim |
| --- | --- |
| SSID | Sabit **“ANDROID”** (host'un gerçek SSID'si gösterilmez) |
| Offline | iOS Wi-Fi kapatınca **tüm guest interneti kapalı** |
| Host transport | Wi-Fi / cellular / Ethernet fark etmeksizin host'ta internet varsa “ANDROID” |
| Ağ güvenliği | Açık ağ (`cap=0x0421`, RSN IE yok) — şifre sorulmasın |
| Commit | Kullanıcı açıkça istemedikçe commit yok |
| Upstream | Duplicate PR yok; #235'e kanıt/yorum veya merge sonrası follow-up |

---

## 2. Kabul kriterleri

Aşağıdakilerin **hepsi** cihazda doğrulanmadan iş “bitti” sayılmaz:

- [ ] Wi-Fi açılınca Settings'te **ANDROID** görünüyor ve **checkmark/connected** durumunda;
      spinner kalmıyor.
- [ ] Safari veya App Store gerçekten içerik yüklüyor (host interneti).
- [ ] Wi-Fi kapatılınca yeni internet isteği başarısız (`ENETDOWN`/bağlantı hatası);
      ANDROID kayboluyor veya “Not Connected” oluyor.
- [ ] Wi-Fi tekrar açılınca bağlantı geri geliyor.
- [ ] Wi-Fi kapalıyken loopback, lockdownd, yerel servisler ve IPC çalışmaya devam ediyor.
- [ ] Host cellular/Ethernet üzerindeyken de “ANDROID” görünüyor ve internet çalışıyor.
- [ ] `ikernel.log`/`gpu-host.log`: `abort_with_payload`, `Metal failed`, `rt-refused` yok.
- [ ] v0.6 app UI'ı (Settings/guide) bozulmuyor.
- [ ] `files/wifi.disabled` ile Ethernet fallback'e dönüş çalışıyor.
- [ ] Değişiklikler yalnızca kullanıcı isterse commit ediliyor.

---

## 3. Görevler

### Task 1 — Güvenli başlangıç ve geri dönüş kapısını doğrula

**Objective:** Her denemeden önce Ethernet fallback'e dönebilme yolunu doğrulamak.

**Files:** `app/src/dev/idroid/panel/Kernel.java`, `files/wifi.disabled`

**Steps:**
1. Cihazda Wi-Fi köprüsü açıkken `files/wifi.disabled` dosyasını oluştur:
   `adb shell 'run-as dev.idroid.panel touch files/wifi.disabled'`
2. App'i force-stop + yeniden başlat; `--wifi-socket` verilmediğini doğrula:
   `run-as dev.idroid.panel grep -al -- --wifi-socket /proc/[0-9]*/cmdline` → sonuç yok.
3. Ethernet `en0` ile Home Screen/DNS'in çalıştığını doğrula; sonra dosyayı sil ve
   yeniden başlat.
4. Her build öncesi `build/wifi-bridge-backup/wip.patch` ve yeni APK'nın varlığını kontrol et.

**Verification:** Wi-Fi kapalıyken de iOS boot ediyor; `wifid` yok/askıda değil; ağ Ethernet
olarak çalışıyor. Bu kapı, sonraki tasklarda boot kilitlenirse kullanılacak.

---

### Task 2 — `SIOCSA80211` set/get türlerini ve payload'larını haritala

**Objective:** 470–582 aralığındaki özel türlerden hangisinin SSID/BSSID/association
olduğunu ve hangi payload'ı taşıdığını kesinleştirmek.

**Files:**
- `kernel/wifi.cpp` (geçici log; kalıcı davranış değil)
- `build/wifi-ioctl-trace.log` (host tarafı, ignored)

**Steps:**
1. `handle_set_a80211` başındaki logu genişlet: `req_type`, `req_val`, `req_len`,
   `req_data` adresi ve **ilk 16 byte** (guest bellekten güvenli okuma; `vm::range_in_guest`).
2. `handle_get_a80211` için de tür/len/val logu ekle (özellikle `CURRENT_NETWORK=103`,
   `SCAN_RESULT=11`, `BSSID`, `SSID`).
3. Wi-Fi'yi Settings'ten aç/kapat; logu `adb shell run-as ... grep 'wifi: set/get'` ile topla.
4. 471/531/470/489/496/512/564/582 payload'larını karşılaştır:
   - 531 len=6 → büyük olasılıkla BSSID.
   - 564 len=33 → büyük olasılıkla SSID (32 byte + NUL).
   - 489/496 len=16 → IPv4/sockaddr veya channel bilgisi olabilir.
5. Bulguları `build/wifi-ioctl-trace.md`'ye tablo halinde yaz; log kodunu kalıcı bırakma
   (yalnızca `--log missing` altında veya kaldır).

**Verification:** Hangi türün “join” anlamına geldiği ve hangi alanların SSID/BSSID olduğu
kanıtlanmış olur. Tahminle kod yazılmaz.

---

### Task 3 — `wifid`'in beklediği association olayını bul

**Objective:** iOS'un spinner'ı bitirmesi için hangi kernel event'inin (kod + payload)
gerektiğini belirlemek.

**Files:**
- `kernel/wifi.cpp` (`push_80211_event_locked` / `push_dl_event_locked` kullanımı)
- `files/ikernel.args` / `files/ikernel.run` (geçici `--log trap`, `--only wifid`)
- `scripts/sym.sh` (gerekirse adres sembolizasyonu)

**Steps:**
1. Geçici olarak ikernel'i `--log trap --only wifid` ve
   `--guest-env OS_ACTIVITY_DT_MODE=1` ile başlat; `wifid` os_log çıktısını topla.
2. Wi-Fi aç/kapat sırasında `wifid` logunda `ASSOC`, `LINK`, `SCAN`, `CURRENT_NETWORK`
   çağrılarını ara.
3. Gerekirse `adb shell kill -30 <guest wifid PID>` ile thread stack'i dök;
   `--log trap` + `scripts/sym.sh` ile associasyon bekleyen fonksiyonu bul.
4. Referans olarak `work/pr235/kernel/wifi.cpp` (PR #235) ve PR #235'in event kodlarını
   karşılaştır; ancak PR'ın test edilen davranışını körü körüne kopyalama.
5. Beklenen event kodu/payload'ı netleştir: `kEvtAssocDone=9` mi, `kEvtLinkChanged=4` mi,
   yoksa `CURRENT_NETWORK` yanıtı mı? Hangi sırayla?

**Verification:** Tek bir credible mekanizma: “wifid X olayını bekliyor; X gelince
checkmark oluşuyor.” Bu kanıtlanmadan Task 4'e geçilmez.

---

### Task 4 — Association'ı tamamla ve checkmark'ı getir

**Objective:** Ağ listesindeki spinner'ı bitirip ANDROID'i “Connected” yapmak.

**Files:**
- `kernel/wifi.cpp` (`handle_set_a80211`, `handle_get_a80211`,
  `fill_scan_result`, `push_*_event_locked`)
- `kernel/bsd_if.cpp` (`net_if_info`, `net_rt_iflist` — gerekirse)
- `kernel/iokit.cpp` (`IO80211Interface` özellikleri — gerekirse)

**Steps:**
1. Task 2/3'te bulunan set türü(ler)inde `set_guest_power(1)` ve uygun association
   event'lerini **doğru sırayla** üret.
2. `handle_get_a80211` `CURRENT_NETWORK`/`SCAN_RESULT` yanıtlarının SSID, BSSID, channel,
   RSSI, security alanlarını tutarlı doldur (açık ağ: `cap=0x0421`, RSN yok).
3. `SIOCGIFFLAGS`/`SIOCGIFADDR`'ın `IFF_UP|RUNNING` ve `192.168.0.11` döndürdüğünü doğrula.
4. Wi-Fi aç → Settings listesinde checkmark; Wi-Fi kapat → “Not Connected”/off.
5. Gerekirse `CURRENT_NETWORK` sorgusunu `SCAN_RESULT` ile aynı BSSID'ye bağla.

**Verification:** OCR ile Settings satırında spinner yerine checkmark; `wifid` logunda
association tamamlanmış; `ikernel.log`'da hata yok.

---

### Task 5 — Güç semantiğini düzelt: scan ≠ power on

**Objective:** Wi-Fi kapalıyken tarama yüzünden köprünün online olmasını engellemek.

**Files:** `kernel/wifi.cpp` (`set_guest_power`, `handle_set_a80211`, `handle_ioctl`)

**Steps:**
1. `SCAN_REQ` içindeki `set_guest_power(1)` çağrısını kaldır; bu yalnızca **fallback**
   olarak, `POWER`/`SIOCSIFFLAGS` sinyali yoksa ve test edilmişse kalsın.
2. Güç kaynağı sırası: `SIOCSA80211 POWER` → `SIOCSIFFLAGS` up/down → (son çare) scan.
3. Boot'ta gelen `POWER val=0`'ın guest'i off bıraktığını doğrula.
4. Wi-Fi kapalıyken Settings'te ANDROID görünmüyor/bağlı değil; `current()` SSID'yi boş
   döndürüyor.
5. Wi-Fi açılınca yalnızca açık sinyalle online ol.

**Verification:** Kapalı Wi-Fi'de tarama logları gelse bile `current().powered == 0`;
açık Wi-Fi'de online. Bu, offline testinin ön koşulu.

---

### Task 6 — İnterneti cihazda doğrula

**Objective:** iOS'un gerçekten host internetini kullandığını kanıtlamak.

**Files:** Yok (davranış testi); gerekirse `files/ikernel.log`, `files/gpu-host.log`

**Steps:**
1. Wi-Fi açık, ANDROID bağlı; Safari'yi aç ve bir sayfa yükle.
2. Alternatif: App Store “Today” sayfası veya Weather; ağ isteği yapan bir sistem uygulaması.
3. Aynı anda `ikernel.log`'da `wifi: on, associated` ve `gpu-host.log`'da WebKit/SpringBoard
   frame'lerini kontrol et.
4. `abort_with_payload`, `Metal failed`, `rt-refused` sayılarını kontrol et.
5. Başarısızsa: `connect_socket`/`sendto` gate'inin online döndüğünü, DNS'in çalıştığını,
   `idroid-dns` sürecini ve host soketlerini incele.

**Verification:** Safari/App Store içerik gösteriyor; loglarda hata yok.

---

### Task 7 — Offline kapısını tamamla

**Objective:** Wi-Fi kapatıldığında iOS'un tamamen offline olması; açıldığında geri gelmesi.

**Files:**
- `kernel/bsd_net.cpp` (`connect_socket`, `B_sendto`, `B_sendmsg`, DNS yolu)
- `kernel/wifi.cpp` (`internet_allowed`, güç durumu)
- `guest/dns/idroid-dns.c` / DNS host linki (gerekirse)

**Steps:**
1. Wi-Fi off iken loopback dışı `connect()` → `ENETDOWN`; `sendto()` → `ENETDOWN`.
2. DNS'in host çözümleyicisine giden yolu da kapıya bağla; loopback DNS/yerel servisler
   çalışmaya devam etsin.
3. Mevcut TCP/UDP bağlantıları için karar: ya `shutdown()` ile kapat, ya da “yeni bağlantı
   engellenir, eskiler timeout'a kadar yaşar” olarak belgele. Kullanıcı “tamamen offline”
   istediği için **mevcut bağlantıları da geçersiz kılacak** bir nesil/epoch mekanizması
   değerlendir.
4. Wi-Fi off → Safari/App Store yeni isteği başarısız; Wi-Fi on → tekrar başarılı.
5. `files/wifi.disabled` ile Ethernet fallback'in offline kapısından etkilenmediğini doğrula
   (`internet_allowed()` bridge kapalıyken `true` döner).

**Verification:** Off/on test matrisi geçer; loopback ve lockdownd bozulmaz.

---

### Task 8 — Host transport bağımsızlığını doğrula

**Objective:** Host Wi-Fi, cellular veya Ethernet fark etmeksizin “ANDROID” ve internet.

**Files:**
- `app/src/dev/idroid/panel/WifiLink.java`
- `kernel/wifi.cpp` (`default_fallback_report`, `current`)

**Steps:**
1. `WifiLink` default Internet network callback'ini koru; `TRANSPORT_WIFI` şartı yok.
2. Host Wi-Fi kapat, cellular/Ethernet ile internet varken iOS'ta ANDROID görünüyor mu?
3. Host tamamen offline iken ANDROID “bağlı değil”/off; yanlış “connected” gösterme.
4. SSID sabit ANDROID; RSSI/freq/speed sentetik veya host Wi-Fi'dan; IP/mask/gw default
   network'ten.
5. Açık ağ (`cap=0x0421`) ve RSN IE yokluğunu doğrula.

**Verification:** Üç transport senaryosunda da doğru durum; SSID sabit.

---

### Task 9 — UI ve edge case'ler

**Objective:** Control Center, auto-join ve durum çubuğu davranışını netleştirmek.

**Files:** `kernel/iokit.cpp`, `kernel/wifi.cpp`, app UI (gerekirse)

**Steps:**
1. Control Center'da Wi-Fi aç/kapat → aynı güç/offline davranışı.
2. Auto-Join açık/kapalı; bilinmeyen ağ bildirimi; “Other...” listesi.
3. Durum çubuğu Wi-Fi simgesi (PR #235'te eksik) — isteniyorsa ayrı iş; kabul kriteri
   değilse belgele.
4. Settings'te ANDROID detay sayfası (Auto-Join, Private Address) çökmeden açılıyor.
5. v0.6 app UI (Settings/guide/quick actions) ile çakışma yok.

**Verification:** Çökme/spinner yok; davranış Wi-Fi anahtarıyla tutarlı.

---

### Task 10 — Regresyon ve geri dönüş testi

**Objective:** Wi-Fi köprüsü kapatıldığında mevcut Ethernet yolunun bozulmadığını kanıtlamak.

**Files:** `app/.../Kernel.java`, `kernel/iokit.cpp`, `kernel/bsd_if.cpp`

**Steps:**
1. `files/wifi.disabled` oluştur → app restart → `wifid` yok, `en0` Ethernet.
2. Ethernet ile Safari/DNS/Home Screen çalışıyor.
3. Dosyayı sil → Wi-Fi köprüsü geri geliyor.
4. APK'yı aynı debug cert ile `adb install -r`; root 23 GB korunuyor.
5. `git status`/`git diff --check`; conflict marker yok.

**Verification:** Fallback ve geri dönüş sorunsuz.

---

### Task 11 — Upstream katkısı (karar)

**Objective:** PR #235'e mi yorum, yoksa merge sonrası follow-up PR mı?

**Files:** `build/upstream-pr/COMMENT-541.md` (mevcut), yeni `COMMENT-235.md` (gerekirse)

**Steps:**
1. PR #235'in güncel durumunu API'den kontrol et (`draft`, `mergeable_state`).
2. Bizim bulgular（association event, open network, offline gate）PR #235'te yoksa,
   önce #235'e cihaz kanıtı + eksikler yorumu yaz.
3. Upstream merge olursa yalnızca eksik parça için follow-up PR; duplicate PR yok.
4. Kullanıcı onayı olmadan push/PR/yorum gönderme.

**Verification:** Karar ve metin hazır; dış eylem yalnızca onayla.

---

### Task 12 — Final doğrulama (ve yalnızca istenirse commit)

**Objective:** Tüm kabul kriterlerini tek seansta doğrulamak.

**Steps:**
1. `scripts/build.sh` + `scripts/build-apk.sh` (network-only; GPU rebuild gerekmez).
2. `adb install -r build/apk/idroid.apk`; sürüm/root kontrolü.
3. Test matrisi (aşağıda) baştan sona.
4. Loglarda abort/refused yok.
5. **Commit yalnızca kullanıcı açıkça isterse**; tek commit, DCO `Signed-off-by`, mesajda
   Wi-Fi bridge + offline gate + SSID özeti.

**Verification:** Test matrisi tamamen yeşil; aksi halde “bitti” denmez.

---

## 4. Değişmesi muhtemel dosyalar

| Dosya | Rol |
| --- | --- |
| `kernel/wifi.cpp` | Rapor, ioctl, event, güç/offline durumu, SSID |
| `kernel/wifi.h` | `Report`, `enabled`, `internet_allowed`, SSID sabiti |
| `kernel/iokit.cpp` | `wlan` + `IO80211Controller` + `IO80211Interface`; Ethernet fallback |
| `kernel/bsd_if.cpp` | `NetIfInfo`, `NET_RT_IFLIST`, `IFT_IEEE80211`, ioctl yönlendirme |
| `kernel/bsd_net.cpp` | PF_SYSTEM event, `connect_socket`/`sendto` offline gate, fd close |
| `kernel/bsd.cpp` | `SIOCSKEVFILT` yönlendirme |
| `kernel/hostlink.cpp/.h` | `serve_wifi`, fork öncesi/sonrası |
| `kernel/main.cpp` | `--wifi-socket`, init sırası |
| `kernel/proc.cpp` | fork hook'ları |
| `app/.../WifiLink.java` | Default network callback, sabit SSID, metrikler |
| `app/.../Kernel.java` | `--wifi-socket`, `wifi.disabled` |
| `app/.../MainActivity.java` | `WifiLink.start` |
| `app/AndroidManifest.xml` | `ACCESS_WIFI_STATE` |
| `CMakeLists.txt` | `kernel/wifi.cpp` |

---

## 5. Test matrisi

| # | Senaryo | Beklenen |
| --- | --- | --- |
| 1 | Bridge açık, boot | Home Screen, `wifid` çalışıyor, abort yok |
| 2 | Wi-Fi on | ANDROID görünür, **checkmark**, spinner yok |
| 3 | Safari/App Store | İçerik yüklenir |
| 4 | Wi-Fi off | ANDROID kaybolur/not connected; yeni istek başarısız |
| 5 | Wi-Fi on (tekrar) | Bağlantı ve internet geri gelir |
| 6 | Wi-Fi off, loopback/lockdownd | Yerel servisler çalışır |
| 7 | Host cellular/Ethernet | ANDROID + internet |
| 8 | Host offline | ANDROID bağlı değil/off; yanlış connected yok |
| 9 | `wifi.disabled` | Ethernet fallback; `wifid` yok |
| 10 | v0.6 app UI | Settings/guide/quick actions bozulmaz |

### Cihaz komutları

```sh
export ANDROID_SERIAL=5H5T4945YPNBSGTO
adb devices -l
adb shell 'run-as dev.idroid.panel sh -c "grep -a \"ikernel: wifi:\" files/ikernel.log | tail"'
adb shell 'run-as dev.idroid.panel sh -c "grep -al wifid /proc/[0-9]*/cmdline"'
adb shell 'run-as dev.idroid.panel sh -c "grep -acE \"abort_with_payload|Metal failed|rt-refused\" files/ikernel.log files/gpu-host.log"'
```

UI koordinatları **hardcode edilmez**; `~/.hermes/cache/scratch/ocr.swift` ile OCR
bounding box'ları alınır:

```sh
swift ~/.hermes/cache/scratch/ocr.swift /path/screenshot.png | grep -iE 'wi-fi|android'
```

---

## 6. Riskler ve geri dönüş

- **Issue #789 riski:** Sahte IO80211 düğümü iOS'un ağ yolunu değiştirip uygulamalarda
  bağlantı kaybına yol açabilir. Ethernet fallback ve `wifi.disabled` her zaman hazır
  olmalı; Settings dışında Safari/App Store da test edilmeli.
- **`wifid` askıda kalması:** Yanlış/eksik düğüm boot'u kilitler. Değişiklikten sonra
  `wifid` cmdline ve boot süresi kontrol edilmeli; gerekirse `wifi.disabled`.
- **Scan-as-on:** Wi-Fi kapalıyken tarama köprüyü online yapabilir; Task 5 bunu kaldırır.
- **Mevcut bağlantılar:** Yalnızca yeni `connect` kapısı “tamamen offline” değildir;
  Task 7'de shutdown/epoch kararı verilmeli.
- **Açık ağ:** Kullanıcı kabul etti; güvenlik açısından sentetik olduğu belgelenmeli.
- **Durum çubuğu simgesi:** PR #235'te yok; istenirse ayrı iş, kabul kriteri değil.
- **Upstream v0.6 sonrası çakışma:** Bir sonraki upstream merge'inde `main.cpp`,
  `iokit.cpp`, `proc.cpp` yeniden çakışabilir; stash/backup prosedürü kullanılmalı.

### Acil geri dönüş

```sh
adb shell 'run-as dev.idroid.panel touch files/wifi.disabled'
adb shell am force-stop dev.idroid.panel
adb shell am start -n dev.idroid.panel/.MainActivity
```

Bu, `--wifi-socket` geçilmesini engeller; `wifid` başlamaz, Ethernet `en0` kullanılır.

---

## 7. Açık sorular

1. `wifid`'in association için beklediği **tam event kodu ve payload** nedir? (Task 2/3)
2. Wi-Fi kapatınca **mevcut TCP bağlantıları** hemen kapatılmalı mı, yoksa timeout mu
   beklenecek? “Tamamen offline” için ilk seçenek öneriliyor.
3. Host interneti yokken ANDROID hiç görünmesin mi, yoksa “bağlı değil” olarak mı kalsın?
4. Durum çubuğu Wi-Fi simgesi bu işin kabul kriteri mi?
5. Upstream katkısı: #235'e yorum yeterli mi, yoksa ayrı bir follow-up PR mı isteniyor?

---

## 8. Durum günlüğü

| Tarih | Olay |
| --- | --- |
| 2026-12-12 | Upstream v0.6 `bb5e85d` merge edildi; `wifi-bridge` fast-forward. |
| 2026-12-12 | Wi-Fi WIP stash'ten uygulandı; tek çakışma `kernel/main.cpp` usage satırı. |
| 2026-12-12 | ikernel + APK derlendi: `0.6-dirty` (310); cihaza kuruldu; root 23 GB korundu. |
| 2026-12-12 | ANDROID Settings'te görünüyor; açık ağ; **spinner/checkmark yok**; internet/offline test edilmedi. |
| 2026-12-12 | Gözlenen özel set türleri: 470/471/473/481/482/483/485/489/496/512/531/564/572/582; type 20 yok. |
| 2026-12-12 | Bu plan yazıldı; kod değiştirilmedi. |
