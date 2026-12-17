---
repo: shiyu-coder/Kronos
url: https://github.com/shiyu-coder/Kronos
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2025-12-20
dogrulama: denenmedi
bolum: 2026-W51-2
ozet: Borsa mum grafiklerini (K-line) bir dil gibi öğrenen, 45'ten fazla borsanın verisiyle eğitilmiş açık kaynak finans temel modeli ve tahmin araçları.
---

# Kronos — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Aralık 2025 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Kronos, finans piyasalarının mum grafiklerine (K-line; açılış, en yüksek, en düşük, kapanış, hacim) özel eğitilmiş, decoder-only yapıda bir temel model ailesidir. README'ye göre 45'ten fazla küresel borsanın verisiyle eğitilmiş ilk açık kaynak model; çalışması AAAI 2026'ya kabul edilmiş. İki aşamalı çalışır: özel bir tokenizer sürekli fiyat verisini token'lara çevirir, ardından büyük bir Transformer bu token'lar üzerinde eğitilir. Modeller Hugging Face'te; `KronosPredictor` sınıfı ham veriden tahmine kadar olan adımları üstlenir. Lisansı MIT.

Bu bir araştırma modelidir, yatırım tavsiyesi değildir. README'deki ince ayar örneği de "üretime hazır bir alım satım sistemi değil, gösterim" diye uyarıyor.

## Gereksinimler

- Python 3.10+.
- Kendi verin: `open`, `high`, `low`, `close` sütunlu bir pandas DataFrame (`volume` ve `amount` isteğe bağlı) ve zaman damgaları.
- İnce ayar için `pyqlib`, Qlib verisi ve birden çok GPU (`torchrun`).

## Kurulum

Repoyu klonla, sonra README'deki komutla bağımlılıkları kur:

```shell
pip install -r requirements.txt
```

## İlk çalıştırma

README'deki adımlar: önce modeli ve tokenizer'ı Hugging Face'ten yükle.

```python
from model import Kronos, KronosTokenizer, KronosPredictor

# Load from Hugging Face Hub
tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
model = Kronos.from_pretrained("NeoQuasar/Kronos-small")
```

Tahminciyi oluştur:

```python
# Initialize the predictor
predictor = KronosPredictor(model, tokenizer, max_context=512)
```

Sonra veriyi hazırlayıp `predictor.predict(...)` ile tahmin üret (`df`, `x_timestamp`, `y_timestamp`, `pred_len`, ayrıca `T`, `top_p`, `sample_count`). Çalışan tam örnek repoda: `examples/prediction_example.py` (gerçek veriyle tahmini karşılaştıran bir grafik çizer). Hacim verisi olmadan: `examples/prediction_wo_vol_example.py`.

## Sık takılınan yerler

- `Kronos-small` ve `Kronos-base` için `max_context` 512'dir; README girdi uzunluğunun (`lookback`) bunu aşmamasını öneriyor, uzun girdi kendiliğinden kesilir.
- Toplu tahminde (`predict_batch`) bütün serilerin geçmiş ve tahmin uzunluğu aynı olmalı.
- README, `finetune/` klasöründeki kod yorumlarının çoğunun bir yapay zekâ asistanıyla yazıldığını ve hata içerebileceğini söylüyor; esas olan koddur.

## Bağlantılar

- Repo: https://github.com/shiyu-coder/Kronos
- Modeller: Hugging Face üzerinde NeoQuasar hesabı (README'deki Model Zoo tablosu)
- Canlı demo: README'deki "Live Demo" bağlantısı (BTC/USDT için 24 saatlik tahmin)
- Issues: https://github.com/shiyu-coder/Kronos/issues
- Lisans: MIT

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-2 bölümü](../bolumler/2026-W51-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=e1xgP7voLEc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
