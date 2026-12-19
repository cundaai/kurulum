---
repo: realidkroo/Mochy-Music
url: https://github.com/realidkroo/Mochy-Music
lisans: GPL-3.0
surum: mochy-10.3.2 (2026-12-17)
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-18-2
ozet: Android için veri toplamayan, hesap istemeden dinlemeye başlatan açık kaynak, modern bir müzik çalar (beta).
---

# Mochy Music — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Mochy Music, Android için açık kaynak bir müzik çalar. README'ye göre özellik bakımından zengin, verilerini toplamıyor ve dinlemeye başlamak için hesap istemiyor. Uygulama hâlâ beta; README hata çıkabileceğini, bildirmenin çok yardımcı olacağını söylüyor. README ayrıca FLAC ya da yüksek çözünürlüklü kaynakları resmî olarak sağlamadıklarını belirtiyor. Ayrıntılı belgeler sitenin wiki bölümünde.

## Gereksinimler

- Android 8.0 ya da üstü bir telefon (README: Android 7 resmî olmadan çalışıyor).
- Yalnız kendin derlemek istersen: Mac, Linux ya da Windows bilgisayar, Android Studio (JDK 21 ve Android SDK ile gelir), Android SDK 36 ve NDK `27.0.12077973`, yaklaşık 10 GB boş disk, USB hata ayıklaması açık bir telefon ya da emülatör.

## Kurulum

README'nin adımları (uygulama mağazası yok, APK ile kurulur):

1. Telefonda reponun son sürüm sayfasını aç: https://github.com/realidkroo/mochy-music/releases/latest
2. Telefonuna uyan `.apk` dosyasını indir. Emin değilsen **arm64** (son 8 yılın neredeyse bütün telefonları). **Universal** her yerde çalışır ama daha büyük. Kendi kendini güncelleme izni ve Play Services istemiyorsan **F-Droid flavor**.
3. İndirilen dosyayı aç. Android, tarayıcından ya da dosya yöneticinden kuruluma izin isteyecek; izin ver (sonra kapatabilirsin).

Güncelleme aynı yolla: yeni APK'yı eskisinin üstüne kurarsın, kütüphanen yerinde kalır; yeni sürüm çıkınca uygulama da haber verir.

Kendin derlemek için (README'den):

```bash
git clone https://github.com/realidkroo/mochy-music.git
cd mochy-music
```

Klasörü bir kez Android Studio'da açıp eşitlemenin bitmesini bekle, sonra telefona kurmak için:

```bash
./build.sh --debug -i
```

## İlk çalıştırma

Mochy'yi aç. README'ye göre seni bir kullanıcı adı, içe aktarma (atlanabilir) ve bir bulanıklık denetimi adımından geçiriyor; dinlemeye başlamak için hesap gerekmiyor.

## Sık takılınan yerler

- README yalnız bu reponun sürüm sayfasından ya da Mochy'nin kendi sitesinden indirmeni istiyor: rastgele bir mediafire ya da telegram bağlantısı değiştirilmiş bir uygulama olabilir ve girişlerin güvende olmaz. README, Mochy adını taklit eden bir siteye karşı da uyarıyor.
- Derlemede anlamsız `Unresolved reference` ya da Hilt hataları: `build/` klasörlerini ve `.gradle/` klasörünü silip yeniden derle. Takılan Gradle için `./build.sh -k`. Gradle'ın JDK 21 kullandığından emin ol (Android Studio → Settings → Build Tools → Gradle → Gradle JDK).
- Last.fm ve Discord özellikleri için isteğe bağlı anahtarlar `local.properties` dosyasına yazılır (`LASTFM_API_KEY=<API_ANAHTARI>` gibi); bunlar olmadan da derlenir, yalnız ilgili özellik kapalı kalır. Libre.fm anahtarsız çalışır.

## Bağlantılar

- Repo: https://github.com/realidkroo/Mochy-Music
- Sürümler: https://github.com/realidkroo/mochy-music/releases (son sürüm mochy-10.3.2, 17 Aralık 2026)
- Site ve wiki: https://mochy.fun/ · https://mochy.fun/wiki
- Issues: https://github.com/realidkroo/mochy-music/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-18-2 videosu için hazırlandı: https://www.youtube.com/shorts/fgvpNLKzw6Q. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
