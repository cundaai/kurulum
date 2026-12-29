---
repo: storytold/lightcraft
url: https://github.com/storytold/lightcraft
lisans: Apache-2.0
surum: v0.24.0 (2026-12-25)
readme_tarihi: 2026-12-24
dogrulama: denenmedi
bolum: trend-short/t2026-12-28-1
ozet: RAW ve JPEG fotoğrafları orijinal dosyaya dokunmadan düzenleyen, Rust ile yazılmış açık kaynak masaüstü uygulaması.
---

# LightCraft — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

LightCraft, fotoğraf arşivini tutan ve RAW dosyaları işleyen bir masaüstü uygulamasıdır. Yaptığın ayarlar orijinal dosyaya yazılmaz. Işık, renk, ton eğrisi, renk çarkları, maskeleme, hazır ayarlar ve öncesi / sonrası karşılaştırması var. macOS, Windows ve Linux'ta çalışır; WebAssembly ile tarayıcıda da açılır ve MCP üzerinden AI agent'larla kullanılabilir. Lisansı Apache-2.0.

## Gereksinimler

- Hazır paketler için macOS, Windows ya da Linux (FreeBSD paketleri 15.1 ve üstünü ister).
- Kaynaktan derlemek için Rust 1.95 ya da üstü.

## Kurulum

README yeni başlayanlara indirme sayfasını öneriyor: https://getartcraft.com/apps/lightcraft

Homebrew ile (macOS ya da Linux):

```sh
brew install --cask lightcraft    # the app
brew install lightcraft-cli       # the command-line tool
```

Releases sayfasındaki dosyalar:

- Windows: `lightcraft-<ver>-windows-x64.msi` ya da kurulumsuz `lightcraft-<ver>-windows-x64-portable.zip`
- macOS: `lightcraft-<ver>-macos-universal.dmg` (Apple silicon ve Intel)
- Linux: AppImage, Flatpak, `.deb`, `.rpm` ve `.tar.gz`

Kaynaktan:

```sh
git clone https://github.com/storytold/lightcraft && cd lightcraft
cargo run --release -p lightcraft                       # opens your library (LightCraft Library in your Pictures folder; a new one starts with demo photos)
```

## İlk çalıştırma

1. Uygulamayı aç. Yeni arşiv, Resimler klasöründeki "LightCraft Library" içinde demo fotoğraflarla başlar.
2. Kaynaktan çalıştırıyorsan kendi klasörünü içeri al (klasörler taranır, aynı dosyalar atlanır):

```sh
cargo run --release -p lightcraft -- ~/Pictures/trip    # import your photos (folders are scanned, duplicates skipped)
```

3. Klavye kısayolları: `E` düzenleme, `C` kırpma, `M` maskeleme, `Y` öncesi / sonrası, `\` orijinal.
4. Komut satırından tek fotoğraf işlemek için README örneği:

```sh
cargo run --release -p lightcraft-cli -- render photo.jpg -o out.jpg --set light.exposure=0.5
```

Arayüz dili Settings → General → Language altında. README'nin saydığı diller arasında Türkçe yok.

## Sık takılınan yerler

- Proje alpha aşamasında. RAW desteği kameraya göre değişir; kendi modelin için docs/raw-parity.md dosyasına bak. Bazı CR3 türleri ve Nikon High Efficiency NEF dosyaları yalnız içlerindeki JPEG önizlemeyle açılır.
- 16 GB bellekli makinelerde sürüm derlemesinin bellek yetmediği için durduğu bildirildi. README tek işle başlamayı öneriyor:

```sh
CARGO_BUILD_JOBS=1 cargo build --release -p lightcraft -p lightcraft-cli
```

- NixOS'ta `cargo` derlemesini `nix develop` içinden çalıştır; dışında ekran kartı bulunamaz ve işlem yavaşlar.
- Hata bildirirken log dosyasını ekle: Help ▸ Open Log Folder.

## Bağlantılar

- Repo: https://github.com/storytold/lightcraft
- İndirme sayfası: https://getartcraft.com/apps/lightcraft
- Sürümler: https://github.com/storytold/lightcraft/releases
- Kamera desteği: https://github.com/storytold/lightcraft/blob/main/docs/raw-parity.md
- Issues: https://github.com/storytold/lightcraft/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-28-1 videosu için hazırlandı: https://www.youtube.com/shorts/dUmRDPxf_ao. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
