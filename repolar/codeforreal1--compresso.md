---
repo: codeforreal1/compressO
url: https://github.com/codeforreal1/compressO
lisans: AGPL-3.0
surum: 4.3.0 (2026-11-26)
readme_tarihi: 2026-11-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-30-3
ozet: Video, resim ve ses dosyalarını kendi bilgisayarında küçülten açık kaynak masaüstü uygulaması.
---

# CompressO — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

CompressO, video, resim ve ses dosyalarını küçültür. Sıkıştırmayı FFmpeg, pngquant, jpegoptim ve gifski gibi araçlarla bilgisayarında yapar; README'ye göre uygulama güncellemeleri dışında ağa bağlanmaz. Videoyu kesebilir, çözünürlüğünü ve kare hızını değiştirebilir, birçok dosyayı birden işleyebilirsin. Terminalden `compresso` komutuyla ve MCP sunucusuyla da kullanılır. Lisansı AGPL-3.0.

## Gereksinimler

- macOS (Apple Silicon ya da Intel), 64 bit Windows ya da Linux.
- Kaynaktan derlemek için Rust ve Node.js.

## Kurulum

Releases sayfasından sistemine uygun dosyayı indir:

- `CompressO_amd64.deb`: Ubuntu gibi Debian tabanlı Linux
- `CompressO_amd64.AppImage`: bütün Linux dağıtımları
- `CompressO_aarch64.dmg`: Apple Silicon Mac
- `CompressO_x64.dmg`: Intel Mac
- `CompressO_x64.msi`: 64 bit Windows

macOS'ta Homebrew ile:

```
brew install --cask codeforreal1/tap/compresso
```

## İlk çalıştırma

README arayüz için adım adım bir örnek vermiyor. Uygulamayı aç, dosyanı ekle, ayarları seç ve işlemi başlat; sonuçta eski ve yeni boyut yan yana görünür.

Terminalden (önce README'nin "CLI & AI agents" bölümündeki gibi komutu etkinleştir; macOS'ta Settings > CLI & AI Agents > Install):

```bash
compresso inspect clip.mov
compresso capabilities
compresso history --limit=10
```

AI agent'lar için MCP ayarı:

```json
{ "mcpServers": { "compresso": { "command": "compresso", "args": ["mcp"] } } }
```

## Sık takılınan yerler

- macOS "CompressO is damaged and can't be opened" diyebilir: uygulama Apple'ın notarization denetiminden geçirilmemiş. Homebrew kurulumunda bu uyarı çıkmaz. README'nin `.dmg` için verdiği komut aşağıda; bu komut macOS'un indirilen uygulamaya koyduğu karantina işaretini kaldırır, yalnız dosyayı reponun kendi releases sayfasından indirdiysen kullan:

```
xattr -cr /Applications/CompressO.app
```

- Windows'ta SmartScreen tanınmayan uygulama uyarısı verebilir; README "More Info", sonra "Run Anyway" adımını anlatıyor.
- Linux'ta AppImage açılmıyor ya da beyaz ekran veriyorsa README şu ortam değişkenlerini öneriyor: `WEBKIT_DISABLE_DMABUF_RENDERER=1` ya da `WEBKIT_DISABLE_COMPOSITING_MODE=1`.

## Bağlantılar

- Repo: https://github.com/codeforreal1/compressO
- Sürümler: https://github.com/codeforreal1/compressO/releases
- Issues: https://github.com/codeforreal1/compressO/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-30-3 videosu için hazırlandı: https://www.youtube.com/shorts/fcjpWRjz4F0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
