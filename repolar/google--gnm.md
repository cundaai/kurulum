---
repo: google/GNM
url: https://github.com/google/GNM
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-20-5
ozet: Google'ın açık kaynak 3B parametrik insan modeli ekosistemi; GNM Head insan başı modeli ve görüntü ya da videodan 3B baş çıkaran GNM Prediction.
---

# GNM — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

GNM (Generative aNthropometric Model), Google'ın açık kaynak 3B parametrik insan modelleri ve algı araçları ekosistemi. Bilgisayarlı görü, bilgisayar grafiği ve üretken yapay zekâ işlerinde insan geometrisini ve görünüşünü temsil etmek için kullanılır. Şu an iki paketi var:

- **GNM Head:** insan başı ve yüzünün yüksek ayrıntılı istatistiksel 3B modeli; kimlik, ifade ve baş duruşu ayrı ayrı denetlenir, göz küresi, diş ve dil gibi iç anatomi de içinde. NumPy, JAX, PyTorch ve TensorFlow arka uçlarıyla çalışır.
- **GNM Prediction** (17 Aralık 2026'da çıktı): sıradan RGB görüntülerden ve tek kameralı videodan ifadeli 3B GNM Head mesh'leri çıkaran çıkarım ve optimizasyon paketi.

Lisansı Apache 2.0; README'ye göre ticari ve ticari olmayan kullanıma uygun.

## Gereksinimler

- Python 3.12 veya üstü (3.12 ve 3.13 ile denenmiş) ve temiz bir sanal ortam (mamba/conda, venv, uv…).
- GNM Prediction'ın görselleştirmesi için LLVM (Mitsuba varsayılanda Dr.Jit'in CPU arka ucunda çalışır; NVIDIA CUDA GPU'da `device=RenderDevice.GPU` verilirse gerekmez).
- Video örnekleri için `PATH` üzerinde `ffmpeg`.
- İsteğe bağlı: Kaggle'dan checkpoint indirmek için `kagglehub`.

## Kurulum

1. Ortamı kur (README'nin örneği):

```bash
mamba create -n gnm python=3.12
mamba activate gnm
```

2. LLVM ve ffmpeg:

- Linux: genelde ek bir şey gerekmez; LLVM'siz küçük ya da ekransız container'larda paketli LLVM 15 veya üstünü kur (`sudo apt-get install libllvm18` gibi).
- macOS:

```bash
brew install llvm
export DRJIT_LIBLLVM_PATH="$(brew --prefix llvm)/lib/libLLVM.dylib"
```

- Windows: PyPI'daki `drjit`/`mitsuba` paketleri `LLVM-C.dll` getirmez; conda-forge'dan `libllvm-c19` kur:

```powershell
mamba install -n gnm -c conda-forge libllvm-c19
```

  Gerekirse `$env:DRJIT_LIBLLVM_PATH = "<env_path>\Library\bin\LLVM-C.dll"` ayarla. Ya da resmî Windows LLVM kurucusu (`winget install -e --id LLVM.LLVM`) ve `$env:DRJIT_LIBLLVM_PATH = "C:\Program Files\LLVM\bin\LLVM-C.dll"`.
- ffmpeg: macOS'ta `brew install ffmpeg`, Ubuntu/Debian'da `sudo apt-get install ffmpeg`, Windows'ta `mamba install -n gnm -c conda-forge ffmpeg`.
- Kaggle (isteğe bağlı): `pip install kagglehub`.

3. GNM'i kur (bütün ekosistem):

```bash
git clone https://github.com/google/gnm.git
cd gnm
pip install -e ".[all]"
```

Paketleri ayrı ayrı kurmak için her paketin kendi README'sine bak.

## İlk çalıştırma

Ana README bir ilk çalıştırma örneği vermiyor; kullanım ve örnekler paketlerin kendi README'lerinde:

- GNM Head: `gnm/shape/README.md`
- GNM Prediction (görüntü ve videodan 3B baş, GMR ve Fitter örnekleri): `gnm/prediction/README.md`

Proje sayfasında demolar ve teknik rapor var (bağlantılar aşağıda).

## Sık takılınan yerler

- macOS ve Windows'ta görselleştirme LLVM yolunu bulamazsa `DRJIT_LIBLLVM_PATH` değişkenini yukarıdaki gibi ayarla; Windows'ta conda-forge paketinin adı `libllvm19` değil `libllvm-c19` (README).
- Video örnekleri `mediapy` kullanır ve `ffmpeg`'in `PATH`'te olmasını ister.

## Bağlantılar

- Repo: https://github.com/google/GNM
- Proje sayfası: https://google.github.io/GNM/
- GNM Head teknik raporu: https://arxiv.org/abs/2607.23687
- GNM Head: https://github.com/google/GNM/blob/main/gnm/shape/README.md
- GNM Prediction: https://github.com/google/GNM/blob/main/gnm/prediction/README.md
- Issues: https://github.com/google/GNM/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-20-5 videosu için hazırlandı: https://www.youtube.com/shorts/jTkh9vdSXX4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
