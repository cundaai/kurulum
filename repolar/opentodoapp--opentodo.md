---
repo: OpenTodoApp/OpenTodo
url: https://github.com/OpenTodoApp/OpenTodo
lisans: AGPL-3.0
surum: v1.11.0 (2026-11-28)
readme_tarihi: 2026-11-29
dogrulama: denenmedi
bolum: trend-short/t2026-11-30-1
ozet: Kendi sunucunda çalıştırdığın, telefonda ve bilgisayarda çevrimdışı da çalışan açık kaynak görev yöneticisi.
---

# OpenTodo — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenTodo, kendi sunucunda çalıştırdığın ya da barındırma hizmetiyle kullandığın ücretsiz, açık kaynak bir görev listesi uygulaması. README'ye göre local-first çalışır: her telefon ve bilgisayar görevlerin tam kopyasını tutar, bağlantı yokken de çalışır, bağlantı gelince değişiklikler eşitlenir. Listeleri ailenle ya da ekibinle paylaşabilirsin. Sunucu tek bir Go binary ya da tek bir container ve tek bir SQLite dosyasıdır; başka servis gerektirmez. Görevi konuşur gibi yazabilirsin: README'deki örnekte `Call Sarah next Wed 3pm #work p1` tarih, saat, proje ve önceliği ayarlar. iPhone, iPad ve Android uygulamaları senin sunucuna bağlanır; bilgisayarda web uygulaması sunucudan kurulur. Lisansı AGPL-3.0; README "No paid tier, no account with us, no telemetry" diyor. Kurulum, güncelleme ve yedekleme kendi sunucunda sana düşer.

## Gereksinimler

- Docker ile çalıştırmak için Docker (imaj `linux/amd64` ve `linux/arm64` için yayınlanıyor).
- Ya da Linux, macOS veya Windows (amd64 ya da arm64) için hazır tek dosya: Releases sayfasındaki `opentodo-<os>-<arch>`.
- Kaynaktan derlemek için Go 1.27+, Node 22+ ve GNU make.
- Kurmadan denemek için yalnız tarayıcı: https://demo.open-todo.app
- Sunucu kurmak istemiyorsan README'deki barındırma seçenekleri: PikaPods, Railway.

## Kurulum

Kendi makinende ya da sunucunda 30 saniyede deneme (README):

```bash
docker run -d -p 8080:8080 -v opentodo-data:/data ghcr.io/opentodoapp/opentodo:stable
```

Docker Compose ile:

```bash
git clone https://github.com/OpenTodoApp/OpenTodo.git
cd OpenTodo
docker compose up -d
```

Veriler `opentodo-data` volume'unda tutulur. İnternete açık bir sunucuda kurulumu başlattıktan hemen sonra bitir ya da `OPENTODO_SETUP_CODE=required` ayarla (README'deki "setup code" bağlantısı). Reverse proxy arkasındaysan `OPENTODO_BASE_URL=https://todo.example.com` ayarla.

Tek dosya: Releases sayfasından `opentodo-<os>-<arch>` dosyasını indirip çalıştır; 8080 portunda açılır, verisini `./data` altında tutar.

Kaynaktan (Go 1.27+, Node 22+, GNU make):

```bash
git clone https://github.com/OpenTodoApp/OpenTodo.git
cd OpenTodo
make run
```

`make run` web uygulamasını ve sunucuyu `bin/opentodo` olarak derleyip 8080 portunda başlatır.

## İlk çalıştırma

1. Sunucuyu yukarıdaki yollardan biriyle başlat.
2. Tarayıcıda http://localhost:8080 adresini aç. README'ye göre ilk ziyaret hesabını oluşturur; ayar gerekmez.
3. Görev kutusuna görevi doğal cümleyle yaz (README örneği: `Call Sarah next Wed 3pm #work p1`). Yeri belirtilmeyen görev Inbox'a düşer.
4. Başka kişi eklemek için kayıt kapalı kalsın, davet bağlantısı gönder (README'deki "managing users" belgesi).
5. Telefon için iPhone, iPad ya da Android uygulamasını kurup kendi sunucunun adresine bağla.

Ayarların hepsi isteğe bağlı ortam değişkenleri; liste README'deki configuration reference belgesinde. Kendi istemcini yazmak istersen her sunucu API'sini `/api/v1/openapi.json` adresinde tanımlar; API token'ı Settings → Integrations → API tokens altından alınır.

## Sık takılınan yerler

- İnternete açık sunucuda kurulumu başlatıp bırakma: ilk ziyaret hesabı oluşturduğu için ya hemen bitir ya da `OPENTODO_SETUP_CODE=required` kullan (README).
- Reverse proxy arkasında `OPENTODO_BASE_URL` ayarlanmazsa bağlantılar yanlış adrese gidebilir; README bu değişkeni ayarlamayı söylüyor.
- İmaj etiketleri: `:stable` son sürüm, `:1` her 1.x sürümü, `:latest` main dalını izler (README). Kararlı kullanım için `:stable` ya da sabit sürüm etiketi seç.

## Bağlantılar

- Repo: https://github.com/OpenTodoApp/OpenTodo
- Site: https://open-todo.app · Demo: https://demo.open-todo.app
- Sürümler: https://github.com/OpenTodoApp/OpenTodo/releases (son sürüm v1.11.0, 28 Kasım 2026)
- Kendi sunucunda barındırma rehberi: https://github.com/OpenTodoApp/OpenTodo/blob/main/docs/self-hosting/README.md
- Issues: https://github.com/OpenTodoApp/OpenTodo/issues
- Video: Haftanın Popüler Repoları, 30 Kasım 2026 Short'u

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-11-30-1 videosu için hazırlandı: https://www.youtube.com/shorts/OAxrgLQ0IUo. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
