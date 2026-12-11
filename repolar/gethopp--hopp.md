---
repo: gethopp/hopp
url: https://github.com/gethopp/hopp
lisans: AGPL-3.0
surum: v1.0.33 (2026-10-17)
readme_tarihi: 2026-05-06
dogrulama: denenmedi
bolum: trend-short/t2026-12-10-1
ozet: Geliştiriciler için açık kaynak ekran paylaşımı ve uzaktan pair programming uygulaması; backend'i kendi sunucunda da çalışır.
---

# hopp — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Mayıs 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Hopp, geliştiriciler için yapılmış açık kaynak bir ekran paylaşımı ve uzaktan pair programming uygulaması. README kendini "OSS Tuple alternative" olarak tanıtıyor; Pop, Drovio ve Coscreen'e de açık kaynak seçenek olarak anılıyor. Tauri ve Rust ile yazılmış masaüstü uygulaması; WebRTC altyapısı LiveKit üzerinde. README'ye göre gecikme 100 ms'nin altında, bir odada 10 kişiye kadar mob programming yapılabiliyor ve bağlantı paylaşmadan tek tıkla eşleşiliyor. Backend'i iki yoldan seçersin: hazır bulut hizmeti (gethopp.app, README'ye göre 14 günlük deneme) ya da kendi sunucunda çalıştırdığın backend. Lisansı AGPL-3.0.

## Gereksinimler

- Masaüstü uygulaması için macOS (kararlı) ya da Windows (alpha).
- Kendi sunucunda çalıştırmak için: Docker ve Docker Compose, bir alan adı (README'deki örnek `.env` dosyasında `DOMAIN` ve gizli anahtarlar düzenleniyor). Kendi sunucu kurulumu Postgres, Redis, LiveKit ve otomatik TLS için Caddy içeriyor.
- Kendi sunucunda çalıştırdığında kurulum, güncelleme ve bakım sende.

## Kurulum

README'de "Installation" başlığı yok; README'deki "Try Hopp" adımları ve "Self-host" bölümü şunu anlatıyor:

1. Masaüstü uygulamasını indir: README'deki Download bağlantısı (https://www.gethopp.app), macOS ya da Windows.
2. Backend'i seç: hazır bulut için gethopp.app'te hesap aç; ya da kendi backend'ini çalıştır (hesap gerekmez).

Kendi sunucunda çalıştırmak için README'deki komutlar:

```bash
git clone https://github.com/gethopp/hopp.git
cd hopp/selfhost
cp .env.example .env   # edit DOMAIN + secrets
docker compose up -d   # for localhost see full guide in selfhost/README.md
```

`.env` dosyasında alan adını ve gizli değerleri kendin doldur (örneğin `<GIZLI_DEGER>`); localhost'ta denemek için README `selfhost/README.md` dosyasındaki tam rehbere yönlendiriyor. Ayrıntılı rehber: docs.gethopp.app/open-source/self-hosting.

## İlk çalıştırma

README'ye göre akış: masaüstü uygulamasını aç, backend'ini seç (bulut ya da kendi sunucun), takım arkadaşının adına tıkla ve eşleşmeye başla; bağlantı paylaşmak ya da ayrıca bir ayar yapmak gerekmiyor. README adım adım bir ilk oturum örneği vermiyor; ayrıntılar için docs.gethopp.app belgelerine bak.

## Bağlantılar

- Repo: https://github.com/gethopp/hopp
- Web sitesi ve indirme: https://www.gethopp.app
- Kendi sunucunda kurulum rehberi: https://docs.gethopp.app/open-source/self-hosting
- Issues: https://github.com/gethopp/hopp/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-10-1 videosu için hazırlandı: https://www.youtube.com/shorts/9rEbIHiw3D0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
