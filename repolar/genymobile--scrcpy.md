---
repo: Genymobile/scrcpy
url: https://github.com/Genymobile/scrcpy
lisans: Apache-2.0
surum: v5.1 (2026-12-11)
readme_tarihi: 2026-12-11
dogrulama: denenmedi
bolum: 2026-W51-2
ozet: Android telefonun ekranını ve sesini USB ya da ağ üzerinden bilgisayara yansıtıp telefonu bilgisayarın klavyesi ve faresiyle kullandıran açık kaynak uygulama.
---

# scrcpy — kurulum ve ilk örnek

> **Bu belge, README'nin 11 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulum ayrıntıları reponun kendi belgelerinden: doc/macos.md, doc/windows.md ve doc/linux.md.

## Ne işe yarar

scrcpy ("screen copy" diye okunur), USB ya da TCP/IP ile bağlı Android cihazın görüntüsünü ve sesini bilgisayara yansıtır; cihazı bilgisayarın klavyesi ve faresiyle kullanırsın. Root ya da telefona kurulan bir uygulama gerekmez; Linux, Windows ve macOS'ta çalışır. README'ye göre 30–120 fps, 1920×1080 ve üstü kalite, 35–70 ms gecikme sunar; hesap, reklam ya da internet bağlantısı istemez. Ses aktarımı (Android 11+), kayıt, sanal ekran, ekran kapalıyken yansıtma, iki yönlü kopyala-yapıştır, kamera yansıtma (Android 12+), gamepad desteği ve OTG kipi var. Lisansı Apache-2.0.

README uyarıyor: tek resmî kaynak bu GitHub reposudur; adında scrcpy geçen başka sitelerden sürüm indirme.

## Gereksinimler

- En az Android 5.0 (API 21); ses aktarımı için Android 11+.
- Telefonda USB hata ayıklama açık olmalı (geliştirici seçenekleri). OTG kipinde gerekmez.
- Bilgisayarda `adb` (bazı kurulum yolları kendisi getirir).
- Bazı cihazlarda (özellikle Xiaomi) klavye ve fareyle kontrol için ayrıca `USB debugging (Security Settings)` seçeneği açılıp cihaz bir kez yeniden başlatılmalı.

## Kurulum

Her platformda en son sürümü Releases sayfasından indirip açabilirsin: https://github.com/Genymobile/scrcpy/releases/latest

macOS (doc/macos.md):

```bash
brew install scrcpy
```

`adb` yoksa:

```bash
brew install --cask android-platform-tools
```

Windows (doc/windows.md), WinGet ile (ADB ve öbür bağımlılıklar birlikte kurulur):

```bash
winget install --exact Genymobile.scrcpy
```

Chocolatey ya da Scoop ile: `choco install scrcpy` ve `choco install adb`; `scoop install scrcpy` ve `scoop install adb`.

Linux (doc/linux.md): resmî sürümdeki statik derleme önerilir. Arch Linux: `pacman -S scrcpy`, Fedora: `dnf copr enable zeno/scrcpy && dnf install scrcpy`, Gentoo: `emerge scrcpy`. Belgeye göre Debian/Ubuntu `apt` paketi ve Snap paketi eski sürümdür.

## İlk çalıştırma

1. Telefonu USB ile bağla ve hata ayıklama iznini onayla.
2. Terminalde `scrcpy` komutunu çalıştır; telefonun ekranı bir pencerede açılır.

README'deki örneklerden ikisi:

```bash
scrcpy --video-codec=h265 --max-size=1920 --max-fps=60 --no-audio --keyboard=uhid
```

Telefon kamerasını 1920x1080 olarak MP4 dosyasına kaydetmek:

```bash
scrcpy --video-source=camera --video-codec=h265 --camera-size=1920x1080 --record=file.mp4
```

Yansıtmadan, fiziksel klavye ve fare gibi kontrol etmek (USB hata ayıklama gerekmez):

```bash
scrcpy --otg
```

## Sık takılınan yerler

- Xiaomi gibi cihazlarda "Injecting input events requires the caller ... to have the INJECT_EVENTS permission" hatası: yukarıdaki ek `USB debugging (Security Settings)` seçeneğini aç ve cihazı yeniden başlat (README).
- Windows'ta nasıl çalıştırılacağı doc/windows.md'nin "Run" bölümünde.

## Bağlantılar

- Repo: https://github.com/Genymobile/scrcpy
- Kurulum belgeleri: doc/linux.md, doc/windows.md, doc/macos.md (repoda)
- Sürümler: https://github.com/Genymobile/scrcpy/releases (son sürüm v5.1, 11 Aralık 2026)
- Issues: https://github.com/Genymobile/scrcpy/issues
- Lisans: Apache-2.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-2 bölümü](../bolumler/2026-W51-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=e1xgP7voLEc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
