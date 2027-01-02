---
repo: OpenBMB/MiniCPM-o
url: https://github.com/OpenBMB/MiniCPM-o
lisans: Apache-2.0
surum: 20250527 (2025-05-27)
readme_tarihi: 2026-12-31
dogrulama: denenmedi
bolum: 2026-W53-3
ozet: Aynı anda dinleyen, gören ve konuşan, konuşurken araç da çağırabilen açık ağırlıklı yapay zekâ modeli.
---

# MiniCPM-o — kurulum ve ilk örnek

> **Bu belge, README'nin 31 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulumun ayrıntıları reponun kendi belgelerinden (docs/minicpm_o5dot5/transformers.md) ve ayrı bir repo olan OpenBMB/CPM-o-Desktop'ın README'sinden; ikisi de 1 Ocak 2027'de okundu.

## Ne işe yarar

MiniCPM-o 5.5, canlı görüntüyü ve sesi sürekli işlerken konuşabilen bir model. Sözünü kestiğinde ya da fikrini değiştirdiğinde uyum sağlıyor; bir aracı çalıştırırken dinlemeyi ve konuşmayı bırakmıyor. Model ağırlıkları 29 Aralık 2026'da yayınlandı. Aynı repoda görüntü, belge ve video anlayan MiniCPM-V 4.7 de var. Masaüstü uygulaması CPM-o Desktop ayrı bir repoda duruyor.

## Gereksinimler

- Kurmadan denemek için tarayıcı ve mikrofon: resmî platformdaki canlı deneme sayfası.
- Transformers yolu için NVIDIA ekran kartı, Python (belge 3.12 ile denendiğini yazıyor) ve `transformers>=5.27.0`.
- Görüntüden kare ayıklamak ve video üretmek için FFmpeg.
- Masaüstü uygulamasıyla yerelde çalıştırmak için Apple Silicon Mac; README 32 GB birleşik bellek öneriyor. İndirme yaklaşık 23 GiB, dönüştürme için 50 GiB boş yer ayır.

## Kurulum

Kurmadan deneme: https://platform.modelbest.ai/playground/duplex

Transformers ile, ses üretimi ve akış dahil:

```bash
pip install "transformers>=5.27.0" accelerate torch torchaudio "minicpmo-utils[all]>=2.0.5"
```

Ses üretimi ve akış gerekmiyorsa:

```bash
pip install "transformers>=5.27.0" accelerate torch torchaudio "minicpmo-utils>=2.0.5"
```

Masaüstü uygulaması için hazır dosyalar: https://github.com/OpenBMB/CPM-o-Desktop/releases. Kaynaktan çalıştırmak için (README Node.js 22.23.3 ve pnpm 11.7.0 öneriyor):

```sh
git clone https://github.com/OpenBMB/CPM-o-Desktop.git
cd CPM-o-Desktop
pnpm install
pnpm -r build
pnpm dev
```

## İlk çalıştırma

Modeli yüklemek için belgedeki örnek:

```python
import torch
from transformers import AutoModel, AutoProcessor

model_path = "openbmb/MiniCPM-o-5_5"

model = AutoModel.from_pretrained(model_path, trust_remote_code=True, attn_implementation="sdpa", dtype=torch.bfloat16, init_vision=True, init_audio=True, init_tts=True)
model.eval().cuda()
```

Konuşma örnekleri aynı belgenin "Interaction modes" bölümünde.

Masaüstü uygulamasını kaynaktan başlattıysan http://localhost:46173 adresini aç. Settings → Models & endpoints bölümünde ses modelini ve görev modelini tanımla, başlangıç sayfasında mikrofona bas ve izin ver.

## Sık takılınan yerler

- Model bilgisayarı baştan sona tek başına kullanamıyor; README bunun için CPM-o Desktop'ta bir arka plan modeliyle eşleştirmeyi söylüyor.
- `trust_remote_code=True`, model deposundaki kodu bilgisayarında çalıştırır; modeli yalnız resmî adresten indir.
- Masaüstü uygulamasında ses, seçtiğin uca gider. Yerel model kurmadıysan konuşman o hizmete ulaşır.

## Bağlantılar

- Repo: https://github.com/OpenBMB/MiniCPM-o
- Transformers belgesi: https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/minicpm_o5dot5/transformers.md
- Model ağırlıkları: https://huggingface.co/openbmb/MiniCPM-o-5_5
- Masaüstü uygulaması: https://github.com/OpenBMB/CPM-o-Desktop
- Issues: https://github.com/OpenBMB/MiniCPM-o/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-3 bölümü](../bolumler/2026-W53-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=CVk_HqmWe7o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
