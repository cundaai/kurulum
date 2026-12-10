---
repo: zeux/meshoptimizer
url: https://github.com/zeux/meshoptimizer
lisans: MIT
surum: v1.3 (2026-09-25)
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: trend-short/t2026-12-09-8
ozet: 3D mesh'leri GPU'da daha hızlı çizilecek biçimde düzenleyen, küçülten ve sadeleştiren açık kaynak C/C++ kütüphanesi; yanında glTF dosyalarını optimize eden gltfpack aracı gelir.
---

# meshoptimizer — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

meshoptimizer, GPU üçgen mesh'lerini çizerken işlenen vertex ve index verisini GPU'nun aşamalarına uygun hâle getiren algoritmalar sunar; ayrıca mesh'in karmaşıklığını ve depolama yükünü azaltan algoritmalar da içerir. Bütün algoritmalar için C ve C++ arabirimi vardır; Rust için `meshopt` crate'i, bazı algoritmalar için JavaScript arabirimi (`meshoptimizer.js`) bulunur. Yanında iki proje gelir: glTF dosyalarını komut satırından kendiliğinden optimize eden gltfpack ve kümelenmiş sadeleştirmeyle sürekli ayrıntı düzeyi (LOD) için tek başlık dosyalı clusterlod.h. Lisansı MIT.

## Gereksinimler

- C/C++ derleyicisi; README'ye göre kaynak dosyalar bütün büyük derleyicilerde uyarısız ve özel seçeneksiz derlenir.
- İstersen CMake.
- gltfpack için hazır ikili ya da npm.

## Kurulum

Git ile son sürüm:

```
git clone -b v1.3 https://github.com/zeux/meshoptimizer.git
```

Ya da GitHub'dan .zip arşivi: https://github.com/zeux/meshoptimizer/archive/v1.3.zip

Kütüphane ayrıca ArchLinux, Debian, Fedora, FreeBSD, Nix ve Ubuntu paketleri, bir Vcpkg portu ve bir Conan paketi olarak da var (bağlantılar README'nin "Installing" bölümünde).

Projeye eklemenin iki yolu var (README "Building"): kütüphaneyi CMake ile derlemek (tek başına ya da kendi projenin parçası olarak) ya da kaynak dosyaları kendi derleme sistemine eklemek; yalnız kullandığın algoritmaların dosyalarını eklemen yeter.

gltfpack, Releases sayfasında hazır ikili olarak ve npm paketi olarak var; README daha verimli oldukları ve doku sıkıştırmayı destekledikleri için hazır ikilileri öneriyor.

## İlk çalıştırma

Kodunda başlık dosyasını ekle ve fonksiyonları çağır; başlık C uyumludur:

```c
#include "meshoptimizer.h"
```

README hangi algoritmanın hangi sırayla uygulanacağını "Core pipeline" bölümünde adım adım anlatıyor. glTF dosyaları için gltfpack'in kullanımı `gltf/README.md` belgesinde.

## Bağlantılar

- Repo: https://github.com/zeux/meshoptimizer
- Site: https://meshoptimizer.org/
- gltfpack: https://github.com/zeux/meshoptimizer/blob/master/gltf/README.md · https://www.npmjs.com/package/gltfpack
- Sürümler: https://github.com/zeux/meshoptimizer/releases
- Issues: https://github.com/zeux/meshoptimizer/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-09-8 videosu için hazırlandı: https://www.youtube.com/shorts/O94htpGeCdk. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
