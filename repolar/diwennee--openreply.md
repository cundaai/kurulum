---
repo: diwennee/openreply
url: https://github.com/diwennee/openreply
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-11-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-25-3
ozet: Instagram'da belirlenen kelimeyi yorum yazana Meta'nın resmî API'ıyla otomatik özel mesaj gönderen, kendi sunucunda çalışan araç.
---

# openreply — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenReply, Instagram gönderilerindeki yorumları izler; yorum belirlediğin bir kelimeyle eşleşince o kişiye bağlantını özel mesajla gönderir, istersen yorumun altına herkese açık bir cevap da yazar. Meta'nın resmî API'ını kullanır, Instagram parolası istemez. README'ye göre yazılım ücretsizdir ve kendi altyapında çalışır; barındırma ve isteğe bağlı sağlayıcı masrafları ayrıdır. Hazır bir barındırılan plan yoktur: openreply.diwen.dev yalnız panelin demosudur, orada açılan hesap mesaj göndermez. Lisansı MIT.

Kurulumun ayrıntıları reponun docs/setup.md belgesinden.

## Gereksinimler

- Instagram Business ya da Creator hesabı (kişisel hesap bağlanamaz)
- PostgreSQL ve Redis
- Herkese açık bir HTTPS adresi
- Sürekli çalışan bir worker
- Giriş e-postaları için Resend hesabı ya da kendi e-posta sunucun
- Instagram bağlantısı: kendi Meta uygulaman ya da ücretli Zernio hizmeti (README'ye göre Zernio projenin sponsoru)

## Kurulum

Yerelde çalıştırmak için:

```bash
git clone https://github.com/diwenne/openreply.git
cd openreply
npm install
cp .env.example .env      # then fill in the values, see docs/setup.md
docker-compose up -d      # starts Postgres and Redis
npm run db:generate
npm run db:migrate
```

Node kurmadan, sürekli açık tek makinede hepsini Docker ile çalıştırmak için (docs/setup.md):

```bash
cp .env.example .env      # fill in the values, see "Environment variables"
docker compose -f docker-compose.yml -f docker-compose.app.yml up -d --build
```

Sunucuda önerilen düzen: web uygulaması Vercel'de; worker, Postgres ve Redis Railway'de. Adımları docs/setup.md anlatır.

## İlk çalıştırma

1. İki süreci ayrı terminallerde başlat:

```bash
npm run dev               # web app on http://localhost:3000
npm run worker            # in a second terminal, this sends the DMs
```

2. Settings bölümünde Instagram Business ya da Creator hesabını bağla.
3. Bir kampanya oluştur ve anahtar kelimeyi yaz.
4. Başka bir hesaptan o kelimeyi yorum olarak yazıp dene.

Yerelde webhook alabilmek için HTTPS tüneli gerekir (docs/setup.md):

```bash
ngrok http 3000
```

## Sık takılınan yerler

- Yorum geliyor ama mesaj gitmiyorsa önce worker'ın çalıştığına bak (README).
- ManyChat ya da başka bir araçtan geçiyorsan önce onu Instagram hesabından ayır; yoksa düğmeler "not the thread owner" hatası verir (README).
- `ENCRYPTION_KEY` web uygulamasında ve worker'da aynı olmalı (docs/setup.md).
- Instagram'ın kuralları, izinleri ve gönderim sınırları geçerliliğini korur; README saatte 750 özel yanıt sınırını anıyor, fazlası sıraya alınır.

## Bağlantılar

- Repo: https://github.com/diwennee/openreply
- Site: https://openreply.dev
- Kurulum belgesi: https://github.com/diwennee/openreply/blob/main/docs/setup.md
- Issues: https://github.com/diwennee/openreply/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-25-3 videosu için hazırlandı: https://www.youtube.com/shorts/T1yXuRmu3H8. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
