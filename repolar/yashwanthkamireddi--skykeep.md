---
repo: YashwanthKamireddi/Skykeep
url: https://github.com/YashwanthKamireddi/Skykeep
lisans: GPL-3.0
surum: v0.1.60 (2026-12-05)
readme_tarihi: 2026-12-04
dogrulama: denenmedi
bolum: trend-short/t2026-12-08-2
ozet: iCloud'daki notları, hatırlatıcıları, takvimi, kişileri, Drive'ı ve fotoğrafları Windows, Linux ve Android'de ayrı uygulamalar olarak açıp iPhone'la iki yönlü eşitleyen açık kaynak uygulama.
---

# Skykeep — kurulum ve ilk örnek

> **Bu belge, README'nin 4 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Skykeep, iPhone'daki Notes, Reminders, Calendar, Contacts, Drive ve Photos içeriğini Windows, Linux ve Android'e getirir ve iPhone, iPad ve Mac'le iki yönlü eşitler. README'ye göre tarayıcı penceresindeki icloud.com değil, Rust motorlu yerel bir uygulamadır; iCloud Drive ve Photos dosya yöneticisinde gerçek klasör olarak da görünür. Skykeep'in kendi sunucusu, hesabı ya da analitiği yoktur: uygulama yalnız Apple'la (eklediğin takvim sunucularıyla ve güncelleme için GitHub'la) konuşur. Giriş Apple'ın SRP yöntemiyle yapılır, şifre ağdan gönderilmez. Apple'ın yaptığı ya da onayladığı bir uygulama değildir. Lisansı GPL-3.0.

## Gereksinimler

- Windows, Linux ya da Android cihaz.
- Bir Apple Hesabı ve girişi onaylayacağın bir iPhone, iPad ya da Mac.
- Advanced Data Protection açıksa önce **Access iCloud Data on the Web** ayarını aç (iPhone: Ayarlar, adın, iCloud).
- Ubuntu'da AppImage için bir kerelik `libfuse2t64` (22.04'te `libfuse2`); Arch'ta Drive ve Photos'u klasör olarak görmek için `fuse3` (README).

## Kurulum

README'deki tablo:

- **Windows:** Microsoft Store (https://apps.microsoft.com/detail/9P6B042JNK54) ya da Releases sayfasındaki `Skykeep-windows-x64-setup.exe` kurulum dosyası.
- **Linux mağazaları:** Snap Store (https://snapcraft.io/skykeep). Fedora ve Fedora Asahi: `sudo dnf copr enable yashonfed/skykeep && sudo dnf install skykeep`. Arch: `yay -S skykeep`.
- **Linux dosyaları:** Releases sayfasındaki `.deb`, `.rpm` (her ikisinin ARM sürümü de var) ya da öbür dağıtımlar için AppImage.
- **Android:** Releases sayfasındaki `Skykeep-android.apk`.

İndirilen Linux dosyaları için README'nin komutları:

```sh
sudo apt install ./Skykeep-linux-amd64.deb                          # Ubuntu, Debian, Mint
sudo dnf install ./Skykeep-linux-x86_64.rpm                         # Fedora
sudo zypper install --allow-unsigned-rpm ./Skykeep-linux-x86_64.rpm # openSUSE Tumbleweed
chmod +x Skykeep-linux-x86_64.AppImage && ./Skykeep-linux-x86_64.AppImage
sudo snap install skykeep && sudo snap connect skykeep:password-manager-service
```

Snap'teki ikinci komut, uygulamanın keyring üzerinden oturumu açık tutmasını sağlar. Mağazalar, Windows kurulum dosyası ve AppImage kendini günceller; `.deb` ya da `.rpm` için yenisini eskisinin üstüne kur. Her dosyanın checksum'ı son sürüm sayfasında.

## İlk çalıştırma

1. Skykeep'i aç ve Apple Hesabınla giriş yap.
2. Girişi iPhone, iPad ya da Mac'inde onayla (icloud.com'daki gibi).
3. Kitaplığın geldikçe her uygulama dolar. Ana ekranda altı uygulama kart olarak görünür.
4. İstersen **Back up iCloud** ayarını açıp bir klasör ya da sürücü seç: bütün özgün fotoğraf ve videolar, istersen iCloud Drive da oraya kopyalanır ve güncel tutulur; yedek hiçbir şeyi silmez (README).

Android'de Notes, Reminders, Photos ve iCloud Drive ayrı uygulama olarak açılır; kişiler ve takvimler Android'in kendi Kişiler ve Takvim uygulamalarında görünür.

## Sık takılınan yerler

- Fedora ve openSUSE, iPhone fotoğraflarının HEIC çözücüsünü patent nedeniyle içermez: Fedora'da RPM Fusion'ı açıp `sudo dnf install libheif-freeworld`, openSUSE'de Packman'i ekleyip `libheif1` (README).
- Şifre yalnız sistem keyring'inde saklanır (Windows Credential Manager, GNOME Keyring ya da KWallet, Android Keystore); Apple web oturumlarını birkaç günde bir kapattığı için Skykeep yeniden girişte bunu kullanır. Oturumu kapatınca silinir (README).
- Resmî indirmeler yalnız README'nin "Official downloads" bölümünde sayılan yerlerdir; başka sitelerden indirme.

## Bağlantılar

- Repo: https://github.com/YashwanthKamireddi/Skykeep
- Son sürüm ve dosyalar: https://github.com/YashwanthKamireddi/Skykeep/releases/latest (v0.1.60, 5 Aralık 2026)
- Microsoft Store: https://apps.microsoft.com/detail/9P6B042JNK54 · Snap Store: https://snapcraft.io/skykeep
- Issues: https://github.com/YashwanthKamireddi/Skykeep/issues
- Video: Haftanın Popüler Repoları, Skykeep Short'u (8 Aralık 2026)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-08-2 videosu için hazırlandı: https://www.youtube.com/shorts/q0szlnP1XqQ. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
