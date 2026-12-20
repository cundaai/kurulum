---
repo: jonathanmuller/NoModem
url: https://github.com/jonathanmuller/NoModem
lisans: AGPL-3.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-19-4
ozet: ESP32-S3 kartının Wi-Fi radyosunu yazılımla yönetilen bir radyoya çevirip modem çipi ve SIM kart olmadan LTE'ye bağlayan, yalnız dinleyen bir hücre tarayıcısı da içeren proje.
---

# NoModem — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

ESP32-S3 normalde Wi-Fi ve Bluetooth yapar. NoModem, kartın Wi-Fi radyosunu esp-sdr tabanlı bir software-defined radio (SDR) olarak kullanıp onu 4G LTE telefona çeviriyor. LTE sinyal işleme ve protokoller srsRAN'ın parçalarıyla S3 için yazılmış; SIM kart yerine SoftSIM denen bir profil dosyası onomondo-uicc ile çalışıyor. Sonuçta kart sıradan bir ESP-IDF ağ arayüzü olarak mobil ağa bağlanıyor, IP adresi alıyor ve Wi-Fi'daki gibi UDP ve TCP soketleri kullanılabiliyor. Repoda yalnız dinleyen bir hücre tarayıcısı (cell scanner) da var. Lisansı AGPL-3.0.

Önemli: README'ye göre ağa bağlanmak lisanslı frekanslarda yayın yapmak demek ve yalnız test laboratuvarında yapılmalı. Tarayıcı ise hiç yayın yapmaz.

## Gereksinimler

- Herhangi bir ESP32-S3 kartı ve USB kablosu; README USB portlu bir geliştirme kartını en kolay yol olarak gösteriyor. Anten konnektörlü kart (WROOM-1U) ve geniş bantlı bir anten daha çok hücre duyar.
- Tarayıcıyı tarayıcıdan yüklemek için Chrome ya da Edge; kendin derlemek için ESP-IDF (`idf.py`).
- Bağlantı denemesi için bir SoftSIM profili (README'nin örnekleri Monogoto ve Onomondo) ve test laboratuvarı ortamı. İlk deneme olan tarayıcı için SoftSIM gerekmez.

## Kurulum

README'nin "Try it in 5 minutes" bölümü tarayıcıyla başlıyor. Ya README'deki yükleme sayfasından (docs/flash/, Chrome ya da Edge ile tek tık) yükle, ya da kendin derle (ilk derleme uzun sürer):

```sh
cd apps/cell_scan
idf.py set-target esp32s3
idf.py build flash monitor      # the board's native USB port, often marked "USB"
```

Kartın kendi USB portunu kullan (çoğunlukla "USB" yazar). README, LTE'nin herkese açık yayın kısmını dinlemenin çoğu ülkede serbest olduğunu ama yerel kuralları kontrol etmeni söylüyor.

## İlk çalıştırma

1. Kartı denetle (yarım dakikadan kısa, kendi test sinyallerini kullandığı için her yerde çalışır):

```
lte> selftest
```

   `0 wrong` görürsen kart sağlam.
2. Bir bant tara (yaklaşık 1,5 dakika; yalnız `scan` ulaştığı bütün bantları yaklaşık 7 dakikada tarar):

```
lte> scan 1
```

   Bulunan hücreler bir tabloda listelenir; kartın kristal değeri ölçülüp saklanır.
3. Canlı sinyal ölçer için `lock 2140.0` (her saniye bir satır; anteni yerleştirmek için kullanışlı), kristal değeri için `xtal`.

LTE bağlantısının (SoftSIM ile) kurulumu bu README bölümünde adım adım anlatılmıyor; README bunun yalnız test laboratuvarında yapılacağını söylüyor. Ayrıntı için reponun kendi belgelerine bak.

## Sık takılınan yerler

- Tablo boşsa pencereye yaklaş, öbür bantları dene (`scan 3`, `scan 7` ya da hepsi için `scan`) ve `selftest` çalıştır: `0 wrong` diyorsa kart sağlam, menzilde hücre yok demektir.
- Gizlilik: README'ye göre bir tarama nerede olduğunu ele verir (hücre kimliği, alan kodu ve operatör çevredeki baz istasyonlarını gösterir). Tarama çıktısını paylaşmadan önce bunları gizle.

## Bağlantılar

- Repo: https://github.com/jonathanmuller/NoModem
- Tarayıcıdan yükleme sayfası: reponun docs/flash/ klasörü
- Dayandığı projeler: esp-sdr, srsRAN, onomondo-uicc (README'de bağlantılı)
- Issues: https://github.com/jonathanmuller/NoModem/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-19-4 videosu için hazırlandı: https://www.youtube.com/shorts/x333u-UNNxo. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
