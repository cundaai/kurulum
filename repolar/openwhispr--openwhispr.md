---
repo: OpenWhispr/openwhispr
url: https://github.com/OpenWhispr/openwhispr
lisans: MIT
surum: v1.12.2 (2026-11-25)
readme_tarihi: 2026-11-20
dogrulama: denenmedi
bolum: trend-short/t2026-12-03-1
ozet: Bir kısayolla konuştuğunu her uygulamada imlecin olduğu yere yazan, yerel ya da bulut modelleriyle çalışan açık kaynak masaüstü dikte uygulaması.
---

# openwhispr — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenWhispr, sesini masaüstünde yazıya, nota ve komuta çeviren bir uygulama. README'ye göre bir kısayola basıp konuşursun, sözlerin imlecin olduğu yere yapıştırılır. Ses tanıma için Whisper, NVIDIA Parakeet, Cohere Transcribe ve Orukeet gibi yerel modeller seçilebilir; bu durumda ses cihazdan çıkmaz. İstersen hız için bulut işleme seçilir. README ayrıca dikte çevirisi, GPT-5, Claude, Gemini ya da yerel modellerle konuşulan bir AI agent, Zoom, Teams ve FaceTime toplantılarının yazıya dökülmesi, notlar ve MCP server sayıyor. Kendi tanımı "WisprFlow ve Granola'nın açık kaynak ve ücretsiz alternatifi". Lisansı MIT.

README'deki "Free vs. paid" tablosuna göre cihazda çalışan her şey hesap açmadan ve sözcük sınırı olmadan ücretsiz; OpenWhispr Cloud'un ücretsiz bir kotası, bunun üstünde ücretli planları var. Kendi API anahtarınla bulut sağlayıcı kullanırsan o sağlayıcının ücreti ve sınırları geçerli.

## Gereksinimler

- macOS (Apple Silicon ya da Intel), Windows ya da Linux.
- Hazır uygulama için ek gereksinim README'de yazmıyor.
- Kaynaktan çalıştırmak için Node.js 24+ ve git (README: "Requires Node.js 24+").
- Bulut modeli kullanacaksan seçtiğin sağlayıcının API anahtarı (`<API_ANAHTARI>`); yerel modeller için gerekmez.
- Intel Mac'te canlı konuşmacı tanıma ve ses parmak izi yok, not araması anahtar sözcükle çalışır (README'nin notu: ONNX Runtime 1.24'ten beri macOS x86_64 dosyası çıkarmıyor).

## Kurulum

Hazır uygulama: https://github.com/OpenWhispr/openwhispr/releases/latest sayfasından platformuna göre dosyayı indir. README'deki tablo: macOS için `.dmg` (Apple Silicon ve Intel), Windows için `.exe`, Linux için `.AppImage`, `.deb`, `.rpm` ya da `.tar.gz`.

macOS ya da x86_64 Linux'ta topluluğun bakımını yaptığı Homebrew cask ile:

```bash
brew install --cask openwhispr
```

Kaynaktan çalıştırmak (README'nin "Quick start" bölümü; masaüstü uygulamasını geliştirme kipinde açar):

```bash
git clone https://github.com/OpenWhispr/openwhispr.git
cd openwhispr
npm install
npm run dev
```

Telefon uygulaması (Expo) ayrı klasörde, `openwhispr-mobile/` altında; kurulumu kendi README'sinde.

## İlk çalıştırma

1. Uygulamayı aç ve ses tanıma için yerel bir model ya da bulut sağlayıcı seç (bulutta kendi anahtarın `<API_ANAHTARI>`).
2. Herhangi bir uygulamada yazı alanına tıkla, dikte kısayoluna bas ve konuş; README'ye göre sözlerin imlecin olduğu yere yapıştırılır.

README adım adım bir ilk çalıştırma örneği ya da varsayılan kısayolun adını vermiyor; platforma göre kurulum adımları belgelerin "Getting started" ve "Platform guides" sayfalarında (aşağıdaki bağlantılar).

## Sık takılınan yerler

- Intel Mac'te toplantılar kaydedilip yazıya dökülür ama canlı konuşmacı tanıma ve ses parmak izi çalışmaz; not araması anlamsal değil anahtar sözcükle yapılır (README).
- Homebrew cask topluluk tarafından tutuluyor, resmî indirme Releases sayfası (README).
- Sorunlar için belgelerde ayrı bir Troubleshooting sayfası var.

## Bağlantılar

- Repo: https://github.com/OpenWhispr/openwhispr
- Site: https://openwhispr.com
- İndirme: https://github.com/OpenWhispr/openwhispr/releases/latest (son sürüm v1.12.2, 25 Kasım 2026)
- Belgeler: https://docs.openwhispr.com (başlangıç: https://docs.openwhispr.com/quickstart, platformlar: https://docs.openwhispr.com/platform/macos, MCP: https://docs.openwhispr.com/integrations/mcp, sorun giderme: https://docs.openwhispr.com/troubleshooting)
- API: https://docs.openwhispr.com/api/overview
- Değişiklik günlüğü: https://github.com/OpenWhispr/openwhispr/blob/main/CHANGELOG.md
- Issues: https://github.com/OpenWhispr/openwhispr/issues
- Video: Haftanın Popüler Repoları, 3 Aralık 2026 Short'u

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-03-1 videosu için hazırlandı: https://www.youtube.com/shorts/p5zOJetBo5g. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
