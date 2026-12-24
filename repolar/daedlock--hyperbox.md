---
repo: daedlock/hyperbox
url: https://github.com/daedlock/hyperbox
lisans: GPL-3.0
surum: v0.1.76 (2026-12-22)
readme_tarihi: 2026-12-23
dogrulama: denenmedi
bolum: trend-short/t2026-12-23-1
ozet: Bütün e-posta hesaplarını takvimle birlikte tek pencerede toplayan, postaları bilgisayarında tutan Rust ile yazılmış masaüstü e-posta uygulaması.
---

# Hyperbox — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Hyperbox, Rust ile yazılmış bir masaüstü e-posta uygulaması. README'ye göre bütün hesapları tek, sakin bir pencerede toplar; postanın yanında takvim ve randevu (booking) bağlantıları durur. Postalar senin bilgisayarında kalır (local-first); içinde tarayıcı yoktur, HTML postalar GPU ile çizilir; trende bile internetsiz okuyup yazıp arayabilirsin. README, bir tıktan postanın açılmasına 17 ms diyor. Linux, macOS ve Windows'ta çalışır, uygulama kendini günceller. Lisansı GPL-3.0.

## Gereksinimler

- Linux x86_64 ya da aarch64 (aarch64 beta), Apple silicon ya da Intel Mac, Windows 10 (1903) ve üstü x64 ya da Windows 11 ARM64 (beta).
- Linux AppImage çalışmazsa `fuse3`; tiling window manager kullanıyorsan önce bir keyring.
- Kaynaktan derlemek için: Rust 1.89 ve üstü, Qt 6 (Quick, Multimedia), clang ve sccache.
- Bir IMAP e-posta hesabı (konular: imap, email-client).

## Kurulum

Linux ve macOS için README'nin tek komutu (`sh -s -- --uninstall` ile kaldırılır):

```sh
curl -fsSL https://hyperbox.email/install.sh | sh
```

Arch Linux:

```sh
yay -S hyperbox-bin
```

Nix:

```sh
nix profile install github:daedlock/hyperbox
```

AppImage (Ubuntu, Debian, Fedora ve öbürleri): Releases sayfasından AppImage dosyasını indir, sonra çalıştırılabilir yapıp bir kez başlat:

```sh
mkdir -p ~/Applications && mv ~/Downloads/Hyperbox-*-linux-x86_64.AppImage ~/Applications/Hyperbox.AppImage
chmod +x ~/Applications/Hyperbox.AppImage && ~/Applications/Hyperbox.AppImage
```

macOS, Homebrew ile:

```sh
brew install --cask daedlock/tap/hyperbox
```

Ya da Releases sayfasından Mac'ine uyan DMG'yi (Apple silicon için `macos-arm64`, Intel için `macos-x86_64`) indirip Hyperbox'ı Applications'a sürükle.

Windows, PowerShell'de (kurulum dosyasını `SHA256SUMS` ile denetleyip yalnız senin kullanıcın için kurar):

```powershell
irm https://hyperbox.email/install.ps1 | iex
```

Scoop ile:

```powershell
scoop bucket add hyperbox https://github.com/daedlock/scoop-bucket
scoop install hyperbox/hyperbox
```

Kurulumsuz kullanım için Releases sayfasındaki `Hyperbox-<version>-windows-x86_64-Portable.zip` dosyasını açıp `Hyperbox.exe`'yi başlat.

## İlk çalıştırma

1. Hyperbox'ı uygulama menüsünden (Linux), Applications'tan (macOS) ya da Başlat menüsünden (Windows) aç.
2. macOS ilk açılışta uygulamayı doğrulayamadığını söyler (imzalı ama notarize değil): Done'a tıkla, sonra System Settings › Privacy & Security › Open Anyway. Bu bir kez olur.
3. Windows "Windows protected your PC" derse More info, sonra Run anyway. Bu da bir kez olur.
4. Hesabını eklemeden denemek istersen kaynaktan derleyip demo hesaplarıyla aç (README, Arch Linux örneği):

```sh
sudo pacman -S --needed base-devel git clang rustup sqlite \
    qt6-base qt6-declarative qt6-shadertools qt6-svg qt6-multimedia
rustup default stable && cargo install sccache --locked
git clone https://github.com/daedlock/hyperbox.git && cd hyperbox
cargo run --release -- --demo     # demo accounts first
```

README hesap ekleme adımlarını ayrıca anlatmıyor; her sistemin ayrıntısı docs/install.md içinde.

## Sık takılınan yerler

- AppImage açılmıyorsa `fuse3` kur; tiling window manager'da önce keyring başlat (README, docs/install.md#keyring-linux).
- Windows ARM64 ve Linux aarch64 sürümleri beta; Windows ARM64 README'ye göre henüz bir ARM cihazda denenmemiş.

## Bağlantılar

- Repo: https://github.com/daedlock/hyperbox
- Site: https://hyperbox.email
- Kurulum rehberi: https://github.com/daedlock/hyperbox/blob/main/docs/install.md
- Sürümler: https://github.com/daedlock/hyperbox/releases (son sürüm v0.1.76, 22 Aralık 2026)
- Issues: https://github.com/daedlock/hyperbox/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-23-1 videosu için hazırlandı: https://www.youtube.com/shorts/diZWPC6rX60. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
