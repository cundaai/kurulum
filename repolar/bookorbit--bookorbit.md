---
repo: bookorbit/bookorbit
url: https://github.com/bookorbit/bookorbit
lisans: AGPL-3.0
surum: v3.12.0 (2026-12-05)
readme_tarihi: 2026-12-05
dogrulama: denenmedi
bolum: 2026-W50-3
ozet: E-kitap, PDF, çizgi roman ve sesli kitaplarını kendi sunucunda toplayan, kaldığın yeri bütün cihazlarda eşitleyen okuma platformu.
---

# BookOrbit — kurulum ve ilk örnek

> **Bu belge, README'nin 5 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

BookOrbit, e-kitaplarını, PDF'lerini, çizgi romanlarını ve sesli kitaplarını kendi sunucunda toplar. Tarayıcıda, iPhone, iPad ve Apple Watch'ta, Kobo ve KOReader'da okursun; kaldığın yer, altını çizdiklerin ve okuma durumun eşit kalır. E-kitapla sesli kitabı birleştirip okurken dinleyebilir, okuma istatistiklerini görebilir, Kindle'a gönderebilirsin. Birden fazla kullanıcı destekler; arayüzü 25 dilde. Lisansı AGPL-3.0.

## Gereksinimler

- Docker ve Docker Compose çalışan bir sunucu ya da bilgisayar.
- Sana ait kitap dosyalarının bulunduğu bir klasör.
- Uygulama verisi ve PostgreSQL için yerel disk. Ağ paylaşımındaki (SMB, NFS) kitaplıklar yalnız salt okunur bağlanırsa desteklenir.
- iPhone uygulaması için iOS 26 ve BookOrbit 3.0.0 ya da üstü.

## Kurulum

```bash
mkdir bookorbit && cd bookorbit
mkdir -p books data/app data/postgres
curl -fsSLo .env https://raw.githubusercontent.com/bookorbit/bookorbit/main/.env.example
curl -fsSLo docker-compose.yml https://raw.githubusercontent.com/bookorbit/bookorbit/main/docker-compose.yml
```

`.env` dosyasında şu değerleri doldur (her satırın sonunda değeri üreten komut yazıyor):

```dotenv
APP_URL=http://your-server-ip:3000   # the URL you'll open in your browser
BOOKS_HOST_PATH=./books              # folder on your server where your book files live

POSTGRES_PASSWORD=         # database password           - openssl rand -hex 24
JWT_SECRET=                # signs login tokens          - openssl rand -hex 32
SETUP_BOOTSTRAP_TOKEN=     # one-time setup wizard token - openssl rand -hex 16
```

Sonra başlat:

```bash
docker compose up -d
```

## İlk çalıştırma

Tarayıcıda `http://your-server-ip:3000` adresini aç (kendi bilgisayarında çalıştırıyorsan `your-server-ip` yerine `localhost`) ve kurulum sihirbazını `SETUP_BOOTSTRAP_TOKEN` değeriyle tamamla. Kitaplarını `books` klasörüne koyup bir kitaplık oluştur. Kurmadan denemek istersen README'de hesap istemeyen bir canlı demo bağlantısı var.

## Sık takılınan yerler

- İlk taramada izin hatası: kitap klasörünün sahibi UID 1000 değilse `.env` dosyasında `PUID` ve `PGID` değerlerini o kullanıcıya göre ayarla. README bunu en sık hata olarak gösteriyor.
- Dış dünyaya açacaksan reverse proxy ve HTTPS için resmî kurulum belgesini izle.

## Bağlantılar

- Repo: https://github.com/bookorbit/bookorbit
- Site: https://bookorbit.app
- Ayrıntılı kurulum: https://bookorbit.app/installation
- Depolama belgesi: https://github.com/bookorbit/bookorbit/blob/main/docs/STORAGE.md
- Sürümler: https://github.com/bookorbit/bookorbit/releases
- Issues: https://github.com/bookorbit/bookorbit/issues
- Video: Haftanın Popüler Repoları, 9–11 Aralık 2026 Cuma bölümü (listenin 7. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-3 bölümü](../bolumler/2026-W50-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=m2JY2KerDI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
