---
repo: dmtrKovalenko/fframes
url: https://github.com/dmtrKovalenko/fframes
lisans: MIT
surum: v1.4.4 (2026-12-07)
readme_tarihi: 2026-12-11
dogrulama: denenmedi
bolum: 2026-W50
ozet: Videoları Rust koduyla tanımlayıp hızlıca render eden, AI agent'la birlikte çalışmak için tasarlanmış framework.
---

# fframes — kurulum ve ilk örnek

> **Bu belge, README'nin 11 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

fframes, videoyu koddan üreten bir framework. Her kare, `svgr!` makrosuyla yazılmış bir Rust fonksiyonunun döndürdüğü bir SVG ağacı; zaman çizelgesi, animasyon, ses, altyazı, shader ve 3D desteği var. Binlerce satırlık video kodunu senin yazmayacağını varsayıyor: amacı AI agent'ın hızlı deneme yapabilmesi, senin için kullanışlı bir canlı önizleme ve hızlı render (README, Remotion'dan 30 kat daha hızlı olduğunu söylüyor). Repoda tanıtım videosu, podcast, TikTok tarzı dikey video, Lottie, shader gibi birçok örnek var. Lisansı MIT.

## Gereksinimler

- Rust. fframes'in kendi editörü üzerinde çalışacaksan ayrıca Node.js.
- ffmpeg'in libav kütüphaneleri statik bağlanır. macOS ve Linux'ta (arm64 ve x86_64) hazır derlenmiş sürüm indirilir; öbür sistemlerde kaynaktan derlenir. Her iki durumda da bağlanılan sistem kodlayıcıları kurulu olmalı.
- macOS:

```sh
brew install pkg-config ffmpeg x264 x265 opus nasm ninja
```

- Debian tabanlı Linux:

```sh
sudo apt-get install -y yasm nasm ffmpeg libx264-dev libx265-dev libopus-dev libclang-dev clang ninja-build libvpx-dev libasound2-dev
```

- Arch tabanlı Linux:

```sh
sudo pacman -S ninja yasm nasm ffmpeg x264 x265 opus clang
```

- Nix kullanıyorsan repo klasöründe `nix-shell`.
- Windows: ffmpeg kaynaktan derlenmez; hazır bir **FFmpeg 9.0** shared derlemesi ve bindgen için LLVM gerekir. `FFMPEG_DIR`, `LIBCLANG_PATH` ve `PATH` ayarları README'nin Windows bölümünde; codec özelliklerini (`h264`, `h265`…) kapalı bırak.

## Kurulum

README'nin önerdiği yol agent'la başlamak: önce skill'i ekle, sonra sevdiğin AI agent'tan istediğin videoyu yapmasını iste ve üzerinden geç.

```sh
npx skills add https://fframes.studio
```

Agent olmadan, komut satırı aracını kurup yeni bir proje açmak için:

```sh
cargo install --locked cargo-fframes
cargo fframes new my-video
cd my-video && cargo run --release -- preview
```

`cargo fframes new` şu seçenekleri alır: `--template single-scene|multi-scene`, `--format landscape|portrait|square|uhd`, `--fps`, `--title` ve `--backend`. macOS ve Linux'ta (arm64, x86_64) ilk derleme hazır Skia ve ffmpeg kütüphanelerini indirir ve hızlı bir makinede bir dakikadan kısa sürer; başka sistemlerde ya da özellik birleşimlerinde bunlar kaynaktan derlenir (20 dakikaya kadar). Sonraki derlemeler saniyeler sürer. `main` dalını izlemek için kurulumda `--git https://github.com/dmtrKovalenko/fframes` ver.

## İlk çalıştırma

Yukarıdaki `cargo run --release -- preview` komutu yeni projenin önizleme penceresini açar. Önizlemede (README):

- Film şeridini sürükleyerek ileri geri git, bir sahne işaretine tıklayarak o sahnenin ilk karesinde dur.
- `[` ve `]` ile sahneler arasında geç, `,` ve `.` ile bir kare ilerle ya da geri git.
- `Space` oynatır ya da durdurur, `T` zaman çizelgesini gizleyip videoyu büyütür.

Repoyu klonladıysan örneklerden birini önizle (`just` komutu gerekir):

```sh
just preview hello-world
just preview teej-podcast --software-decode
```

Kodunu okumak için en iyi başlangıç `examples/hello-world`: zaman çizelgesi boyunca hareket eden bir kare ve o anki kare numarasını yazan bir metin.

Önizleme penceresi açmadan tek bir kareye bakmak için Skia'sız (CPU) bir proje:

```sh
cargo fframes new my-cpu-video --backend cpu --yes
cd my-cpu-video && cargo run --release -- frame 1s
```

`--backend cpu` ile açılan projede `preview` komutu yok.

## Sık takılınan yerler

README'nin "Troubleshooting" bölümünden:

- `ffmpeg-sys-fframes` derlenirken hata: yukarıdaki listedeki bir sistem kütüphanesi eksik (`nasm`, `pkg-config`, codec paketleri).
- Skia bağlamalarında bindgen ya da libclang hatası (yalnız Skia kaynaktan derlenirken, örneğin `metal` ve `vulkan` birlikte açıkken): `LIBCLANG_PATH` çalışan bir libclang'ı göstermeli; macOS'ta Xcode'unki:

```sh
export LIBCLANG_PATH=$(xcode-select -p)/Toolchains/XcodeDefault.xctoolchain/usr/lib
```

- Metin yanlış yazı tipiyle çıkıyor: `inspect` komutu `No match for ... font-family` der; yazı tipi dosyasını projenin `media/` klasörüne koy ve tam aile adını kullan.
- Kaynaktan derlenen ffmpeg önbelleğe alınıp farklı işlemcili bir makinede çalıştırılırsa `SIGILL` (geçersiz komut) hatası çıkabilir; README bu durum için `build-portable` özelliğini öneriyor.
- macOS'ta önizleme desteklenen videolar için VideoToolbox'ı dener; sorun olursa `preview --software-decode` çözme işini işlemciye verir.

## Bağlantılar

- Repo: https://github.com/dmtrKovalenko/fframes
- Site: https://fframes.studio
- Örnekler: https://github.com/dmtrKovalenko/fframes/tree/main/examples
- Sürümler: https://github.com/dmtrKovalenko/fframes/releases (son sürüm v1.4.4, 7 Aralık 2026)
- Issues: https://github.com/dmtrKovalenko/fframes/issues
- Video: Haftanın Popüler Repoları, 7–13 Aralık 2026 Pazartesi bölümü (listenin 3. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50 bölümü](../bolumler/2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=uBaBwABImDU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
