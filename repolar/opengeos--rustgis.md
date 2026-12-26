---
repo: opengeos/RustGIS
url: https://github.com/opengeos/RustGIS
lisans: Apache-2.0
surum: v0.12.0 (2026-12-21)
readme_tarihi: 2026-12-21
dogrulama: denenmedi
bolum: trend-short/t2026-12-25-9
ozet: Harita verisini masaüstünde, tarayıcıda ve telefonda açıp analiz eden, Rust ile yazılmış ücretsiz GIS programı.
---

# RustGIS — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

RustGIS, coğrafi veriyi haritalamak, analiz etmek ve paylaşmak için bir GIS programı. Windows, macOS ve Linux'ta native çalışır, kurulum istemeden tarayıcıda da açılır; saha işi için Android ve iOS uygulaması var. GeoJSON, Shapefile, GeoPackage, GeoTIFF ve LiDAR dahil birçok biçimi okur. Arazi, hidroloji, LiDAR ve uzaktan algılama için 1.000'den fazla GeoLibre ve Whitebox aracı sunar. README'ye göre dosyalar kendi makinende okunup yazılır, kendiliğinden hiçbir şey yüklenmez; seçtiğin yapay zekâ modeline sorduğunda soruların ve okuduğu veri o modele gider. Lisansı Apache-2.0.

## Gereksinimler

- Tarayıcı sürümü için: yalnız bir tarayıcı
- Masaüstü için: Windows, macOS ya da Linux
- Kaynaktan derlemek için: Rust 1.95 ve üstü

## Kurulum

Kurmadan denemek için https://web.rustgis.app adresini aç.

Windows:

```sh
winget install OpenGeos.RustGIS
```

macOS ve Linux (Homebrew):

```sh
brew install --cask rustgis
```

Arch Linux (AUR):

```sh
yay -S rustgis-bin
```

Fedora:

```sh
sudo dnf copr enable giswqs/rustgis && sudo dnf install rustgis
```

Masaüstü dosyaları https://downloads.rustgis.app adresinde ve Releases sayfasında; Windows için Microsoft Store, telefonlar için Google Play ve App Store da var.

Python paketi: `pip install rustgis`

## İlk çalıştırma

Kaynak koddan, örnek dünya atlasıyla ya da kendi verinle açmak için (repo klasöründe):

```sh
cargo run --release -p rustgis                       # the desktop app with the World Atlas sample
cargo run --release -p rustgis -- data.geojson       # open data (or a .rgis project)
```

Komut satırından harita görseli üretmek için:

```sh
rustgis-cli commands                                 # all command ids and parameters
rustgis-cli render countries.geojson map.png --basemap ocean
```

Python ile örnek veride tampon bölge oluşturmak için:

```python
import rustgis
s = rustgis.Session(sample=True)
s.run("gp.run", tool="buffer", params={"input": "Cities", "distance": 100})
s.to_png("map.png")
gdf = s.layer("Cities_Buffer").to_geopandas()
```

## Sık takılınan yerler

- README'de "(desktop)" ile işaretli özellikler web uygulamasında yok; çoğu komut satırından ve Python'dan çalışır.
- Uygulamada komut aramak için Ctrl+K kullanılır.

## Bağlantılar

- Repo: https://github.com/opengeos/RustGIS
- Site: https://rustgis.app
- Kurulum belgesi: https://github.com/opengeos/RustGIS/blob/main/docs/installation.md
- Komut satırı: https://github.com/opengeos/RustGIS/blob/main/docs/cli.md
- Issues: https://github.com/opengeos/RustGIS/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-25-9 videosu için hazırlandı: https://www.youtube.com/shorts/-S0PDbsh9tI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
