---
repo: kklemon/gpucc
url: https://github.com/kklemon/gpucc
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-27
dogrulama: denenmedi
bolum: trend-short/t2027-01-01-5
ozet: C kodunu NVIDIA ekran kartında derleyen deneysel C compiler'ı.
---

# gpucc — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

gpucc, C99 ve GNU-C kodunu CUDA ile GPU üzerinde derler: ön işleme, ayrıştırma, optimizasyon ve x86-64 makine kodu üretimi ekran kartında yapılır. README'deki ölçümde RTX 3090 ve önceden açık bekleyen daemon ile Linux 6.12.6 çekirdeği yaklaşık 0,24 saniyede (tek işlemcili yapı) ve 0,56 saniyede (SMP yapı) derleniyor. Lisansı MIT.

README'nin uyarısı: proje deneysel ve çok erken aşamada. Dil desteği eksik, gerçek işlerde kullanılmamalı.

## Gereksinimler

- Linux (`x86_64`)
- NVIDIA GPU (README `sm_75` ve üstünün denendiğini yazıyor)
- CUDA Toolkit (`nvcc`)
- Bağlama (linking) için bir C compiler'ı (`cc` ya da `gcc`)

## Kurulum

README ayrı bir indirme adımı vermiyor; repoyu klonladıktan sonra klasöründe:

```bash
# Build gpucc (auto-detects your GPU architecture via nvidia-smi)
make -j$(nproc)
```

Testler:

```bash
# Run the C99, kernel-features, and inline-asm torture suites
make test
```

## İlk çalıştırma

Tek dosyalık bir C programını derleyip çalıştırmak:

```bash
# Compile and link a C program directly
./build/gpucc hello.c -o hello && ./hello
```

Çok dosyalı bir projeyi aşama aşama süre ölçümüyle derlemek:

```bash
# Compile a multi-file project into .o files with per-stage GPU profiling
./build/gpucc --profile --outdir /tmp/objs -Iinclude src/*.c
```

## Sık takılınan yerler

- Her çalıştırmada yaklaşık 150 ms CUDA açılış süresi var; art arda derlemelerde Daemon Mode belgesine bak.
- Üretilen kod `-O0` / `-O1` düzeyinde: README'ye göre yoğun hesap yapan döngülerde `gcc -O2`'den yaklaşık 2–7 kat yavaş.
- Hata mesajları sınırlı; kodun geçerli C99 / GNU-C olması beklenir.
- AMD ekran kartı desteklenmiyor (yol haritasında).

## Bağlantılar

- Repo: https://github.com/kklemon/gpucc
- Ölçümler: https://github.com/kklemon/gpucc/blob/master/docs/benchmarks.md
- Daemon Mode: https://github.com/kklemon/gpucc/blob/master/docs/daemon.md
- Linux çekirdeği: https://github.com/kklemon/gpucc/blob/master/docs/linux-kernel.md
- Issues: https://github.com/kklemon/gpucc/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-01-5 videosu için hazırlandı: https://www.youtube.com/shorts/KeAQL2YdyuI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
