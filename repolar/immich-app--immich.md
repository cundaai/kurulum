---
repo: immich-app/immich
url: https://github.com/immich-app/immich
lisans: AGPL-3.0
surum: v4.0.1 (2026-12-21)
readme_tarihi: 2026-11-23
dogrulama: denenmedi
bolum: 2026-W52-2
ozet: Fotoğraf ve videolarını kendi sunucunda saklayıp telefondan otomatik yedekleyen, yüksek başarımlı açık kaynak fotoğraf arşivi.
---

# Immich — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README kurulumu kendisi anlatmıyor, immich.app'teki belgelere yönlendiriyor. Aşağıdaki adımlar reponun belgelerinden: docs/docs/overview/quick-start.mdx ve Docker Compose kurulum adımları (23 Aralık 2026'da okundu).

## Ne işe yarar

Immich, fotoğraf ve videolarını kendi sunucunda tuttuğun bir arşiv uygulaması. Web arayüzü ve iOS ile Android uygulaması var; telefondaki fotoğraflar sunucuya yedekleniyor. README'nin uyarısı açık: değerli fotoğrafların için her zaman 3-2-1 yedek planı uygula (üç kopya, iki ayrı ortam, biri başka yerde). Arayüz Türkçe dahil birçok dilde. Kurmadan önce demo.immich.app adresinde demo var; telefon uygulamasında sunucu adresi olarak da bu adres kullanılabiliyor. Lisansı AGPL-3.0, son sürümü v4.0.1 (21 Aralık 2026).

## Gereksinimler

- En az 6 GB bellek ve 2 işlemci çekirdeği olan bir makine (hızlı başlangıç belgesi).
- Docker (Docker Compose ile).
- Fotoğraflar için yeterli boş disk alanı.

## Kurulum

1. Bir klasör aç ve içine gir:

```bash
mkdir ./immich-app
cd ./immich-app
```

2. `docker-compose.yml` ve `.env` dosyalarını indir:

```bash
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
```

3. `.env` dosyasını düzenle: `UPLOAD_LOCATION` değerine fotoğrafların saklanacağı, yeterince boş yeri olan yeni bir klasörü yaz; `DB_PASSWORD` değerini kendine özgü bir değerle değiştir (belge yalnız `A-Za-z0-9` karakterlerini öneriyor); saat dilimi için `TZ=` satırını aç.

4. Container'ları arka planda başlat:

```bash
docker compose up -d
```

## İlk çalıştırma

1. Tarayıcıda `http://<makinenin-ip-adresi>:2283` adresini aç ve **Getting Started** düğmesine bas. İlk kaydolan kullanıcı yönetici olur; başka kullanıcıları o ekler.
2. Web arayüzünden bir fotoğraf yükle.
3. Telefona Immich uygulamasını kur, sunucu adresini gir ve aynı hesapla oturum aç; web'den yüklediğin fotoğrafı orada görmelisin.
4. Telefondan yedeklemeyi başlat. Çok fotoğraf varsa ilk yedekleme uzun sürer; belge önce birkaç fotoğrafla başlamayı öneriyor. İşlemeyi **Job Queues** sekmesinden izleyebilirsin.

## Sık takılınan yerler

- Immich'in yerleşik veritabanı yedeği yalnız meta veriyi ve kullanıcı bilgilerini içerir; `UPLOAD_LOCATION` içindeki fotoğraf ve videoların yedeğini ayrıca kendin almalısın (hızlı başlangıç belgesi).
- Google Fotoğraflar'daki arşivini Google Takeout ile aktarmak için belge topluluğun immich-go aracını gösteriyor.
- Var olan bir fotoğraf klasörünü taşımadan eklemek için "External Library" özelliği var.

## Bağlantılar

- Repo: https://github.com/immich-app/immich
- Belgeler ve kurulum: https://immich.app/
- Demo: https://demo.immich.app
- Sürümler: https://github.com/immich-app/immich/releases (son sürüm v4.0.1, 21 Aralık 2026)
- Issues: https://github.com/immich-app/immich/issues
- Video: Haftanın Popüler Repoları, 21–23 Aralık 2026 bölümü (listenin 6. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-2 bölümü](../bolumler/2026-W52-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=LA3G4YNf04A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
