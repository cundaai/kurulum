---
repo: THU-MAIC/OpenMAIC
url: https://github.com/THU-MAIC/OpenMAIC
lisans: MIT
surum: v1.6.1 (2026-12-04)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-11-6
ozet: Bir konuyu ya da belgeyi yapay zekâ öğretmenli, interaktif bir derse çeviren açık kaynak platform.
---

# OpenMAIC — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenMAIC, yazdığın konuyu ya da yüklediğin belgeyi slaytlı, sınavlı ve interaktif deneyli bir derse çevirir. Dersi yapay zekâ öğretmeni sesli anlatır, beyaz tahtaya çizer; yapay zekâ sınıf arkadaşları tartışır ve sen de söz alabilirsin. Dersi PowerPoint, internetsiz açılan tek HTML dosyası ya da sınıf ZIP'i olarak dışa aktarabilirsin. Lisansı MIT (birkaç iç paketin kendi lisansı var).

## Gereksinimler

- Node.js 22.19 ya da üstü, pnpm 10 ya da üstü.
- PostgreSQL 16; geliştirme için `pnpm db:up` Docker'da başlatır (Docker gerekir).
- En az bir model anahtarı. Örnek ayar yalnız `OPENAI_API_KEY` ister; Anthropic, Gemini, Ollama ve başka sağlayıcılar da seçilebilir.

## Kurulum

```bash
git clone https://github.com/THU-MAIC/OpenMAIC.git
cd OpenMAIC
pnpm install
```

Ayar dosyalarını kopyala:

```bash
cp .env.example .env.local            # API keys and server options
cp openmaic.example.yml openmaic.yml  # which models the server uses
```

`.env.local` içine anahtarını yaz (`OPENAI_API_KEY=<API_ANAHTARI>`); başka sağlayıcı kullanacaksan `openmaic.yml` içindeki `providers` ve `slots` bölümlerini değiştir.

Veritabanını başlat:

```bash
pnpm db:up
```

Sonra `.env.local` içindeki yerel `DATABASE_URL` satırının başındaki yorum işaretini kaldır.

## İlk çalıştırma

```bash
pnpm dev
```

Tarayıcıda http://localhost:3000 adresini aç, öğrenmek istediğin konuyu yaz ya da belge ekle.

Docker ile (önce `.env.local` içine anahtarlarını yaz):

```bash
cp .env.example .env.local
# Edit .env.local with your API keys, then:
docker compose up --build
```

## Sık takılınan yerler

- `DATABASE_URL` yoksa sunucu açılmaz ve nasıl ekleneceğini yazar.
- 5432 portu doluysa `OPENMAIC_DB_PORT` ile başka port ver ve aynı portu `DATABASE_URL`'de kullan.
- Docker kurulumu tek kullanıcılıktır ve yalnız bu bilgisayardan açılır. Ağa açmadan önce uzun ve rastgele bir `ACCESS_CODE` koy; yoksa porta ulaşan herkes dersleri silebilir.
- Dersler sunucuda arka planda üretildiği için 1.2.0'dan beri Vercel gibi serverless yerlerde çalışmaz.
- `docker compose down -v` bütün dersleri siler; `-v` olmadan veriler kalır.

## Bağlantılar

- Repo: https://github.com/THU-MAIC/OpenMAIC
- Ayar belgesi: https://github.com/THU-MAIC/OpenMAIC/blob/main/packages/docs/content/docs/configuration.mdx
- Sürümler: https://github.com/THU-MAIC/OpenMAIC/releases
- Issues: https://github.com/THU-MAIC/OpenMAIC/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-11-6 videosu için hazırlandı: https://www.youtube.com/shorts/CpN6wN-0Z-o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
