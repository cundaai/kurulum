---
repo: laravel/rust
url: https://github.com/laravel/rust
lisans: MIT
surum: v0.3.0 (2026-12-08)
readme_tarihi: 2026-12-02
dogrulama: denenmedi
bolum: 2026-W50
ozet: Laravel'in Rust ile yazılmış, beta aşamasındaki full-stack web framework'ünün yeni uygulama şablonu.
---

# Laravel for Rust — kurulum ve ilk örnek

> **Bu belge, README'nin 2 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README kurulum adımı vermiyor; yalnız "installation guide" bağlantısını gösteriyor. Aşağıdaki komutlar bu bağlantıdaki resmî kurulum sayfasından (https://laravel.com/rust/docs/installation, 14 Aralık 2026'da okundu) olduğu gibi alındı.

## Ne işe yarar

Laravel for Rust, PHP dünyasındaki Laravel'in Rust ile yazılmış full-stack web framework'üdür. Routing, request doğrulama, session ve cache, ORM, veritabanı migration'ları, arka plan işleri (queue), workflow'lar ve gerçek zamanlı yayın (broadcasting) hazır gelir. Ön yüz Inertia ile React ya da Vue'dur. Axum ve Tokio üzerine kurulu, tamamen asenkron çalışır.

Bu repo (`laravel/rust`) framework'ün kendisi değil, **yeni uygulama şablonudur** (Cargo paketinin adı `laravel-rust-skeleton`; framework `laravel-rust` crate'i olarak gelir). PHP'deki `laravel/laravel` reposunun karşılığı. Kurulum sayfasına göre framework **beta** aşamasında: 1.0'dan önceki sürümlerde API ve ayarlar geriye uyumsuz değişebilir. Lisansı MIT.

## Gereksinimler

- Rust 1.99 ya da üstü (rustup ile kurulur; Rust zaten varsa `rustup update`).
- Node.js (LTS sürüm; ön yüz bununla derlenir).
- Git.
- Veritabanı: varsayılan PostgreSQL (yerelde `laravel` adlı veritabanı). SQLite ya da MySQL de seçilebilir. Kurulum sayfası yerel PostgreSQL için DBngin ve Postgres.app'i öneriyor.
- Şablonun `.env.example` dosyasında Redis adresi de var (`REDIS_URL=redis://127.0.0.1:6379`); varsayılan session ve cache sürücüsü veritabanı.

## Kurulum

Rust yoksa (macOS ve Linux; Windows'ta rustup.rs'den kurulum dosyası indirilir):

```shell
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Laravel CLI'yi kur (macOS ve Linux):

```shell
curl -fsSL https://laravel.com/install.sh | sh
```

Windows'ta PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

Kurulum `laravel` komutunu `~/.laravel/bin` altına koyar ve `PATH`'e ekler; kullanmadan önce yeni bir terminal aç. Doğru komutun bulunduğunu denetle (çıktı `Laravel CLI` ile başlamalı):

```shell
laravel --version
```

Yeni uygulamayı oluştur. Dil sorulduğunda Rust'ı seç (soruyu atlamak için `--rust` ekle):

```shell
laravel new example-app
cd example-app
```

CLI uygulamayı `example-app` klasörüne indirir, `.env` dosyasını oluşturur, ön yüz bağımlılıklarını kurar ve uygulamayı derler. Şifreleme anahtarını da üretip `.env` içindeki `APP_KEY` alanına yazar. `.env` dosyası gizli bilgiler taşır, commit etme.

## İlk çalıştırma

1. PostgreSQL'in çalıştığından emin ol (varsayılan bağlantı `.env` içinde `DATABASE_URL=postgres://postgres@127.0.0.1/laravel`). Sonra uygulama klasöründe tabloları oluştur; veritabanı yoksa komut oluşturmayı önerir:

```shell
laravel migrate
```

2. Uygulamayı, queue worker'ı ve Vite Plus'ı birlikte başlat:

```shell
laravel dev
```

3. Tarayıcıda http://127.0.0.1:8000 adresini aç; karşılama sayfası görünür. Rust kodunu ya da `.env` dosyasını değiştirdiğinde uygulama yeniden derlenip yeniden başlar.
4. Uygulamanın kendi komutlarını dene, örneğin route listesi (`laravel list` bütün komutları gösterir):

```shell
laravel route:list
```

PostgreSQL yerine SQLite istersen `Cargo.toml` içinde `laravel-rust` paketinin `database-postgres` özelliğini `database-sqlite` yap ve `.env` dosyasında şu satırları kullan:

```ini
DB_CONNECTION=sqlite
DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc
```

Production'a benzer çalıştırma (Vite'ı durdurduktan sonra):

```shell
npm run build
cargo run --release
```

## Sık takılınan yerler

- Laravel Herd ya da Composer ile kurulmuş eski Laravel kurulum aracı da `laravel` komutu getirir. `laravel --version` başka bir sürüm yazıyorsa `PATH`'te `~/.laravel/bin` öne alınmalı; hangi komutların bulunduğunu macOS ve Linux'ta `which -a laravel`, Windows'ta `Get-Command laravel -All` gösterir (kurulum sayfası).
- Sunucuya koymadan önce `.env` içinde `APP_ENV=production` ve `APP_DEBUG=false` olmalı; debug açıkken hata sayfası isteği ve route bilgisini herkese gösterir (kurulum sayfası).
- Framework beta: 1.0'a kadar güncellemelerde geriye uyumsuz değişiklik olabilir (kurulum sayfası).

## Bağlantılar

- Repo: https://github.com/laravel/rust
- Belgeler: https://laravel.com/rust/docs · Kurulum: https://laravel.com/rust/docs/installation
- Sürümler: https://github.com/laravel/rust/releases (son sürüm v0.3.0, 8 Aralık 2026)
- Issues: https://github.com/laravel/rust/issues · Güvenlik bildirimi: https://github.com/laravel/rust/security/policy
- Video: Haftanın Popüler Repoları, 7–13 Aralık 2026 Pazartesi bölümü (listenin 6. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50 bölümü](../bolumler/2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=uBaBwABImDU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
