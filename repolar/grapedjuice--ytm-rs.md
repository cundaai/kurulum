---
repo: grapedjuice/ytm-rs
url: https://github.com/grapedjuice/ytm-rs
lisans: GPL-3.0
surum: v0.4.1 (2026-12-02)
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: 2026-W49
ozet: YouTube Music'i tarayıcı ya da Electron olmadan çalıştıran, Rust ile yazılmış hafif bir masaüstü uygulaması (Windows, macOS, Linux).
---

# ytm-rs — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

ytm-rs, YouTube Music için yerel bir masaüstü uygulaması. Çoğu YouTube Music uygulaması siteyi gizli bir tarayıcıda çalıştırır; ytm-rs ise arayüzü kendisi çizer (Rust, egui ve rodio). README'ye göre hızlı açılır ve çalarken 130 MB civarı bellek kullanır. Akış ve karışımlar, keşfet ve arama, kütüphane (beğenilenler, albümler, çalma listeleri, geçmiş, yüklenen şarkılar), senkron şarkı sözleri, temalar, ekolayzer, arkadaşlarla birlikte dinleme (jam), Spotify'dan çalma listesi aktarma, Last.fm ve ListenBrainz'e dinleme gönderme gibi özellikleri var. Lisansı GPL-3.0.

## Gereksinimler

- Windows, macOS 11 ya da üstü (Apple silicon ya da Intel) veya Linux (x86-64).
- Akış, kütüphane, beğeniler ve geçmiş için Google hesabıyla oturum açılır; README'ye göre göz atma ve arama oturumsuz da çalışır. Uygulama YouTube Music hizmetini kullanır; hesabın ve hizmetin koşulları sana aittir.
- AppImage ve taşınabilir Linux sürümü için sistemde GTK 3, WebKitGTK 4.1 ve GStreamer good plugins (AppImage için ayrıca FUSE ve glibc 2.35 ya da üstü).
- Kaynaktan derlemek için Rust toolchain; Windows'ta MSVC C++ build tools, macOS'ta Xcode command line tools.

## Kurulum

Bütün indirmeler son sürüm sayfasında: https://github.com/grapedjuice/ytm-rs/releases/latest. Kurulan uygulama kendini günceller; Settings › About › Updates altında kapatılabilir ya da nightly sürüme geçilebilir.

Windows: `ytm-rs-setup-<version>.exe` dosyasını indirip çalıştır (çoğu Intel/AMD bilgisayar bunu ister; `-arm64` dosyaları yalnız Windows on ARM içindir). Yönetici yetkisi istemeden yalnız o kullanıcıya kurar.

macOS: `ytm-rs-setup-<version>-macos-aarch64.dmg` (Apple silicon) ya da `-macos-x86_64.dmg` (Intel) dosyasını aç, **ytm-rs**'i Applications'a sürükle. Uygulama notarize edilmediği için ilk açılışta sağ tıklayıp **Open** seç ya da şunu çalıştır:

```sh
xattr -dr com.apple.quarantine /Applications/ytm-rs.app
```

Linux (root olmadan kullanıcıya kurar, eksik kütüphaneleri kurarken parola sorar):

```sh
curl -fsSL https://raw.githubusercontent.com/grapedjuice/ytm-rs/main/linux/install.sh | sh
```

Dağıtıma göre paketler (README): Debian/Ubuntu için `sudo apt install ./ytm-rs_<version>_amd64.deb`, Arch için `sudo pacman -U ./ytm-rs-<version>-1-x86_64.pkg.tar.zst`, Fedora için `sudo dnf install ./ytm-rs-<version>-1.x86_64.rpm`, openSUSE için `sudo zypper install --allow-unsigned-rpm ./ytm-rs-<version>-1.x86_64.rpm`. Bu paketler kendini güncellemez; yeni sürüm çıkınca uygulama bağlantısını gösterir. Diğer x86-64 dağıtımlarda AppImage dosyası da var (`chmod +x` ile çalıştırılabilir yapılır).

Taşınabilir sürüm: her platform için ayarlarını yanındaki `data` klasöründe tutan zip/tar.gz dosyaları var (Windows `ytm-rs-portable-<version>.zip`, macOS `ytm-rs-portable-<version>-macos-aarch64.zip` ya da `-macos-x86_64.zip`, Linux `ytm-rs-portable-<version>-linux-x86_64.tar.gz`).

Kaynaktan derleme (README "Building from source"):

```sh
git clone https://github.com/grapedjuice/ytm-rs.git
cd ytm-rs
```

Windows (MSVC C++ build tools kurulu olmalı; uygulama `target\release\ytm-rs.exe`):

```powershell
cargo build --release
```

Linux (Debian/Ubuntu paket adları; uygulama `target/release/ytm-rs`):

```sh
sudo apt install build-essential pkg-config perl libasound2-dev libgtk-3-dev \
  libwebkit2gtk-4.1-dev libxdo-dev libayatana-appindicator3-dev libdbus-1-dev
cargo build --release
```

macOS (`xcode-select --install` ile Xcode command line tools; uygulama `target/release/ytm-rs.app`):

```sh
cargo build --release
sh macos/bundle.sh target/release/ytm-rs "$(grep -m1 '^version' Cargo.toml | cut -d'"' -f2)" target/release
```

Kaynaktan derlemede Last.fm için derleme anında `YTM_LASTFM_API_KEY` ve `YTM_LASTFM_API_SECRET` ortam değişkenleri gerekir; yoksa Last.fm kapalı olur.

## İlk çalıştırma

1. Uygulamayı aç; oturum açmadan da göz atıp arama yapabilirsin.
2. Kendi akışın ve kütüphanen için **Settings › Account › Sign in with Google** ile oturum aç. Hesabında birden fazla YouTube kanalı varsa orada birini seç.
3. Bir şarkı aç; şarkı sözleri, kuyruk ve çalma listeleri buradan yönetilir. Şarkının menüsündeki **Download** ile indirilen dosyalar `Music\ytm-rs` klasörüne gider (Settings › Downloads'tan değişir).
4. Arkadaşlarla dinlemek için kenar çubuğunda **Listen together**'a tıkla, bir jam başlat ve kodu ya da bağlantıyı paylaş.
5. Spotify'dan aktarmak için **Settings › Connections › Transfer from Spotify**; tema için **Settings › Themes**, ekolayzer için **Settings › Equalizer**.

README'nin "Usage" tablosundaki adımlar bunlar; README ayrıca adım adım bir örnek vermiyor.

## Sık takılınan yerler

- Güncelleme denetimleri GitHub API'sini kullanır; aynı IP'yi paylaşan yoğun VPN, proxy ya da ortak ağda saatlik sınır dolabilir. Settings GitHub'ın sınırladığını söylerse izin gerektirmeyen bir personal access token oluşturup `YTM_GITHUB_TOKEN` ortam değişkenine `<GITHUB_TOKEN>` olarak yaz; README'ye göre token yalnız `api.github.com`'a gönderilir.
- macOS'ta jam bağlantıları uygulamayı henüz açmıyor; kodu **Listen together** sayfasına elle yaz (README).
- Linux'ta GStreamer good plugins eksikse (Arch'ta `gst-plugins-good`) oturum açma Google'ın captcha ekranında donar (README).
- Fedora Atomic (Silverblue, Kinoite, Bazzite...) için .rpm yerine kurulum betiğini kullan (README).
- Oturum bilgileri sistemin anahtar deposunda tutulur (Windows Credential Manager, macOS Keychain, Linux GNOME Keyring ya da KWallet); taşınabilir sürümü başka bilgisayara götürünce yeniden oturum açarsın.
- Linux kaldırma: `~/.local/lib/ytm-rs/install.sh --uninstall` (betikle kurulduysa), `sudo apt remove ytm-rs`, `sudo pacman -R ytm-rs` ya da `sudo rpm -e ytm-rs`.

## Bağlantılar

- Repo: https://github.com/grapedjuice/ytm-rs
- Site: https://grapedjuice.github.io/ytm-rs/
- Sürümler: https://github.com/grapedjuice/ytm-rs/releases (son sürüm v0.4.1, 2 Aralık 2026)
- Gizlilik: https://github.com/grapedjuice/ytm-rs/blob/main/PRIVACY.md
- Issues: https://github.com/grapedjuice/ytm-rs/issues · Discussions: https://github.com/grapedjuice/ytm-rs/discussions
- Video: Haftanın Popüler Repoları, 30 Kasım – 6 Aralık 2026 bölümü (listenin 8. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49 bölümü](../bolumler/2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Y82whhqAo7k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
