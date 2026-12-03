---
repo: datazip-inc/olake-go
url: https://github.com/datazip-inc/olake-go
lisans: Apache-2.0
surum: v1.2.3 (2026-11-28)
readme_tarihi: 2026-11-23
dogrulama: denenmedi
bolum: 2026-W49-2
ozet: Postgres, MySQL, MongoDB gibi veritabanlarını, Kafka'yı ve S3'ü web arayüzü ya da CLI ile Apache Iceberg veya Parquet tablolarına kopyalayan açık kaynak veri aktarım motoru.
---

# olake-go — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OLake Go, işlem veritabanlarını (PostgreSQL, MySQL, MongoDB, Oracle, DB2, MSSQL), Apache Kafka'yı ve S3'ü açık lakehouse biçimlerine, Apache Iceberg tablolarına ya da düz Parquet'e kopyalayan yüksek performanslı bir veri aktarım motoru. Tam yükleme ve CDC (değişiklik yakalama) ile çalışır, şemayı kendisi keşfeder ve şema değişikliklerini izler. README'nin rakamları: Postgres'te saniyede 580 bin, MySQL'de 139 bin satır. Glue, Hive, JDBC ve REST Iceberg kataloglarını destekler; README'ye göre Spark, Flink, Kafka ya da Debezium gerekmez. Basit bir web arayüzü ve CLI'ı var. Eskiden `datazip-inc/olake` adındaydı; Iceberg tablo bakımı ayrı repoda (`datazip-inc/olake-fusion`). Lisansı Apache-2.0.

## Gereksinimler

- Docker ve Docker Compose (README'nin önerdiği arayüzlü kurulum için).
- Kopyalanacak bir kaynak (veritabanı, Kafka ya da S3) ve yazılacak bir hedef (Iceberg kataloğu ya da Parquet için depolama). Bağlantı bilgileri arayüzde girilir.

## Kurulum

README'nin önerdiği yol, arayüz, backend ve bütün bağımlılıklarla tüm yığını Docker Compose ile başlatmak:

```sh
curl -sSL https://raw.githubusercontent.com/datazip-inc/olake-ui/master/docker-compose-v1.yml | docker compose -f - up -d
```

Diğer yollar README'de yalnız bağlantı olarak veriliyor: Helm ile Kubernetes, tek başına Docker konteyneri (CLI), EC2 ya da Kubernetes üzerinde Airflow. Komutları README'de yok; olake.io belgelerinde.

## İlk çalıştırma

1. Tarayıcıda http://localhost:8000 adresini aç ve README'de yazan varsayılan kullanıcı adı ve şifreyle gir. Varsayılan bilgiler herkesçe bilinir; kurulumu başkalarının erişebileceği bir yerde çalıştıracaksan bunları değiştir.
2. **Source** sekmesinde **Create Source** ile kaynak bağlantını kur.
3. **Destination** sekmesinde **Create Destination** ile hedefini kur.
4. **Jobs** sekmesinde **Create Job**: işe bir ad ver, zamanlamayı seç, kaynağı ve hedefi seçip **Next** ile ilerle.
5. Kopyalanacak tabloları (stream) seç ve her biri için aktarım kipini belirle: `CDC`, `Full Refresh` ya da `Incremental`.

Ayrıntılı anlatım: https://olake.io/docs/getting-started/creating-first-pipeline/

İleri kullanım ve otomasyon için CLI dört temel komutla çalışır: `spec` (bağlayıcı ayarının JSON şeması), `check` (bağlantıyı doğrular), `discover` (kaynaktaki tabloları ve şemalarını listeler), `sync` (aktarımı çalıştırır); ayrıca `clear-destination`, `streams.json` içinde seçili tabloların hedefteki verisini siler. README CLI komut satırlarını vermiyor; kullanım için https://olake.io/docs/install/docker-cli/ adresine bak.

## Bağlantılar

- Repo: https://github.com/datazip-inc/olake-go
- Site ve belgeler: https://olake.io/olake-go/ · https://olake.io/docs
- Hızlı başlangıç (arayüz): https://olake.io/docs/getting-started/quickstart/
- Kubernetes: https://olake.io/docs/install/kubernetes
- Arayüz reposu: https://github.com/datazip-inc/olake-ui
- Tablo bakımı: https://github.com/datazip-inc/olake-fusion
- Sürümler: https://github.com/datazip-inc/olake-go/releases (son sürüm v1.2.3, 28 Kasım 2026)
- Issues: https://github.com/datazip-inc/olake-go/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 2 Aralık 2026 Çarşamba bölümü (listenin 5. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-2 bölümü](../bolumler/2026-W49-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=tqC0qDgWUKs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
