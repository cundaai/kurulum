---
repo: jellyfin/jellyfin
url: https://github.com/jellyfin/jellyfin
lisans: GPL-2.0
surum: v12.4 (2026-10-26)
readme_tarihi: 2026-11-06
dogrulama: denenmedi
bolum: trend-short/t2026-12-08-1
ozet: Film, dizi ve müziğini kendi sunucunda toplayıp farklı cihazlardaki uygulamalara yayınlayan açık kaynak medya sunucusu.
---

# Jellyfin — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Jellyfin, medya arşivini kendi sunucunda yönetip yayınlamanı sağlayan açık kaynak bir medya sistemidir. README kendini Emby ve Plex'in alternatifi olarak tanıtır: medya, ayrılmış bir sunucudan birden çok uygulama üzerinden son kullanıcı cihazlarına gider. README'ye göre premium lisans ya da ücretli özellik yoktur. Sunucuyu kurmak ve bakımını yapmak kullanıcıya düşer. Lisansı GPL-2.0.

Bu repo Jellyfin'in **backend sunucusunun** kodudur. Hazır kurulum için README, projenin indirme sayfasına ve kurulum rehberine yönlendirir; aşağıdaki komutlar sunucuyu kaynaktan çalıştırmak içindir.

## Gereksinimler

- Kaynaktan derlemek için .NET 10 SDK (README: "you must first install the .NET 10 SDK").
- ffmpeg: README, Jellyfin'in kendi derlemesi jellyfin-ffmpeg'i gösterir.
- Web arayüzü bu repoda değil: jellyfin-web reposundan derlenir ya da var olan bir Jellyfin kurulumundan alınır (Windows kurulumunda `C:\Program Files\Jellyfin\Server\jellyfin-web`).
- Sunucuyu çalışırken hata ayıklamak istersen bir IDE: Visual Studio (en az 2022) ya da Visual Studio Code.

## Kurulum

Hazır kurulum (önerilen yol): https://jellyfin.org/downloads adresindeki indirme sayfası ve https://jellyfin.org/docs/general/installation/ kurulum rehberi. README bu adımları kendisi anlatmaz, yalnız bu sayfalara bağlantı verir.

Kaynaktan çalıştırma (README'nin "Running From the Command Line" bölümü; repo `jellyfin` adlı klasöre klonlanmış olmalı):

```bash
cd jellyfin                          # Move into the repository directory
dotnet run --project Jellyfin.Server --webdir /absolute/path/to/jellyfin-web/dist # Run the server startup project
```

İkinci yol, önce derleyip çıkan dosyayı doğrudan çalıştırmak:

```bash
dotnet build                       # Build the project
cd Jellyfin.Server/bin/Debug/net10.0 # Change into the build output directory
```

Sonra Linux ve Mac'te `./jellyfin`, Windows'ta `jellyfin.exe` çalıştırılır. Desteklenen bütün seçenekler için `--help`.

Visual Studio'da `.slnx` dosyasını açıp `F5`; Visual Studio Code'da klasörü açıp önerilen ("Workspace Recommendations") eklentileri kurduktan sonra `F5`.

## İlk çalıştırma

1. Sunucu web arayüzünü de sunacak şekilde çalışıyorsa tarayıcıda `http://localhost:8096` adresini aç.
2. Kurulum sihirbazını tamamla (web arayüzü ayrı barındırılıyorsa sihirbaz çalışmaz; README notu).
3. API belgeleri: `http://localhost:8096/api-docs/swagger/index.html`.

README medya kitaplığı ekleme ya da cihaz bağlama adımlarını anlatmaz; bunlar için projenin hızlı başlangıç rehberine bak (https://jellyfin.org/docs/general/quick-start).

## Sık takılınan yerler

- Web arayüzünü ayrı barındırmak için sunucuya `--nowebclient` ver ya da `JELLYFIN_HOSTWEBCLIENT=false` ortam değişkenini ayarla; bu durumda kurulum sihirbazı çalışmaz (README).
- GitHub Codespaces'te arayüz ilk açılışta kurulum yerine giriş sayfasını gösterebilir; sayfayı bir kez yenileyince kuruluma yönlenir (README). Dışarıdan erişim için portları public yapmak gerekir.
- Testler: `dotnet test`.

## Bağlantılar

- Repo: https://github.com/jellyfin/jellyfin
- Site ve belgeler: https://jellyfin.org · https://jellyfin.org/docs/
- Web arayüzü: https://github.com/jellyfin/jellyfin-web
- ffmpeg derlemesi: https://github.com/jellyfin/jellyfin-ffmpeg
- Sürümler: https://github.com/jellyfin/jellyfin/releases (son sürüm v12.4, 26 Ekim 2026)
- Issues: https://github.com/jellyfin/jellyfin/issues
- Video: Haftanın Popüler Repoları, "Plex'e boşuna para ödeme: jellyfin" Short'u (8 Aralık 2026)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-08-1 videosu için hazırlandı: https://www.youtube.com/shorts/vLWbBxzo6Dg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
