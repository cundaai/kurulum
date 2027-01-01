---
repo: Kunzisoft/KeePassDX
url: https://github.com/Kunzisoft/KeePassDX
lisans: GPL-3.0
surum: 4.6.3 (2026-12-24)
readme_tarihi: 2026-02-02
dogrulama: denenmedi
bolum: trend-short/t2026-12-31-4
ozet: Android'de bütün şifreleri tek bir şifreli KeePass dosyasında saklayan, formları dolduran açık kaynak parola yöneticisi.
---

# KeePassDX — kurulum ve ilk örnek

> **Bu belge, README'nin 2 Şubat 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

KeePassDX, Android için yerel bir parola ve passkey yöneticisidir. Bütün şifrelerini tek bir şifreli veritabanı dosyasında tutar; dosyayı ana şifre, anahtar dosyası (keyfile) ya da ikisiyle açarsın. Parmak izi ya da yüz tanımayla hızlı açma, giriş formlarını otomatik doldurma, iki adımlı doğrulama kodu (HOTP / TOTP) üretme ve kendi klavyesiyle (Magikeyboard) alan doldurma özellikleri var. `.kdb` ve `.kdbx` dosyalarını açar; KeePass, KeePassXC ve KeeWeb gibi programlarla uyumludur. Reklam yok. Lisansı GPL-3.0.

## Gereksinimler

- Android telefon ya da tablet. README en düşük Android sürümünü yazmıyor; mağaza sayfasında denetle.
- İndirilen APK'nın imzasını denetlemek istersen Android Studio ile gelen `apksigner`.

## Kurulum

README adım adım kurulum anlatmıyor, indirme yerlerini veriyor:

- [F-Droid](https://f-droid.org/en/packages/com.kunzisoft.keepass.libre/): README'nin önerdiği yol
- [Google Play](https://play.google.com/store/apps/details?id=com.kunzisoft.keepass.free)
- [IzzyOnDroid](https://apt.izzysoft.de/fdroid/index/apk/com.kunzisoft.keepass.free)
- [GitHub Releases](https://github.com/Kunzisoft/KeePassDX/releases): APK dosyası

Google Play'de ayrıca Pro sürümü var. README'ye göre Pro, projeye destek içindir: isteğe bağlı görünümler ekler, güvenlik ya da işlev farkı yoktur.

APK'yı GitHub'dan indirdiysen imzasını denetleyebilirsin:

```shell
apksigner --version
```

```shell
apksigner verify --verbose --print-certs -min-sdk-version 24 KeePassDX-*.apk
```

Çıktıdaki sertifika SHA-256 değeri README'de yazan değerle aynı olmalı.

## İlk çalıştırma

README ilk kullanımı adım adım anlatmıyor. Özellik listesinden çıkan genel akış:

1. Yeni bir şifreli veritabanı oluştur ya da var olan `.kdbx` dosyanı aç.
2. Hatırlayacağın güçlü bir ana şifre belirle; istersen anahtar dosyası da ekle.
3. Hesaplarını kayıt olarak ekle, gruplara ayır.
4. İstersen parmak iziyle açmayı ve formları otomatik doldurmayı ayarlardan aç.

## Sık takılınan yerler

- Uygulama yereldir: şifrelerin tek bir dosyada durur. Dosyanın yedeğini almak ve ana şifreyi unutmamak senin işin (bu not bizim önerimiz, README'de yok).
- Sık sorulan sorular reponun wiki sayfasında: https://github.com/Kunzisoft/KeePassDX/wiki/FAQ

## Bağlantılar

- Repo: https://github.com/Kunzisoft/KeePassDX
- Site: https://www.keepassdx.com/
- Sürümler: https://github.com/Kunzisoft/KeePassDX/releases
- Issues: https://github.com/Kunzisoft/KeePassDX/issues
- Bilgisayarda aynı dosyayı açan programlar: https://keepass.info/ · https://keepassxc.org/

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-31-4 videosu için hazırlandı: https://www.youtube.com/shorts/5_g65pDLDJg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
