---
repo: yorukot/superfile
url: https://github.com/yorukot/superfile
lisans: MIT
surum: v1.6.1 (2026-11-20)
readme_tarihi: 2026-10-21
dogrulama: denenmedi
bolum: trend-short/t2026-12-12-1
ozet: Klasörleri terminalde yan yana panellerde açan, işlem ilerlemesini, dosya bilgilerini ve panoyu gösteren açık kaynak dosya yöneticisi.
---

# superfile — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

superfile, terminalde çalışan bir dosya yöneticisi. README'deki ekran görüntülerinde klasörler yan yana panellerde açılıyor; solda Home, Downloads gibi kısayollar, sabitlenen klasörler ve diskler duruyor; altta kopyalama gibi işlemlerin ilerlemesi (Processes), seçili dosyanın bilgileri (Metadata) ve pano (Clipboard) görünüyor. Plugin ve tema desteği var, kısayol tuşları değiştirilebiliyor. Go ile yazılmış, lisansı MIT.

## Gereksinimler

- Linux ya da macOS. README'ye göre Windows desteği henüz tam değil ("Not fully supported yet").
- Kaynaktan derlemek istersen Go (README: "Requirements - golang").
- vim/nvim kullanıyorsan README, varsayılan kısayol ayarını vim sürümüne çevirmeni öneriyor (hotkey belgesi).

## Kurulum

macOS ve Linux (README'nin komutu; betiği önce incelemek istersen depodaki `website/public/install.sh` dosyasına bak):

```bash
bash -c "$(curl -sLo- https://superfile.dev/install.sh)"
```

Windows, PowerShell (betik: `website/public/install.ps1`):

```powershell
powershell -ExecutionPolicy Bypass -Command "Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://superfile.dev/install.ps1'))"
```

Windows, Winget:

```powershell
winget install --id yorukot.superfile
```

Windows, Scoop:

```
scoop install superfile
```

Öbür kurulum yolları (paket yöneticileri) için: https://superfile.dev/getting-started/installation/

Kaynaktan derleme (README'deki adımlar):

```
git clone https://github.com/yorukot/superfile.git --depth=1
```

```bash
cd superfile
```

macOS/Linux'ta derle ve `PATH`'e taşı:

```bash
./build.sh
```

```bash
sudo mv ./bin/spf /usr/local/bin
```

Windows'ta derle, sonra reponun `bin` klasörünü sistem ortam değişkenlerinden `PATH`'e ekle:

```bash
go build -o bin/spf.exe
```

## İlk çalıştırma

Terminalde başlat:

```bash
spf
```

Nasıl kullanıldığını kısaca görmek için README resmî öğreticiyi gösteriyor: https://superfile.dev/getting-started/tutorial/ . Kısayol tuşlarının listesi ve değiştirilmesi: https://superfile.dev/configure/custom-hotkeys/

## Sık takılınan yerler

- superfile son 24 saatte bakmadıysa GitHub'dan yeni sürüm olup olmadığını denetler ve varsa haber verir. Kapatmak için superfile ayarlarında `auto_check_update` değerini `false` yap (config belgesi: https://superfile.dev/configure/superfile-config/).
- Kaldırma betiği (macOS/Linux) yalnız `spf` dosyasını değil, ayar ve veri klasörlerini de siler: `~/.config/superfile`, `~/.local/share/superfile`, `~/.local/state/superfile` ve macOS'ta `~/Library/Application Support/superfile`.

```bash
bash -c "$(curl -sLo- https://superfile.dev/uninstall.sh)"
```

- Windows'taki kaldırma betiği ayar klasörünü silmez; istersen `%LOCALAPPDATA%\superfile` klasörünü elle sil. Paket yöneticisiyle kurduysan kaldırmadan önce `spf pl` ile ayar ve veri klasörlerinin yerini gör.
- Sık görülen sorunlar ve çözümleri: https://superfile.dev/troubleshooting/

## Bağlantılar

- Repo: https://github.com/yorukot/superfile
- Site ve belgeler: https://superfile.dev
- Plugin listesi: https://superfile.dev/list/plugin-list/ · Temalar: https://superfile.dev/configure/custom-theme/
- Sürümler: https://github.com/yorukot/superfile/releases (son sürüm v1.6.1, 20 Kasım 2026)
- Issues: https://github.com/yorukot/superfile/issues · Discord: https://discord.gg/YYtJ23Du7B
- Video: Haftanın Popüler Repoları, 12 Aralık 2026 tek repoluk Short

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-12-1 videosu için hazırlandı: https://www.youtube.com/shorts/oB-UZoe5h8w. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
