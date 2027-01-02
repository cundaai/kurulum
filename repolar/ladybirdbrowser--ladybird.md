---
repo: LadybirdBrowser/ladybird
url: https://github.com/LadybirdBrowser/ladybird
lisans: BSD-2-Clause
surum: 2026.53.1 (2026-12-31)
readme_tarihi: 2026-12-30
dogrulama: denenmedi
bolum: trend-short/t2027-01-01-9
ozet: Kendi motorunu kullanan, alfa aşamasındaki bağımsız web tarayıcısı.
---

# ladybird — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Ladybird, web standartlarına dayanan kendi motoruyla çalışan bağımsız bir web tarayıcısı. Farklı sitelerin belgeleri ayrı ve yalıtılmış süreçlerde çalışır; görsel çözme ve ağ bağlantıları da ayrı süreçlerdedir. Lisansı BSD-2-Clause.

README'nin uyarısı: alfa yazılım. Bazı siteler çalışmaz ve tarayıcı ara sıra çöker.

## Gereksinimler

- Hazır sürüm için: Linux, macOS ya da Windows.
- Kaynaktan derlemek için (derleme belgesi, 29 Aralık 2026): Qt 6.10 ya da üstü, nasm, C++23 destekleyen bir compiler, Rust, CMake 3.30 ya da üstü; Linux, macOS ve FreeBSD'de GNU Make 4.4 ya da üstü. macOS'ta Xcode 26 ya da üstü.

## Kurulum

En kısa yol hazır alfa sürümü: https://ladybird.org/download/

Kaynaktan derlemek için macOS'ta bağımlılıklar (derleme belgesinden):

```
brew install autoconf autoconf-archive automake ccache cmake libtool make nasm ninja pkg-config
```

Ubuntu, Fedora, Arch ve öbür sistemlerin paket listeleri derleme belgesinde.

## İlk çalıştırma

Hazır sürümde uygulamayı açman yeterli. Kaynaktan, repo klasöründe derleyip çalıştırmak:

```bash
# From /path/to/ladybird
./Meta/ladybird.py run
```

Bozuk bir siteyi tarayıcının içinden bildirebilirsin. Çökmeden sonra raporu okuyup gönderip göndermemeye kendin karar verirsin.

## Sık takılınan yerler

- Bazı dağıtımlardaki Qt eski: örneğin Debian 13, Qt 6.8 ile geliyor ve yapılandırma başarısız oluyor. Yeni Qt'yi kurup `CMAKE_PREFIX_PATH` ile göster.
- Ubuntu 22.04, Ubuntu 24.04 ve Debian 12'de GNU Make 4.3 var; belge `./Meta/install-make.sh "$HOME/.local"` komutunu veriyor.

## Bağlantılar

- Repo: https://github.com/LadybirdBrowser/ladybird
- Site: https://ladybird.org
- Derleme belgesi: https://github.com/LadybirdBrowser/ladybird/blob/master/Documentation/BuildInstructionsLadybird.md
- Hata bildirme kılavuzu: https://github.com/LadybirdBrowser/ladybird/blob/master/ISSUES.md
- Issues: https://github.com/LadybirdBrowser/ladybird/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-01-9 videosu için hazırlandı: https://www.youtube.com/shorts/ClQh3y3eYas. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
