---
repo: malisper/pgrust
url: https://github.com/malisper/pgrust
lisans: AGPL-3.0
surum: v0.4-beta (2026-10-22)
readme_tarihi: 2026-11-18
dogrulama: denenmedi
bolum: trend-short/t2026-11-30-3
ozet: Rust ile yeniden yazılmış, Postgres 18 ile wire ve SQL uyumlu, Postgres verisi üzerinde hızlı analiz için tasarlanmış veritabanı.
---

# pgrust — kurulum ve ilk örnek

> **Bu belge, README'nin 18 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

pgrust, Rust ile yeniden yazılmış, Postgres uyumlu bir veritabanı; README'ye göre Postgres verin üzerinde hızlı analiz için tasarlanmış, Postgres'in yerine doğrudan konabilecek bir sürüm. Postgres 18 ile wire ve SQL lehçesi uyumlu olduğu için mevcut driver, ORM, psql ve araçlar değişmeden çalışır. README'de sayılan parçalar: Gravity adlı vectorized, push-based, JIT derlemeli sorgu motoru; thread tabanlı eşzamanlılık; tek bir sorgunun veritabanını çökertmesini önlemeye yönelik sorgu zamanlayıcı; makineye göre boyutlanan otomatik bellek yöneticisi. Columnar tablolar (`pgrcolumnar`) destekleniyor. Son sürüm v0.4-beta, yani henüz beta. Lisansı AGPL-3.0.

## Gereksinimler

- Kurmadan denemek için tarayıcı: https://pgrust.com (WebAssembly'ye derlenmiş tam bir pgrust sunucusu).
- Hazır paketler için Linux'ta glibc 2.34 ya da üstü (Debian 12, Ubuntu 22.04, RHEL/Rocky 9 ve sonrası) ya da macOS 11 ya da üstü. Paketler kendi `bin/postgres`, `bin/initdb` ve `bin/psql` dosyalarını taşır; ayrıca PostgreSQL kurmak gerekmez.
- Docker ile çalıştırmak için Docker (`malisper/pgrust:v0.4-beta` imajı amd64 ve arm64).
- Kaynaktan derlemek için Rust toolchain (rustup; `rust-toolchain.toml` Rust 1.96.0'ı sabitler) ve RE2 regex kütüphanesi.

## Kurulum

Linux (README; `PLATFORM` değerini tablodaki paketlerden seç: linux-x86_64, linux-aarch64, linux-x86_64-znver3 ya da linux-aarch64-neoverse-v2):

```bash
PLATFORM=linux-x86_64

curl -LO "https://pgrust.com/downloads/v0.4-beta/pgrust-0.4-beta-$PLATFORM.tar.gz"
curl -LO "https://pgrust.com/downloads/v0.4-beta/pgrust-0.4-beta-$PLATFORM.tar.gz.sha256"
sha256sum -c "pgrust-0.4-beta-$PLATFORM.tar.gz.sha256"
tar xzf "pgrust-0.4-beta-$PLATFORM.tar.gz"
cd pgrust-0.4-beta-linux-*/
```

macOS (`PLATFORM`: macos-arm64, macos-x86_64 ya da macos-universal):

```bash
PLATFORM=macos-arm64

curl -LO "https://pgrust.com/downloads/v0.4-beta/pgrust-0.4-beta-$PLATFORM.tar.gz"
curl -LO "https://pgrust.com/downloads/v0.4-beta/pgrust-0.4-beta-$PLATFORM.tar.gz.sha256"
shasum -a 256 -c "pgrust-0.4-beta-$PLATFORM.tar.gz.sha256"
tar xzf "pgrust-0.4-beta-$PLATFORM.tar.gz"
cd "pgrust-0.4-beta-$PLATFORM"
```

Docker (resmî `postgres` imajıyla aynı ortam değişkenleri; parolayı kendin belirle):

```bash
docker run -d --name pgrust -e POSTGRES_PASSWORD=<PAROLA> -p 5432:5432 malisper/pgrust:v0.4-beta
```

Kaynaktan derleme: önce RE2 ve araçlar (Debian/Ubuntu: `sudo apt-get install -y build-essential pkg-config libre2-dev`, macOS: `brew install re2 pkg-config`), sonra:

```bash
cargo build --release --locked -p main_main -p initdb
```

## İlk çalıştırma

Paketten kurduysan, paketin klasöründe veri klasörünü oluştur ve sunucuyu başlat (README; sunucu ön planda çalışır ve bu terminale log yazar):

```bash
bin/initdb -D /tmp/pgrust-data --no-locale --encoding UTF8 -U postgres

ulimit -s 65520
RUST_MIN_STACK=33554432 bin/postgres \
  -D /tmp/pgrust-data \
  -k /tmp -p 5432 \
  -c listen_addresses= \
  -c io_method=sync \
  -c max_stack_depth=60000
```

Sunucu açık kalsın, aynı klasörde ikinci bir terminalden bağlan:

```bash
bin/psql -h /tmp -p 5432 -U postgres -c "select version()"
```

README'ye göre çıktıda `PostgreSQL 18.6 (pgrust 0.4-beta, build <commit>) on ...` görmelisin.

Docker ile kurduysan:

```bash
psql -h localhost -p 5432 -U postgres
docker exec -it pgrust psql -U postgres
```

Columnar tablo denemek için (README):

```sql
CREATE ACCESS METHOD pgrcolumnar TYPE TABLE HANDLER heap_tableam_handler;

CREATE TABLE events (id bigint, kind text, val double precision, at timestamp)
  USING pgrcolumnar;
```

## Sık takılınan yerler

- `FATAL: lock file "/tmp/.s.PGSQL.5432.lock" already exists` hatası: 5432 portunu büyük olasılıkla makinedeki başka bir Postgres kullanıyor. pgrust'ı `-p 5433` ile başlat ve `psql -h /tmp -p 5433 -U postgres` ile bağlan; bağlandıktan sonra `select version()` ile doğru sunucuda olduğunu kontrol et (README).
- `could not open directory "/usr/local/pgsql/share/timezone"` hatası: sunucu share dosyalarını bulamıyor. `bin/postgres`'i açılmış paketin içinden, `bin/share` yanından taşımadan çalıştır (README).
- macOS'ta tarayıcıyla indirilen dosyalar Gatekeeper'a takılabilir ("Apple could not verify ..."). README `curl` ile indirmeyi öneriyor; tarayıcıyla indirdiysen `xattr -dr com.apple.quarantine pgrust-0.4-beta-$PLATFORM` ya da Sistem Ayarları > Gizlilik ve Güvenlik > "Open Anyway".
- Docker'da `malisper/pgrust:latest` hâlâ v0.3'ü gösteriyor; bu sürüm için `v0.4-beta` etiketini kullan. v0.3 ile yazılmış columnar tablolar v0.4-beta'da reddedilir, v0.3 ikilisiyle `pg_dump` alıp geri yüklemek gerekir (README).
- Durdurmak için sunucunun terminalinde Ctrl-C; veri klasörünü silmek (`rm -rf /tmp/pgrust-data`) içindeki bütün veriyi siler.

## Bağlantılar

- Repo: https://github.com/malisper/pgrust
- Site, tarayıcıda deneme ve indirmeler: https://pgrust.com · https://pgrust.com/downloads/v0.4-beta/
- Docker imajı: https://hub.docker.com/r/malisper/pgrust
- Sürümler: https://github.com/malisper/pgrust/releases (son sürüm v0.4-beta, 22 Ekim 2026)
- Issues: https://github.com/malisper/pgrust/issues
- Video: Haftanın Popüler Repoları, 30 Kasım 2026 Short'u

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-11-30-3 videosu için hazırlandı: https://www.youtube.com/shorts/tEYhwQNy_5A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
