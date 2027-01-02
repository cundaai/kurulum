---
repo: huggingface/speech-to-speech
url: https://github.com/huggingface/speech-to-speech
lisans: Apache-2.0
surum: v1.1.0 (2026-10-24)
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2027-01-01-10
ozet: Açık modellerle kendi bilgisayarında çalışan sesli yapay zekâ asistanı kuran araç.
---

# speech-to-speech — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Speech To Speech, konuşmanı yazıya çevirir, bir dil modeliyle cevap üretir ve cevabı seslendirir; hepsi kendi bilgisayarında çalışır. Varsayılan sıra Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS ve her parça değiştirilebilir. Sunucusu OpenAI Realtime protokolünü konuşur, yani o API için yazılmış uygulamalar kendi makinene yönlendirilebilir. Lisansı Apache-2.0.

## Gereksinimler

- CPython 3.11–3.14 (README 3.11'i öneriyor)
- Apple Silicon Mac: 16 GB birleşik bellek
- Linux ya da Windows'ta NVIDIA ekran kartı: 24 GB VRAM
- Öbür bilgisayarlarda işlemciyle çalışır, cevaplar yavaştır
- Ubuntu'da önce ses kütüphaneleri: `sudo apt-get install libportaudio2 libsndfile1`

Otomatik testler Linux ve Apple Silicon macOS'u kapsıyor; Windows bu testlerin dışında.

## Kurulum

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install speech-to-speech
```

Windows'ta ortamı `.venv\Scripts\Activate.ps1` ile etkinleştir.

## İlk çalıştırma

```bash
speech-to-speech local
```

İlk açılışta modeller iner, birkaç dakika sürer. `Ready — start speaking.` yazınca konuş ve dur; asistan hoparlörden cevap verir. `Ctrl+C` ile durdurursun. İlk çalıştırmadan sonra internetsiz de çalışır.

Yalnız sunucuyu açmak:

```bash
speech-to-speech serve
```

Sunucu `ws://127.0.0.1:8765/v1/realtime` adresini dinler. Hazır ses istemcisiyle bağlanmak:

```bash
speech-to-speech talk --url ws://127.0.0.1:8765/v1/realtime
```

## Sık takılınan yerler

- Hoparlör kullanırken asistan kendi sesini duyuyorsa `--echo-cancellation` ekle; kulaklıkta gerekmez.
- Sorun ararken ayrıntılı çıktı: `speech-to-speech local --verbose`.
- Linux'ta varsayılan Qwen3-TTS paketi CUDA 12.8 ve Ubuntu 24.04 içindir; başka sürümlerde README'nin "CUDA Note for Qwen3-TTS" bölümüne bak.
- Python 3.15 henüz desteklenmiyor.

## Bağlantılar

- Repo: https://github.com/huggingface/speech-to-speech
- Yapılandırma: https://github.com/huggingface/speech-to-speech/blob/main/docs/configuration.md
- Yankı engelleme: https://github.com/huggingface/speech-to-speech/blob/main/docs/echo-cancellation.md
- PyPI: https://pypi.org/project/speech-to-speech/
- Issues: https://github.com/huggingface/speech-to-speech/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-01-10 videosu için hazırlandı: https://www.youtube.com/shorts/KY2iKLbvgEg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
