---
repo: NVIDIA/physicsnemo
url: https://github.com/NVIDIA/physicsnemo
lisans: Apache-2.0
surum: v2.3.0 (2026-11-21)
readme_tarihi: 2026-11-13
dogrulama: denenmedi
bolum: trend-short/t2026-12-20-6
ozet: Aerodinamik, hava tahmini, yapı mekaniği gibi alanlarda fizik yapay zekâ modelleri kurmak, eğitmek ve ölçeklemek için NVIDIA'nın açık kaynak PyTorch framework'ü.
---

# PhysicsNeMo — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

NVIDIA PhysicsNeMo, fizik makine öğrenmesi (physics ML), bilimsel makine öğrenmesi (SciML) ve bilim ile mühendislik için yapay zekâ işlerinde kullanılan açık kaynak bir PyTorch framework'ü. Yeniden kullanılabilir kütüphane parçaları ve uçtan uca eğitim tarifleri (recipe) sunar: dış aerodinamik, bölgesel hava tahmini (StormCast), çarpışma dinamiği, yarı iletken paketleme, damar içi akış, veri merkezinde gerçek zamanlı sıcaklık ve hava akışı tahmini, metal sinterleme gibi. Amaç, pahalı simülasyonları her seferinde baştan çalıştırmak yerine onları hızlı tahmin eden modeller (surrogate) kurmak. Mevcut PyTorch iş akışını değiştirmeden tam bir mimariyi, bir katmanı ya da bir veri dönüşümünü kullanabilirsin. Lisansı Apache 2.0.

## Gereksinimler

- Python (desteklenen sürümler ve isteğe bağlı bağımlılık grupları `pyproject.toml` içinde).
- Varsayılan kurulum CUDA 13 arka ucunu seçer; NVIDIA GPU'lu bir makine. CUDA 12 arka ucu yalnız Linux'ta çalışır ve PyTorch 2.13 kullanır.
- GPU'ya özgü RAPIDS paketleri olmadan temel kurulum da var (aşağıda).
- Kaynaktan çalışmak için `uv`.

## Kurulum

README'nin başındaki komut (CUDA 13):

```bash
pip install "nvidia-physicsnemo[cu13]"
```

CUDA 12 arka ucu (pip `pyproject.toml` içindeki index ayarını okumadığı için CUDA 12.9 PyTorch index'i elle verilir):

```bash
pip install "nvidia-physicsnemo[cu12]" \
  --extra-index-url https://download.pytorch.org/whl/cu129
```

PyPI'ın varsayılan PyTorch dağıtımıyla, CUDA'ya özgü RAPIDS paketleri olmadan temel kurulum:

```bash
pip install nvidia-physicsnemo
```

İsteğe bağlı özellikler iki arka uçla da birleşir, örneğin:

```bash
pip install "nvidia-physicsnemo[cu13,gnns]"
```

Kaynaktan, `uv` ile:

```bash
git clone https://github.com/NVIDIA/physicsnemo.git
cd physicsnemo
uv sync --extra cu13
```

## İlk çalıştırma

README bir "merhaba dünya" komutu vermiyor; bir tarifle başlayıp onu kendi verine, geometrine ve fiziğine uyarlamanı öneriyor. Alana göre başlangıç noktaları (repoda `examples/` altında):

- Mühendislik tasarımı ve CFD: `examples/cfd/external_aerodynamics/unified_external_aero_recipe` ve veri merkezi hava akışı `examples/cfd/datacenter`.
- Hava, iklim ve su: `examples/weather` ve sel modellemesi `examples/weather/flood_modeling`.
- Yapılar ve üretim: `examples/structural_mechanics/deforming_plate`.
- Yer bilimleri: `examples/reservoir_simulation`.
- Sağlık: `examples/healthcare/brain_anomaly_detection`.
- Üretken ve ters fizik: `examples/generative/topodiff`; simülasyon seçimi için `examples/active_learning`.

Bütün tarifler: `examples/README.md`.

Coding agent'larla: repoda Codex, Claude Code ve uyumlu agent'lar için NVIDIA'nın yazdığı iki skill var. **PhysicsNeMo Discover** bir SciML görevi için uygun model, datapipe, örnek ve belgeyi bulur (`skills/physicsnemo-discover/SKILL.md`); **PhysicsNeMo ShardTensor** alan paralelliği, DDP ya da FSDP2 entegrasyonu ve çok GPU'lu doğruluk testleri için yardım eder (`skills/physicsnemo-shard-tensor/SKILL.md`).

## Sık takılınan yerler

- CUDA 12 kurulumunda `--extra-index-url` satırı unutulursa pip yanlış PyTorch dağıtımını çeker (README: pip, `pyproject.toml` içindeki index ayarını okumaz).
- Kurulum bağımlılıkları indirir; bazı datapipe'lar ve örnekler istediğinde veri kümesi ya da model checkpoint'i de indirir. README'deki uyarıya göre bu dış malzemelerin koşullarını ve lisanslarını denetlemek kullanıcının sorumluluğunda.

## Bağlantılar

- Repo: https://github.com/NVIDIA/physicsnemo
- Ürün sayfası: https://developer.nvidia.com/physicsnemo
- Belgeler: https://docs.nvidia.com/physicsnemo/latest/
- Örnek kataloğu: https://github.com/NVIDIA/physicsnemo/blob/main/examples/README.md
- Sürümler: https://github.com/NVIDIA/physicsnemo/releases (son sürüm v2.3.0, 21 Kasım 2026)
- Issues: https://github.com/NVIDIA/physicsnemo/issues · Tartışmalar: https://github.com/NVIDIA/physicsnemo/discussions

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-20-6 videosu için hazırlandı: https://www.youtube.com/shorts/xd0uMFSoAE4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
