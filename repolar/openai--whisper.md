---
repo: openai/whisper
url: https://github.com/openai/whisper
lisans: MIT
surum: v20250625 (2025-06-26)
readme_tarihi: 2025-06-26
dogrulama: denenmedi
bolum: 2026-W53-2
ozet: Ses kayıtlarını kendi bilgisayarında yazıya döken, çok dilli açık kaynak konuşma tanıma modeli.
---

# Whisper — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Haziran 2025 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Whisper, OpenAI'ın genel amaçlı konuşma tanıma modeli. Ses dosyasındaki konuşmayı yazıya döküyor, konuşulan dili tanıyor ve başka dildeki konuşmayı İngilizceye çevirebiliyor. Model kendi bilgisayarında çalışıyor. Altı boyutu var; küçük modeller hızlı, büyükler daha doğru. Lisansı MIT.

## Gereksinimler

- Python 3.8–3.11 ve güncel bir PyTorch sürümü (README'nin verdiği aralık).
- Sistemde kurulu `ffmpeg`.
- Ekran kartı belleği için README'nin yaklaşık değerleri: `tiny` ve `base` 1 GB, `small` 2 GB, `medium` 5 GB, `turbo` 6 GB, `large` 10 GB.
- Platformuna uygun hazır `tiktoken` paketi yoksa Rust da gerekebilir.

## Kurulum

Whisper'ı kur ya da güncelle:

```bash
pip install -U openai-whisper
```

`ffmpeg`'i kur (sistemine uyan satırı çalıştır):

```bash
# on Ubuntu or Debian
sudo apt update && sudo apt install ffmpeg

# on Arch Linux
sudo pacman -S ffmpeg

# on MacOS using Homebrew (https://brew.sh/)
brew install ffmpeg

# on Windows using Chocolatey (https://chocolatey.org/)
choco install ffmpeg

# on Windows using Scoop (https://scoop.sh/)
scoop install ffmpeg
```

## İlk çalıştırma

Ses dosyalarını `turbo` modeliyle yazıya dök:

```bash
whisper audio.flac audio.mp3 audio.wav --model turbo
```

İngilizce dışındaki bir kayıtta dili belirtebilirsin. README'nin örneği Japonca; Türkçe kayıtta dil adını `Turkish` yap:

```bash
whisper japanese.wav --language Japanese
```

Konuşmayı İngilizceye çevirmek için:

```bash
whisper japanese.wav --model medium --language Japanese --task translate
```

Python içinden:

```python
import whisper

model = whisper.load_model("turbo")
result = model.transcribe("audio.mp3")
print(result["text"])
```

Bütün seçenekler için `whisper --help`.

## Sık takılınan yerler

- `turbo` modeli çeviri için eğitilmedi; `--task translate` versen de özgün dilde yazar. Çeviri için `medium` ya da `large` kullan.
- Kurulum `No module named 'setuptools_rust'` hatası verirse:

```bash
pip install setuptools-rust
```

- Doğruluk dilden dile çok değişiyor. README'de dillere göre hata oranlarını gösteren bir grafik var.

## Bağlantılar

- Repo: https://github.com/openai/whisper
- Tanıtım yazısı: https://openai.com/blog/whisper
- Model kartı: https://github.com/openai/whisper/blob/main/model-card.md
- Desteklenen diller: https://github.com/openai/whisper/blob/main/whisper/tokenizer.py
- Kullanım örnekleri: https://github.com/openai/whisper/discussions/categories/show-and-tell

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-2 bölümü](../bolumler/2026-W53-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Yn4V899kyTY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
