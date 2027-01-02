---
repo: brightbeanxyz/brightbean-studio
url: https://github.com/brightbeanxyz/brightbean-studio
lisans: AGPL-3.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: yerine/y2026-W53
ozet: Sosyal medya gönderilerini tek ekrandan planlayan, onaya sunan ve yayınlayan, kendi sunucuna kurulabilen açık kaynak platform.
---

# brightbean-studio — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

BrightBean Studio, GitHub açıklamasında kendini Buffer, Sendible ve SocialPilot alternatifi olarak tanıtan bir sosyal medya yönetim platformu. Facebook, Instagram, LinkedIn, TikTok, YouTube, Pinterest, Threads, Bluesky, Google Business Profile, Mastodon ve DEV.to gönderilerini tek ekrandan planlar ve yayınlar. Takvimde sürükle bırak planlama, platforma göre ayrı metin, fikir panosu, müşterinin gönderiyi onaylayabildiği bir bağlantı ve performans ekranları var. Lisansı AGPL-3.0.

Kendi sunucuna kurarsan bakım, yedek ve güncelleme sende. README, kurulum gerektirmeyen ücretsiz bir barındırılan sürümden de söz ediyor: https://brightbean.xyz/studio/

## Gereksinimler

- Docker ile kurulum için Docker ve Docker Compose.
- Docker'sız yerel kurulum için Python 3.12+ ve Node.js 20+ (veritabanı olarak SQLite kullanılabilir).
- Bağlayacağın her platformun geliştirici sayfasından alınmış API bilgileri.

## Kurulum

Docker ile, kendi bilgisayarında:

```bash
git clone https://github.com/brightbeanxyz/brightbean-studio.git
cd brightbean-studio
cp .env.example .env
```

`.env` dosyasında `DATABASE_URL` satırını Docker servis adını gösterecek biçimde değiştir:

```
DATABASE_URL=postgres://postgres:postgres@postgres:5432/brightbean
```

Sonra başlat ve yönetici hesabını oluştur:

```bash
docker compose up -d --build
docker compose exec app python manage.py createsuperuser
```

Kendi sunucunda yayına almak için `.env` içinde `SECRET_KEY`, `DEBUG=false`, `ALLOWED_HOSTS`, `APP_URL` ve güçlü parolalı `DATABASE_URL` değerlerini ayarla, `Caddyfile` dosyasına alan adını yaz ve şunu çalıştır:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
docker compose exec app python manage.py createsuperuser
```

README'de Heroku, Render ve Railway için tek tıkla kurulum düğmeleri, ayrıca Docker'sız kurulum adımları da var.

## İlk çalıştırma

1. Tarayıcıda http://localhost:8000 adresini aç ve oluşturduğun yönetici hesabıyla gir.
2. Platform bilgilerini `.env` dosyasına ya da yönetim panelinde (`{APP_URL}/admin/`) **Credentials → Platform credentials** altına yaz.
3. Platformun geliştirici sayfasında yönlendirme adresini şu kalıpla tanıt:

```
{APP_URL}/social-accounts/callback/{platform}/
```

## Sık takılınan yerler

- TikTok için yönlendirme adresinde `tiktok` yerine `social1` yazılır; README, TikTok'un kendi adını içeren adresleri reddettiğini söylüyor.
- Kayıt ekranı varsayılan olarak herkese açıktır. Adresi bulan herkes hesap açmasın diye `SIGNUP_MODE=invite` ya da `SIGNUP_MODE=closed` kullan.
- Varsayılan dosya saklamada `/media/` altındaki yüklemeler girişsiz açılır; platformlar görselleri oradan çeker.
- Heroku, Render ve Railway'de yüklenen dosyalar yeniden kurulumda silinir; README bunlar için `STORAGE_BACKEND=s3` istiyor.

## Bağlantılar

- Repo: https://github.com/brightbeanxyz/brightbean-studio
- Site: https://brightbean.xyz/studio/
- Issues: https://github.com/brightbeanxyz/brightbean-studio/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki ["Boşuna para ödeme" derlemesi y2026-W53](../bolumler/yerine-y2026-W53.md) videosu için hazırlandı (yakında — 3 Oca 12:30). Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
