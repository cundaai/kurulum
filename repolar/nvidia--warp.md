---
repo: NVIDIA/warp
url: https://github.com/NVIDIA/warp
lisans: Apache-2.0
surum: v1.20.1 (2026-12-12)
readme_tarihi: 2026-12-21
dogrulama: denenmedi
bolum: 2026-W53-2
ozet: Python fonksiyonlarını ekran kartında çalışan hızlı koda çeviren, fizik simülasyonu ve robotik için NVIDIA framework'ü.
---

# Warp — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Warp, sıradan Python fonksiyonlarını derleyip işlemcide ya da ekran kartında çalışan koda çeviriyor. İçinde fizik simülasyonu, robotik ve geometri işleme için hazır yapı taşları var. Kernel'leri türevlenebilir; PyTorch, JAX ve Paddle ile yapılan makine öğrenmesi pipeline'larında kullanılabiliyor. Lisansı Apache-2.0. Hazır paketlerin içindeki bazı CUDA bileşenleri NVIDIA'nın kendi lisansına tabi (README, "Bundled CUDA Toolkit Components").

## Gereksinimler

- Python 3.11 ya da üstü.
- Windows (x86-64, deneysel Arm64), Linux (x86-64 ve AArch64) ya da Apple Silicon Mac.
- Ekran kartında çalıştırmak için NVIDIA kartı: Turing (`sm_75`) ya da daha yeni bir GPU ve R580 serisi ya da daha yeni sürücü. Kart yoksa işlemcide çalışır.
- Mac'te yalnız işlemci desteği var, Metal hızlandırması yok.

## Kurulum

```text
pip install warp-lang
```

Örnekleri de çalıştıracaksan ek bağımlılıklarla:

```text
pip install "warp-lang[examples]"
```

CUDA 12 kullanıyorsan GitHub Releases sayfasından `+cu12` etiketli paketi indir. Nightly, conda ve kaynaktan derleme için kurulum rehberine bak.

## İlk çalıştırma

README'nin örneği: bir milyon parçacığı yerçekimi altında hareket ettiren kısa bir simülasyon. Bir `.py` dosyasına yapıştırıp çalıştır:

```python
import warp as wp
import numpy as np

num_particles = 1_000_000
dt = 0.01


@wp.kernel
def gravity_step(pos: wp.array[wp.vec3], vel: wp.array[wp.vec3]):
    i = wp.tid()
    position = pos[i]
    dist_sq = wp.length_sq(position) + 0.01  # softened distance
    acc = -1000.0 / dist_sq * wp.normalize(position)  # gravitational pull toward origin
    vel[i] = vel[i] + acc * dt
    pos[i] = pos[i] + vel[i] * dt


rng = np.random.default_rng(42)
positions = wp.array(rng.normal(size=(num_particles, 3)), dtype=wp.vec3)
velocities = wp.array(rng.normal(size=(num_particles, 3)), dtype=wp.vec3)

for _ in range(100):
    wp.launch(gravity_step, dim=num_particles, inputs=[positions, velocities])

print(positions.numpy())
```

Hazır örnekler komut satırından çalışıyor; kalıp şöyle:

```text
python -m warp.examples.<example_subdir>.<example>
```

Örnek dosyalarının bulunduğu klasörü açmak için:

```text
python -m warp.examples.browse
```

## Sık takılınan yerler

- Örneklerin çoğu işlemcide de çalışır, birkaçı CUDA destekli kart ister. Bu, örnek dosyasının başında yazıyor.
- Bazı örnekler bulunduğun klasöre USD dosyası üretir. Bunları UsdView, Blender ya da USD açabilen başka bir programla görüntüleyebilirsin.

## Bağlantılar

- Repo: https://github.com/NVIDIA/warp
- Belgeler: https://nvidia.github.io/warp/stable/
- Kurulum rehberi: https://nvidia.github.io/warp/stable/user_guide/installation.html
- Örnekler: https://github.com/NVIDIA/warp/tree/main/warp/examples
- Sürümler: https://github.com/NVIDIA/warp/releases

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-2 bölümü](../bolumler/2026-W53-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Yn4V899kyTY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
