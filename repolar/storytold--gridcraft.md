---
repo: storytold/gridcraft
url: https://github.com/storytold/gridcraft
lisans: Apache-2.0
surum: v0.20.0 (2026-11-29)
readme_tarihi: 2026-12-30
dogrulama: denenmedi
bolum: trend-short/t2027-01-01-2
ozet: Excel dosyalarını açıp kaydeden, masaüstünde ve tarayıcıda çalışan açık kaynak tablo programı.
---

# gridcraft — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

GridCraft, Rust ile yazılmış bir tablo programı. macOS, Windows, Linux ve BSD'de uygulama olarak, tarayıcıda WebAssembly ile çalışır. Ana biçimi XLSX'tir; CSV ve TSV de açar. README'ye göre 500'den fazla fonksiyon, pivot table, koşullu biçimlendirme, on yedi grafik türü ve PDF çıktısı var. Abonelik, lisans sunucusu ve telemetri yok. Lisansı Apache-2.0.

## Gereksinimler

- Hazır sürüm için: macOS, Windows, Linux ya da FreeBSD. v0.20.0 sayfasında `.dmg`, `.msi`, taşınabilir `.zip`, `.deb`, `.rpm`, `.AppImage` ve `.flatpak` dosyaları var.
- Kaynaktan derlemek için: Rust (`cargo`).
- Web sürümünü derlemek için ayrıca trunk ve `wasm32-unknown-unknown` hedefi.

## Kurulum

README'nin "Quick start" bölümü kaynaktan çalıştırmayı anlatıyor; komutlar repo klasöründe çalıştırılır:

```sh
cargo run --release -p gridcraft                              # desktop app
```

Derlemek istemiyorsan Releases sayfasından sistemine uygun dosyayı indir.

Web sürümü:

```sh
cd apps/gridcraft-web && trunk build --release     # → dist/web (serve it with any static server)
cd apps/gridcraft-web && trunk serve --release     # http://127.0.0.1:8771  (?sample=sales opens a sample)
```

## İlk çalıştırma

Hazır bir örnekle açmak (`sales`, `budget` ya da `grades`):

```sh
cargo run --release -p gridcraft -- --sample sales            # open a sample (sales, budget, grades)
```

Kendi dosyanı açmak:

```sh
cargo run --release -p gridcraft -- book.xlsx                 # open a workbook
```

Uygulamanın içinde örnekler File → New → Sample altında.

## Sık takılınan yerler

- Eski `.xls` dosyaları değerleri, formülleri ve sayı biçimleriyle açılır; öbür biçimlendirme ve nesneler henüz gelmez.
- XLSB ve ODS dosyalarında formüller yerine kayıtlı değerler alınır.
- Klavyeyle şerit gezintisi (Alt ya da F10) şimdilik yalnız bazı Home komutlarında var.
- Hata bildirirken günlük dosyasını ekle: macOS'ta `~/Library/Application Support/GridCraft/logs`, Windows'ta `%APPDATA%\GridCraft\logs`, Linux'ta `~/.config/gridcraft/logs`.

## Bağlantılar

- Repo: https://github.com/storytold/gridcraft
- Sürümler: https://github.com/storytold/gridcraft/releases
- Issues: https://github.com/storytold/gridcraft/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-01-2 videosu için hazırlandı: https://www.youtube.com/shorts/6Xq5pyuaqH0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
