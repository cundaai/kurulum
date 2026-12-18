---
repo: jart/cosmopolitan
url: https://github.com/jart/cosmopolitan
lisans: ISC
surum: 5.1.0 (2026-12-14)
readme_tarihi: 2026-12-14
dogrulama: denenmedi
bolum: trend-short/t2026-12-17-3
ozet: C ve C++ programlarını bir kez derleyip Linux, Mac, Windows ve BSD sistemlerinde aynı dosyayla çalıştırmayı sağlayan C kütüphanesi.
---

# Cosmopolitan — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Cosmopolitan Libc, C ve C++'ı "bir kez derle, her yerde çalıştır" diline çeviriyor. README'ye göre Java'ya benziyor ama yorumlayıcı ya da sanal makine istemiyor: sıradan GCC ve Clang'i, Linux, Mac, Windows, FreeBSD, OpenBSD 7.3, NetBSD ve BIOS üzerinde doğrudan çalışan tek bir dosya biçimi üretecek şekilde yeniden yapılandırıyor. Çalışma zamanı varsayılan olarak sistem çağrısı ve fonksiyon çağrısı günlüğü gibi sorun giderme araçlarını da içeriyor. Lisansı ISC.

## Gereksinimler

- Desteklenen sistemlerden biri (Linux, Mac, Windows, FreeBSD, OpenBSD, NetBSD).
- `cosmocc` derleyicisini indirmek ve açmak için `wget` ve `unzip` (README'deki komutlar bunları kullanıyor).
- Repoyu kaynaktan derlemek için GNU Make'in güncel bir sürümü; sistem geneli APE Loader kurulumu için `sudo` erişimi (README bunu öneriyor, zorunlu değil).

## Kurulum

Hazır `cosmocc` derleyicisini https://cosmo.zip/pub/cosmocc/ adresinden al:

```sh
mkdir -p cosmocc
cd cosmocc
wget https://cosmo.zip/pub/cosmocc/cosmocc.zip
unzip cosmocc.zip
```

README bu klasörün `PATH`'e eklenmesini ayrıca anlatmıyor; aşağıdaki `cosmocc` komutunun çalışması için derleyicinin `bin` klasörüne ulaşılabilir olması gerekir.

Repoyu kaynaktan derlemek istersen README önce sistem geneli APE Loader'ı kurmayı öneriyor (`sudo` ister):

```sh
ape/apeinstall.sh
```

ve Cosmopolitan Make ile derleme:

```sh
curl -LO https://cosmo.zip/pub/cosmos/bin/gmake
./gmake -j8
o//examples/hello
```

## İlk çalıştırma

README'deki örnek program, `hello.c`:

```c
// hello.c
#include <stdio.h>

int main() {
  printf("hello world\n");
}
```

Derle ve çalıştır:

```sh
cosmocc -o hello hello.c
./hello
```

Sistem çağrılarını günlüğe yazmak:

```sh
./hello --strace
```

Fonksiyon çağrılarının çok daha ayrıntılı günlüğü:

```sh
./hello --ftrace
```

autotools kullanan sıradan açık kaynak projeleri derlemek için README'nin önerdiği yol:

```sh
export CC=x86_64-unknown-cosmo-cc
export CXX=x86_64-unknown-cosmo-c++
./configure --prefix=/opt/cosmos/x86_64
make -j
make install
```

## Sık takılınan yerler

- Repo çok büyük; README tek bir hedefi derlemeyi öneriyor, örnek: `.cosmocc/current/bin/gmake o//test/posix/signal_test`.
- Çok küçük dosyalar için (README: 12 kb'a kadar) `.cosmocc/current/bin/gmake m=tiny`; öbür işletim sistemlerinin desteğini çıkarmak için `m=tinylinux`. Ayrıntı `build/config.mk` dosyasında.

## Bağlantılar

- Repo: https://github.com/jart/cosmopolitan
- Derleyici indirmeleri: https://cosmo.zip/pub/cosmocc/
- Sürümler: https://github.com/jart/cosmopolitan/releases (son sürüm 5.1.0, 14 Aralık 2026)
- Issues: https://github.com/jart/cosmopolitan/issues
- Video: Haftanın Popüler Repoları, 17 Aralık 2026 tek repoluk Short

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-17-3 videosu için hazırlandı: https://www.youtube.com/shorts/jjyLm3jam6s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
