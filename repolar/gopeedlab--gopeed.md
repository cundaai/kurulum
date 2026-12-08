---
repo: GopeedLab/gopeed
url: https://github.com/GopeedLab/gopeed
lisans: GPL-3.0
surum: v2.0.0 (2026-11-25)
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: trend-short/t2026-12-07-8
ozet: HTTP, FTP, HLS (m3u8), BitTorrent, magnet ve ed2k indirmelerini tek uygulamada toplayan; masaüstü, telefon ve web'de çalışan açık kaynak indirme yöneticisi.
---

# Gopeed — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Gopeed, Go ve Flutter ile yazılmış, ücretsiz ve açık kaynak bir indirme yöneticisi. README'ye göre HTTP/HTTPS, FTP/FTPS/FTPES, HLS (`.m3u8` parçalarını tek oynatılabilir dosyada birleştirir), BitTorrent dosyaları, magnet bağlantıları ve ed2k ile indirir. HTTP'de çoklu bağlantı kullanır; BitTorrent tarafında DHT, uTP, Web Seeds, dosya seçerek indirme, tracker yönetimi ve oran ya da süreye göre seed sınırı var. Görevleri duraklatıp sürdürebilir, toplu işlem yapabilir, kategorilere ayırabilirsin; yeniden başlatmadan sonra görevler geri gelir. Arayüz Flutter ile doğrudan çizilir (Electron ya da WebView yok). Tarayıcı eklentisiyle Chrome, Edge ve Firefox'tan indirme gönderilir; JavaScript eklentileriyle video siteleri, model depoları ve bulut depolama gibi yeni kaynaklar eklenir. REST API, CLI, webhook, indirme sonrası betikler ve AI agent'lar için bir MCP endpoint'i de var. Lisansı GPL-3.0.

## Gereksinimler

- Hazır uygulama için: Windows, macOS, Linux, Android ya da iOS; ayrıca web sürümü. README Docker ve QNAP ile kurulum seçeneklerinin olduğunu söylüyor ama komutlarını vermiyor (resmî siteye bak).
- Komut satırı aracı için ek bir şey gerekmiyor: platformuna uygun zip dosyası yeterli.
- Kaynaktan derlemek için (README "Development" bölümü): Go 1.27.4, Flutter 3.41.6 ve cgo için çalışan bir C toolchain. Masaüstü derlemesinde Flutter'ın resmî desktop kılavuzuna göre kurulum; telefon derlemesinde ayrıca `gomobile`.

## Kurulum

README hazır uygulama için komut vermiyor; kurulum dosyaları iki yerden indirilir:

- Resmî indirme sayfası: https://gopeed.com
- GitHub Releases: https://github.com/GopeedLab/gopeed/releases/latest

Komut satırı aracı: Releases sayfasından platformuna uygun `gopeed-cli-v<version>-<platform>-<arch>.zip` dosyasını indir, aç ve klasörün içindeki `gopeed` dosyasını çalıştır (Windows'ta `gopeed.exe`). Intel Mac için `macos-amd64`, Apple Silicon için `macos-arm64` dosyasını seç.

Tarayıcıdan indirmeleri Gopeed'e göndermek için tarayıcı eklentisi ayrı bir repoda: https://github.com/GopeedLab/browser-extension

Kaynaktan derlemek istersen önce repoyu klonla (README'deki komut):

```bash
git clone git@github.com:GopeedLab/gopeed.git
```

macOS masaüstü derlemesi (Windows ve Linux komutları README'nin "Build" bölümünde; yalnız çıktı yolu değişiyor):

```bash
go build -tags nosqlite -ldflags="-w -s" -buildmode=c-shared -o ui/flutter/macos/Frameworks/libgopeed.dylib github.com/GopeedLab/gopeed/bind/desktop
cd ui/flutter
flutter build macos
```

Web uygulaması ve sunucusu:

```bash
cd ui/flutter
flutter build web
cd ../../
rm -rf cmd/web/dist
cp -r ui/flutter/build/web cmd/web/dist
CGO_ENABLED=0 go build -tags nosqlite,web -ldflags="-s -w" -o bin/ github.com/GopeedLab/gopeed/cmd/web
```

Android ve iOS derlemesi önce `gomobile` kurulumunu ister:

```bash
go install golang.org/x/mobile/cmd/gomobile@latest
go get golang.org/x/mobile/bind
gomobile init
```

Ardından README'deki `gomobile bind …` ve `flutter build apk` (Android) ya da `flutter build ios --no-codesign` (iOS) komutları çalıştırılır.

## İlk çalıştırma

Masaüstü ya da telefon uygulamasında: uygulamayı aç, bir indirme bağlantısı, magnet bağlantısı ya da torrent dosyası ekleyip görevi başlat. README bu adımları ekran ekran anlatmıyor; ayrıntılar resmî sitede.

Komut satırı aracıyla README'deki örnekler (adresler örnek; kendi bağlantınla değiştir):

```sh
gopeed -D ./downloads https://example.com/demo.zip
gopeed resolve --extension ./my-extension https://example.com/page
gopeed --extension ./my-extension -D ./downloads --format json https://example.com/page
gopeed ext eval -e 'gopeed.host.env.version'
```

- İlk satır dosyayı `./downloads` klasörüne indirir; ilerleme çubuğu aynı satırda güncellenir, son satır kayıt klasörünü ya da hata nedenini yazar.
- `resolve` indirmeden önce dosya adlarını ve boyutlarını gösterir; `--extension` bir eklentiyi yalnız o çalıştırma için yükler.
- `--format json` sonucu tek bir JSON nesnesi olarak yazar (betiklerde kullanmak için); başarısız işlemde çıkış kodu sıfırdan farklıdır. `--verbose` ilerleme çubuğunu stderr'e verir.
- Vekil sunucu için `--proxy http://127.0.0.1:7890`; bütün ayarlar için `gopeed --help`.

AI agent ile kullanmak: README, Gopeed'in MCP endpoint'ine bağlanan bir agent'a "Download the latest Gopeed client for Windows." gibi doğal dille iş verilebildiğini söylüyor; `resolve_task`, `create_task`, `list_tasks`, `pause_task`, `install_extension` gibi araçları listeliyor. MCP endpoint'inin nasıl açılıp agent'a bağlanacağını README yazmıyor; resmî belgelere bak.

## Bağlantılar

- Repo: https://github.com/GopeedLab/gopeed
- Resmî site ve indirme: https://gopeed.com
- Eklenti mağazası: https://gopeed.com/store
- Tarayıcı eklentisi: https://github.com/GopeedLab/browser-extension
- Sürümler: https://github.com/GopeedLab/gopeed/releases (son sürüm v2.0.0, 25 Kasım 2026)
- Issues: https://github.com/GopeedLab/gopeed/issues · Discord: https://discord.gg/ZUJqJrwCGB
- Katkı: https://github.com/GopeedLab/gopeed/blob/main/CONTRIBUTING.md

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-07-8 videosu için hazırlandı: https://www.youtube.com/shorts/gSyEPSG2elQ. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
