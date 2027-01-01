---
repo: lzhgus/Capso
url: https://github.com/lzhgus/Capso
lisans: MIT
surum: v1.7.0 (2026-12-30)
readme_tarihi: 2026-12-30
dogrulama: denenmedi
bolum: trend-short/t2026-12-31-2
ozet: Mac için ekran görüntüsü alma, düzenleme, görüntüdeki yazıyı kopyalama ve ekran kaydı yapan açık kaynak uygulama.
---

# Capso — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Capso, macOS için ekran görüntüsü ve ekran kaydı uygulamasıdır; README kendini CleanShot X alternatifi olarak tanıtıyor. Alan, pencere, tam ekran ve kaydırmalı görüntü alır (uzun sayfaları tek görüntüde birleştirir), üstüne ok, yazı ve şekil ekler, görüntüdeki yazıyı ve QR kodunu okur. E-posta, telefon, kart numarası ve API anahtarı gibi bilgileri bilgisayarın içinde bulup tek tıkla gizleyebilir. Ekranı MP4 ya da GIF olarak kaydeder ve kendi video düzenleyicisi vardır. Arayüz dilleri arasında Türkçe de var. Lisansı MIT.

## Gereksinimler

- macOS 15.0 ya da üstü
- Homebrew ile kuracaksan Homebrew
- Kaynaktan derlemek için Xcode 16 ya da üstü ve [XcodeGen](https://github.com/yonaskolb/XcodeGen)

## Kurulum

İmzalı DMG dosyasını [GitHub Releases](https://github.com/lzhgus/Capso/releases) sayfasından indir ya da Homebrew ile kur:

```bash
brew install --cask capso
```

Kaynaktan derlemek için:

```bash
# Install XcodeGen if you don't have it
brew install xcodegen

# Clone and build
git clone https://github.com/lzhgus/Capso.git
cd Capso
xcodegen generate
open Capso.xcodeproj
# Build and run in Xcode (Cmd+R)
```

## İlk çalıştırma

1. Uygulamayı aç. Ekran kaydı, kamera ve mikrofon izinleri gerekir; uygulama bunları ilk kullanımda sorar.
2. Görüntü alma panelinden bir kip seç: Area, Fullscreen, Window, Scrolling, Timer, OCR ya da Recording.
3. Alan görüntüsünde bölgeyi sürükleyerek seç; kaydetmeden önce seçimin üstüne ok, yazı ya da gizleme ekleyebilirsin.
4. Görüntü alınınca açılan küçük önizlemeden (Quick Access) kopyala, kaydet, düzenle ya da başka bir uygulamaya sürükle.

Klavye kısayolları ayarlardan değiştirilir; README varsayılan kısayolların tam listesini vermiyor.

## Sık takılınan yerler

- Bağlantıyla paylaşma isteğe bağlıdır: kendi depolama alanını (Cloudflare R2, AWS S3, Tencent Cloud COS ya da Alibaba Cloud OSS) **Preferences → Cloud Share** altından tanıtırsın. Hazır paylaşım hizmeti Capso Cloud ayrı ve ücretlidir.
- Otomatik gizleme bilgileri kendisi bulur; paylaşmadan önce görüntüye yine de gözle bak (bu not bizim önerimiz, README'de yok).

## Bağlantılar

- Repo: https://github.com/lzhgus/Capso
- Sürümler: https://github.com/lzhgus/Capso/releases
- Site: https://www.awesomemacapp.com/app/capso
- Issues: https://github.com/lzhgus/Capso/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-31-2 videosu için hazırlandı: https://www.youtube.com/shorts/-TOWwOVwhEI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
