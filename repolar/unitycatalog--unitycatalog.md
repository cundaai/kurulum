---
repo: unitycatalog/unitycatalog
url: https://github.com/unitycatalog/unitycatalog
lisans: Apache-2.0
surum: v0.8.0 (2026-12-10)
readme_tarihi: 2026-12-16
dogrulama: denenmedi
bolum: trend-short/t2026-12-19-5
ozet: Tablolar, dosyalar, agent'lar ve MCP'ler gibi veri ve yapay zekâ varlıklarının erişimini, denetimini ve güvenliğini tek arayüzde toplayan açık kaynak katalog.
---

# Unity Catalog — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Unity Catalog, veri ve yapay zekâ varlıkları için açık kaynak bir katalog ve yönetim katmanı. README'ye göre tablo verilerini, yapılandırılmamış dosyaları, agent'ları, MCP'leri ve diğer yapay zekâ varlıklarını tek arayüzden yönetir, denetler ve güvence altına alır. Delta Lake, Apache Iceberg ve Apache Hudi (UniForm ile), Parquet, JSON, CSV gibi biçimleri destekler; açık API'ları sayesinde katalogdaki veriyi birçok işlem motoru okuyabilir. Apache Hive metastore API'ı ve Apache Iceberg REST catalog API'ı ile de uyumlu. Proje, Linux Foundation'a bağlı LF AI and Data Foundation'da sandbox projesi. Lisansı Apache-2.0.

## Gereksinimler

- Reponun bir kopyası (clone).
- `JAVA_HOME` ortam değişkeni JDK 17 ya da sonrasını göstermeli (README'ye göre 17, 21 ve 25 denendi).
- Derleme için repodaki sbt (`build/sbt`).
- İsteğe bağlı: DuckDB (sürüm 1.0) ile sorgu denemek için; arayüz için Node ve Bun; ya da hepsinin yerine Docker.

## Kurulum

Repoyu klonladıktan sonra projeyi derle:

```sh
build/sbt package
```

Spark entegrasyonu dahil tam derleme için:

```sh
build/sbt clean package publishLocal
```

Docker tercih edersen README `docker compose up` diyor (ayrıntı reponun docs/docker_compose.md belgesinde).

## İlk çalıştırma

1. Reponun kök klasöründe sunucuyu başlat ve bu terminali açık bırak:

```sh
bin/start-uc-server
```

2. Başka bir terminalde tabloları listele:

```sh
bin/uc table list --catalog unity --schema default
```

   Bütün içeriği görmek için her komuta `--output jsonPretty` ekleyebilirsin.
3. Bir tablonun bilgisine bak ve Delta tablosundan bir parça oku:

```sh
bin/uc table get --full_name unity.default.numbers
```

```sh
bin/uc table read --full_name unity.default.numbers
```

4. DuckDB ile sorgulamak için `duckdb` çalıştır, kabukta eklentileri kur ve UC'ye bağlan:

```sql
install uc_catalog from core_nightly;
load uc_catalog;
install delta;
load delta;
```

```sql
CREATE SECRET (
      TYPE UC,
      TOKEN 'not-used',
      ENDPOINT 'http://127.0.0.1:8080',
      AWS_REGION 'us-east-2'
 );
```

```sql
ATTACH 'unity' AS unity (TYPE UC_CATALOG);
```

```sql
SHOW ALL TABLES;
SELECT * from unity.default.numbers;
```

   Çıkmak için Ctrl+D, Ctrl+C ya da `.exit`.
5. Arayüz için sunucu açıkken yeni bir terminalde (Node ve Bun gerekli):

```
cd /ui
bun install
bun run start
```

## Sık takılınan yerler

- DuckDB eklentilerini daha önce kurduysan README önce `update extensions` çalıştırıp DuckDB'yi yeniden başlatmanı söylüyor.
- Şirket güvenlik duvarı arkasında Docker imajı derliyorsan sunucu için `MAVEN_PROXY_URL`, arayüz için `NPM_PROXY_URL` ortam değişkenini ver; proxy gerekmiyorsa komutlar değişkensiz de çalışır.
- Sunucuyu dağıtmak için `build/sbt createTarball` bir tarball üretir; ayrıntı reponun docs/server/deployment.md belgesinde.

## Bağlantılar

- Repo: https://github.com/unitycatalog/unitycatalog
- Site: https://unitycatalog.io/
- Sürümler: https://github.com/unitycatalog/unitycatalog/releases (son sürüm v0.8.0, 10 Aralık 2026)
- Belgeler: reponun docs/ klasörü (Docker Compose, dağıtım)
- Issues: https://github.com/unitycatalog/unitycatalog/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-19-5 videosu için hazırlandı: https://www.youtube.com/shorts/EhzOZcbiuFM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
