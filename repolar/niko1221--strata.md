---
repo: Niko1221/Strata
url: https://github.com/Niko1221/Strata
lisans: MIT
surum: v0.2.28 (2026-12-05)
readme_tarihi: 2026-12-04
dogrulama: denenmedi
bolum: trend-short/t2026-12-06-7
ozet: Büyük AI modellerini Windows, Linux ve Mac'te kendi bilgisayarında çalıştıran, tek kurucuyla gelen masaüstü ve terminal uygulaması ile inference motoru.
---

# Strata — kurulum ve ilk örnek

> **Bu belge, README'nin 4 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Strata, büyük AI modellerini kendi bilgisayarında çalıştırmak için bir inference motoru ve uygulama. README'ye göre sohbet, kod ve görsel işleri yerelde yapılıyor; ücretsiz, açık kaynak ve hesap gerektirmiyor. Intel, AMD, Nvidia ve Apple donanımını destekliyor; masaüstü uygulamasıyla ya da sevdiğin coding araçlarıyla birlikte kullanılabiliyor. README hangi modelin hangi ekran kartına ya da Mac belleğine sığdığını gösteren bir model kataloğu ve "hangi model bilgisayarıma uyar" rehberi içeriyor. Masaüstü uygulamasında sohbet, dosyalar ve canlı önizleme tek pencerede; terminal uygulaması modeli ve donanımı çalışırken izlemeyi sağlıyor. Lisansı MIT.

## Gereksinimler

- Windows, Linux ya da Mac.
- Yeterli ekran kartı belleği ya da Mac belleği: README'ye göre gereken bellek modele ve pakete göre değişiyor (bazı paketler 6 GiB ekran kartı ya da 16 GiB Mac ile başlıyor, bazıları 4 GiB kartla başlıyor). Ayrıntı README'nin Models ve Hardware bölümlerinde.
- Model dosyalarını indirmek için internet bağlantısı (ilk açılışta motor ve model indirilir).

## Kurulum

Masaüstü uygulaması: https://github.com/Niko1221/Strata/releases/latest adresinden kendi sistemin için kurucuyu indir (`Strata-0.2.28-windows-x64-setup.exe`, `Strata-0.2.28-linux-x86_64.AppImage` ya da `Strata-0.2.28-macos-arm64.dmg`). README'ye göre ilk açılışta uygulama ekran kartına uygun motoru kendisi indiriyor.

Terminal uygulaması, Linux / Mac:

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

Windows PowerShell:

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

Windows'ta kurulumdan sonra yeni bir terminal aç. Kaynaktan derleme ve Docker için README `docs/SOURCE_INSTALL.md` ve `docs/DOCKER.md` belgelerini gösteriyor.

## İlk çalıştırma

Masaüstünde: uygulamayı kur, bir model seç ve sohbete başla (README).

Terminalde:

```sh
strata launch
```

Ekrandaki adımları izleyerek bir model indir ve başlat (README, ayrıntı `docs/TERMINAL_LAUNCH.md`).

## Bağlantılar

- Repo: https://github.com/Niko1221/Strata
- Sürümler: https://github.com/Niko1221/Strata/releases (son sürüm v0.2.28, 5 Aralık 2026)
- Kurulum rehberi: https://github.com/Niko1221/Strata/blob/main/docs/INSTALL.md
- Issues: https://github.com/Niko1221/Strata/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-06-7 videosu için hazırlandı: https://www.youtube.com/shorts/4ftXqKJolQQ. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
