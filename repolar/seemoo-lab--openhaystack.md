---
repo: seemoo-lab/openhaystack
url: https://github.com/seemoo-lab/openhaystack
lisans: AGPL-3.0
surum: v0.5.3 (2023-10-09)
readme_tarihi: 2026-08-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-20-8
ozet: Kendi Bluetooth takip etiketini yapıp Apple'ın Bul (Find My) ağı üzerinden izlemeye yarayan, TU Darmstadt araştırmacılarının açık kaynak framework'ü.
---

# OpenHaystack — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Ağustos 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenHaystack, kendi Bluetooth cihazlarını Apple'ın Bul (Find My) ağı üzerinden izlemeye yarayan bir framework. Anahtarlık, sırt çantası gibi eşyalara takılacak kendi takip etiketlerini yapabilir ya da dizüstü gibi Bluetooth'lu başka cihazlara ekleyebilirsin. Yakındaki iPhone'lar etiketini görür ve ağa bağlandıklarında konumunu Apple'ın sunucularına yükler; böylece mobil kapsama olmadan da yeri izlenir. İki parçası var: son bildirilen konumu gösteren bir macOS uygulaması ve Bluetooth cihazının iPhone'larca bulunabilen sinyaller yaymasını sağlayan firmware. Proje, TU Darmstadt'taki Secure Mobile Networking Lab'in Apple'ın çevrimdışı bulma sistemi üzerine yaptığı tersine mühendislik ve güvenlik analizinden çıktı. Lisansı AGPL-3.0.

README'nin uyarısı: OpenHaystack deneysel bir yazılım; kod denenmemiş ve eksik. Örneğin firmware'i kullanan etiketler sabit bir açık anahtar yayınladığı için yakındaki başka cihazlarca da izlenebilir. Proje Apple'la bağlantılı değil, Apple tarafından onaylanmamış.

## Gereksinimler

- macOS 11 (Big Sur) çalıştıran bir Mac (README'nin yazdığı sistem gereksinimi; son sürüm v0.5.3, Ekim 2023).
- Apple Mail (konum raporlarını indiren eklenti Mail üzerinden çalışır).
- Desteklenen bir Bluetooth cihazı (README'deki tablo): BBC micro:bit v1 (yalnız nRF51822), ESP32 (SP32-WROOM, ESP32-WROVER; Python 3 ister, yükleme 3 dakikaya kadar sürebilir) ya da genel HCI script'iyle bir Linux makinesi (Raspberry Pi 4 üzerinde denenmiş).

## Kurulum

README'ye göre uygulama, konum raporlarını Apple'ın sunucularından özel bir API ile indirmek için Apple Mail'e özel bir eklenti kurar; bu yüzden kurulum sırasında Gatekeeper geçici olarak kapatılır. README eklentinin e-posta gibi başka özel verilere erişmediğini söylüyor (kaynak kodu OpenHaystack/OpenHaystackMail).

1. GitHub Releases sayfasından derlenmiş sürümü indir (ya da uygulamayı Xcode ile kaynaktan derle).
2. OpenHaystack'i aç; Mail eklentisini `~/Library/Mail/Bundle` klasörüne kurmanı ister.
3. Terminalde Gatekeeper'ı kapat:

```bash
sudo spctl --master-disable
```

4. Apple Mail'i aç: Preferences → General → Manage Plug-Ins... ve OpenHaystackMail.mailbundle yanındaki kutuyu işaretle. Manage Plug-Ins... düğmesi görünmüyorsa:

```bash
sudo defaults write "/Library/Preferences/com.apple.mail" EnableBundles 1
```

5. Erişime izin ver ve Mail'i yeniden başlat.
6. Terminalde Gatekeeper'ı yeniden aç:

```bash
sudo spctl --master-enable
```

## İlk çalıştırma

1. **Yeni etiket ekle:** bir ad gir, istersen simge ve renk seç. Uygulama konum raporlarını şifreleyip çözmek için yeni bir anahtar çifti üretir; özel anahtar Mac'in anahtar zincirinde saklanır.
2. **Cihaza yükle:** desteklenen cihazı USB ile Mac'e bağla ve etiketin adının yanındaki Deploy düğmesine basıp cihazı seç. İstersen etikete sağ tıklayıp yayın için kullanılan açık anahtarı kopyalayarak elle de yükleyebilirsin.
3. **Konumu gör:** ilk konum raporunun sağdaki haritada görünmesi 30 dakikayı bulabilir. Harita bütün etiketlerin en son konumunu gösterir; her birine tıklayıp son güncellemenin zamanını görebilir, yenile düğmesiyle raporları güncelleyebilirsin.

## Sık takılınan yerler

- Gatekeeper'ı kapattıktan sonra 6. adımda yeniden açmayı unutma.
- Son sürüm 2023 tarihli ve README macOS 11'i yazıyor; daha yeni macOS sürümlerinde Mail eklentisinin durumu için önce issues sayfasına bak.
- micro:bit desteği şimdilik yalnız nRF51822 (README, issue #6).
- Telefon için OpenHaystack Mobile (Flutter, Android ve iOS) var; ama konum raporlarını telefonda doğrudan çekemez, Mac üzerinde çalışan bir proxy sunucusu ister. Adres `openhaystack-mobile/lib/findMy/reports_fetcher.dart` içinde ayarlanır; ayrıntı repodaki openhaystack-mobile klasöründe.
- Yalnız kendi eşyaların için kullan: başkasını onun bilgisi olmadan izlemek birçok ülkede suçtur.

## Bağlantılar

- Repo: https://github.com/seemoo-lab/openhaystack
- Proje sayfası: https://owlink.org
- Sürümler: https://github.com/seemoo-lab/openhaystack/releases (son sürüm v0.5.3, 9 Ekim 2023)
- Firmware: https://github.com/seemoo-lab/openhaystack/tree/main/Firmware
- Issues: https://github.com/seemoo-lab/openhaystack/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-20-8 videosu için hazırlandı: https://www.youtube.com/shorts/iwnzFU61f2o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
