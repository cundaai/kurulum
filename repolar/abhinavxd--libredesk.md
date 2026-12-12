---
repo: abhinavxd/libredesk
url: https://github.com/abhinavxd/libredesk
lisans: AGPL-3.0
surum: v2.10.0 (2026-12-02)
readme_tarihi: 2026-09-23
dogrulama: denenmedi
bolum: trend-short/t2026-12-11-3
ozet: E-posta, canlı sohbet ve WhatsApp mesajlarını tek gelen kutusunda toplayan, kendi sunucunda çalışan müşteri destek yazılımı.
---

# Libredesk — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Eylül 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Libredesk, e-posta, canlı sohbet ve WhatsApp konuşmalarını tek gelen kutusunda toplayan açık kaynak bir müşteri destek yazılımıdır. Sitene sohbet kutusu ekleyebilir, yardım merkezi yayınlayabilirsin; yapay zekâ asistanı yardım sayfalarından cevap verir ve gerekince konuşmayı ekibe devreder. Otomatik yönlendirme, hazır yanıtlar, yanıt süresi hedefleri ve memnuniyet ölçümü de var. Lisansı AGPL-3.0.

## Gereksinimler

- Docker yolu: Docker ve Docker Compose.
- Binary yolu: kendi kurduğun bir PostgreSQL. Railway anlatımına göre uygulama ayrıca Redis kullanıyor.
- WhatsApp için Meta Cloud API'a bağlı bir numara.

## Kurulum

Docker ile (bulunduğun klasöre compose ve örnek ayar dosyasını indirir, arka planda başlatır, sonunda `System` kullanıcısının parolasını sorar):

```shell
# Download the compose file and sample config file in the current directory.
curl -LO https://github.com/abhinavxd/libredesk/raw/main/docker-compose.yml
curl -LO https://github.com/abhinavxd/libredesk/raw/main/config.sample.toml

# Copy the config.sample.toml to config.toml and edit it as needed.
cp config.sample.toml config.toml

# Run the services in the background.
docker compose up -d

# Setting System user password.
docker exec -it libredesk_app ./libredesk --set-system-user-password
```

Docker'sız (binary): Releases sayfasından son sürümü indirip aç, `config.toml` dosyasını düzenle, `./libredesk --install` ile PostgreSQL veritabanını hazırla, `./libredesk --set-system-user-password` ile parolayı koy, `./libredesk` ile başlat.

Kendi sunucun yoksa README'deki Railway düğmesi uygulamayı, Postgres'i ve Redis'i tek tıkla kurar (Railway ayrı bir hizmettir).

## İlk çalıştırma

Tarayıcıda `http://localhost:9000` adresini aç; kullanıcı adı `System`, parola az önce koyduğun parola.

README bundan sonrasını (gelen kutusu, sohbet kutusu, WhatsApp bağlama) anlatmıyor; kurulum belgelerine yönlendiriyor: https://docs.libredesk.io/getting-started/installation

## Bağlantılar

- Repo: https://github.com/abhinavxd/libredesk
- Site ve canlı deneme: https://libredesk.io
- Belgeler: https://docs.libredesk.io/getting-started/installation
- İndirme: https://github.com/abhinavxd/libredesk/releases
- Issues: https://github.com/abhinavxd/libredesk/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-11-3 videosu için hazırlandı: https://www.youtube.com/shorts/qdp1gQD27pU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
