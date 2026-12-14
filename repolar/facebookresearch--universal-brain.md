---
repo: facebookresearch/universal-brain
url: https://github.com/facebookresearch/universal-brain
lisans: MIT
surum: v0.1.1 (2026-12-09)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-13-8
ozet: EEG, MEG, beyin içi EEG, fMRI ve fNIRS kayıtlarını tek modelle okuyup vektöre çeviren Meta araştırma ekibinin temel modeli.
---

# Universal Brain Model — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Universal Brain Model, insan beyni kayıtları için tek bir temel model: EEG, MEG, beyin içi EEG (iEEG), fMRI ve fNIRS kayıtları token'lara bölünüp aynı modele okutulur, her cihaz kendi giriş katmanından geçer. README'ye göre 113 bin saatlik kayıtla ön eğitildi ve NeuralBench'in 74 görevine uyarlandı. Kodun lisansı MIT; README rozetlerinde ayrıca CC BY-NC 4.0 görünüyor, model ağırlıklarını kullanmadan önce lisans dosyasına bak.

## Gereksinimler

- Python 3.12 ya da üstü.
- Kurulum neuroai paketlerini (0.5.0) da kurar; ağırlıklar ilk kullanımda Hugging Face Hub'dan oturum açmadan iner.
- Eğitim defterleri (notebook) README'ye göre CPU'da birkaç dakikada çalışır; veri setleri 33 MB ile 1,6 GB arası.

## Kurulum

```bash
pip install universal-brain
```

Kodu değiştirmek için bir klonda `pip install -e ".[dev]"`, sonra `pytest universal_brain`.

## İlk çalıştırma

README'deki örnek, MNE'nin örnek MEG dosyasından üç 8 saniyelik pencereyi vektöre çevirir:

```python
import mne
import torch

from universal_brain import load_encoder, load_processor

path = mne.datasets.sample.data_path() / "MEG" / "sample" / "sample_audvis_raw.fif"
processor = load_processor("base", device="eeg")
encoder = load_encoder("base", device="eeg")

inputs = processor(path, starts=[0, 8, 16], duration=8)  # three 8-s windows
with torch.no_grad():
    tokens = encoder(**inputs)  # (3 windows, 60 channels x 16 patches, 768)
embedding = tokens.mean(dim=1)  # one vector per window, e.g. for a linear probe
```

`device` için `"eeg"`, `"meg"`, `"ieeg"`, `"fnirs"` ya da `"fmri"`; model boyutu için `"xtiny"`, `"tiny"`, `"small"` ya da `"base"`. Hazır örnekler için `tutorials/` klasöründeki defterler (Colab bağlantılarıyla).

## Sık takılınan yerler

- README notu: yayımlanan v0.1 ağırlıkları ön eğitim çalışmalarının bir alt kümesiyle eğitildi; güncel ağırlıklar ve büyük model "yakında".

## Bağlantılar

- Repo: https://github.com/facebookresearch/universal-brain
- Makale: https://github.com/facebookresearch/universal-brain/blob/main/paper/universalbrainmodel.pdf
- Demo: https://aidemos.atmeta.com/universal-brain/
- Ağırlıklar: https://huggingface.co/facebook/universal-brain-base
- NeuralBench: https://github.com/facebookresearch/neuroai/tree/main/neuralbench-repo
- Issues: https://github.com/facebookresearch/universal-brain/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-13-8 videosu için hazırlandı: https://www.youtube.com/shorts/HMAnN6qktIQ. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
