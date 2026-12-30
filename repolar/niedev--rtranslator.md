---
repo: niedev/RTranslator
url: https://github.com/niedev/RTranslator
lisans: Apache-2.0
surum: 2.1.5 (2026-02-22)
readme_tarihi: 2026-10-25
dogrulama: denenmedi
bolum: trend-short/t2026-12-29-3
ozet: Konuşmayı Android telefonun içinde, internetsiz ve anında çeviren uygulama.
---

# RTranslator — kurulum ve ilk örnek

> **Bu belge, README'nin 25 Ekim 2026 tarihli hâline göre yazıldı; adımlar bir telefonda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

RTranslator, konuşmayı anında çeviren bir Android uygulaması. Ses tanıma (Whisper) ve çeviri (NLLB) telefonun içinde çalışır; modeller indikten sonra internet gerekmez. Üç kipi var:

- **Conversation:** iki ya da daha çok telefon birbirine bağlanır, herkes kendi dilinde duyar. Öbür telefonlarda da uygulama kurulu olmalı. Bluetooth kulaklıkla kullanılabilir.
- **WalkieTalkie:** tek telefonla, sırayla konuşulan kısa sohbetler için. Yalnız iki kişi arasında çalışır, Bluetooth kulaklığı desteklemez.
- **Text translation:** yazılı metin çevirisi.

Desteklenen diller arasında Türkçe var. README uygulamayı ücretsiz ve reklamsız, "neredeyse açık kaynak" diye tanıtıyor: uygulamanın kodu Apache-2.0, ama 2.x sürümü dil tanımada kapalı kaynak ML Kit'i kullanır; NLLB modeli de yalnız ticari olmayan kullanıma açık.

## Gereksinimler

- Android telefon. README çökme riski olmaması için en az 6 GB RAM, iyi hız için yeterince hızlı bir işlemci istiyor.
- İlk açılışta 1,2 GB model indirmek için internet ve boş alan.
- Sesli okuma için telefonda bir metin okuma (TTS) motoru; önerilen Google TTS.

## Kurulum

1. Telefonda https://github.com/niedev/RTranslator/releases adresini aç ve son kararlı sürümün apk dosyasını indir (2.1.5 için `RTranslator_2.1.5.apk`).
2. Dosyayı aç ve kur. Sayfadaki öbür dosyaları indirme; uygulama gerekenleri ilk açılışta kendisi indirir.

Kurulum için komut gerekmez. README'ye göre 3.0 sürümü beta aşamasında; Play Store ve F-Droid yayını 3.0'ın son hâliyle planlanıyor.

## İlk çalıştırma

1. Uygulamayı aç ve modellerin (1,2 GB) inmesini bekle.
2. Tek telefonla denemek için WalkieTalkie kipini aç, iki dili seç ve sırayla konuşun. Uygulama hangi dilin konuşulduğunu kendisi anlar, çeviriyi hoparlörden okur.
3. İki telefonla konuşmak için ikisinde de Conversation kipini aç, birinden bağlantı isteği gönder, öbüründe kabul et. İstersen Bluetooth kulaklık bağla.

## Sık takılınan yerler

- Model indirmesi çok yavaşsa modelleri bilgisayardan indirip elle ekleyebilirsin; rehber: https://github.com/niedev/RTranslator/blob/v2.00/Sideloading.md
- Dilin listede yoksa ayarlardan "Support low quality languages" seçeneğini aç; bu dillerde çeviri ve ses tanıma daha zayıftır.
- Ses okunmuyorsa RTranslator'ın ve TTS uygulamasının önbelleğini Android ayarlarından temizle, telefonu yeniden başlat.
- TTS motorunu değiştirmek için uygulamanın ayarlarında "Output" bölümündeki "Text to Speech" satırına dokun, sonra uygulamayı kapatıp aç.
- Bazı telefonlar arka planda gücü kısar; o durumda uygulamayı ekran açıkken kullan.
- Bilinen hata: Bluetooth bağlantısı ara sıra kopuyor.

## Bağlantılar

- Repo: https://github.com/niedev/RTranslator
- Sürümler: https://github.com/niedev/RTranslator/releases (son kararlı sürüm 2.1.5, 22 Şubat 2026)
- Gizlilik metni: https://github.com/niedev/RTranslator/blob/v2.00/privacy/Privacy_Policy_en.md
- Issues: https://github.com/niedev/RTranslator/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-29-3 videosu için hazırlandı: https://www.youtube.com/shorts/m8Pg3GpHhmY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
