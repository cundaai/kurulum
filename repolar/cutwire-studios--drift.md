---
repo: CutWire-Studios/Drift
url: https://github.com/CutWire-Studios/Drift
lisans: GPL-3.0
surum: v0.9.4 (2026-11-24)
readme_tarihi: 2026-11-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-21-1
ozet: Linux, Windows, macOS ve Android için abonelik, filigran ve hesap istemeyen, yeni başlayanlara yönelik açık kaynak video editörü.
---

# Drift — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Drift, CutWire Studios'un Qt 6 ve FFmpeg ile yazdığı masaüstü video editörü. Klipleri bırakırsın; efekt, altyazı, çıkartma ve müzik ekleyip videoyu dışa aktarırsın. README'ye göre abonelik, filigran ve hesap yok. Reels ve Shorts, oyun klipleri, okul projeleri, eğitim videoları ve ürün tanıtımları gibi günlük kurgular için yapılmış; önizlemede gördüğün, dışa aktarılan videonun aynısı. Lisansı GPL-3.0.

## Gereksinimler

- Linux, Windows, macOS ya da Android.
- Linux için Flatpak (Flathub) ya da Nix; macOS için Homebrew (isteğe bağlı, `.dmg` de var).
- README ayrıca bir donanım ya da sürüm gereksinimi yazmıyor.

## Kurulum

README'de "Kurulum" başlığı yok; indirme yolları "Download" kısmında. Komutlar README'den olduğu gibi:

**Linux (Flathub):**

```bash
flatpak install flathub org.cutwire.Drift
flatpak run org.cutwire.Drift
```

**NixOS (flake'ten çalıştırma):**

```bash
nix run github:CutWire-Studios/Drift
```

Ya da flake'i yapılandırmana ekle:

```nix
inputs.drift.url = "github:CutWire-Studios/Drift";
# optional: reuse the system nixpkgs instead of a second copy
inputs.drift.inputs.nixpkgs.follows = "nixpkgs";

environment.systemPackages = [
  inputs.drift.packages.${pkgs.stdenv.hostPlatform.system}.default
];
```

**macOS (Homebrew):**

```bash
brew install --cask cutwire-studios/tap/drift
```

**Windows ve öbürleri:** son sürümün (Releases) sayfasından kendi platformunun dosyasını indir.

**Android:** Google Play'den kur ya da son sürümden `Drift--arm64-v8a.apk` dosyasını indirip kur (`adb install Drift--arm64-v8a.apk`). Emülatör için x86_64 dosyasını kullan.

## İlk çalıştırma

1. Drift'i aç (Linux'ta `flatpak run org.cutwire.Drift`).
2. Kliplerini pencereye sürükle.
3. Efekt, altyazı, çıkartma ve müzik ekle; önizlemeye bak.
4. Videoyu dışa aktar. README'ye göre önizlemedeki görünüm, dışa aktarılan görüntünün aynısı.

## Sık takılınan yerler

- macOS: Drift Apple tarafından onaylanmış (notarized) değil, ad-hoc imzalı. Homebrew ile kurarsan karantina işareti kendiliğinden kalkar. `.dmg` ile elle kurduysan ve Gatekeeper açılışı engelliyorsa README'deki "First launch on macOS" bölümündeki komutu çalıştır.

## Bağlantılar

- Repo: https://github.com/CutWire-Studios/Drift
- Site: https://cutwire.org/drift
- Sürümler: https://github.com/CutWire-Studios/Drift/releases (son sürüm v0.9.4, 24 Kasım 2026)
- Issues: https://github.com/CutWire-Studios/Drift/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-21-1 videosu için hazırlandı: https://www.youtube.com/shorts/uN5vJ2-2lIc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
