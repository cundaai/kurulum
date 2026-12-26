---
repo: vllm-project/vllm
url: https://github.com/vllm-project/vllm
lisans: Apache-2.0
surum: v0.35.0 (2026-12-08)
readme_tarihi: 2026-11-06
dogrulama: denenmedi
bolum: 2026-W52-3
ozet: Açık dil modellerini kendi sunucunda, aynı anda çok sayıda isteğe hızlı yanıt verecek biçimde çalıştıran kütüphane ve API sunucusu.
---

# vLLM — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README kurulum komutunu veriyor; ortam hazırlığı ve ilk örnek reponun belgelerindeki Quickstart sayfasından (25 Aralık 2026'da okundu).

## Ne işe yarar

vLLM, dil modellerini çalıştırıp sunmak için bir kütüphane. Aynı anda gelen istekleri sürekli gruplayarak ve modelin belleğini PagedAttention yöntemiyle yöneterek ekran kartından daha çok iş çıkarmayı hedefliyor. Hugging Face'teki 200'den fazla model mimarisini destekliyor; Llama, Qwen, Gemma ve DeepSeek-V3 bunlardan. OpenAI uyumlu bir API sunucusu olarak çalışıyor; OpenAI API'ı kullanan uygulaman kendi sunucuna bağlanabiliyor. UC Berkeley'deki Sky Computing Lab'de başlamış. Lisansı Apache-2.0.

## Gereksinimler

- Linux ve Python 3.11–3.14 (Quickstart sayfası).
- Bir hızlandırıcı: NVIDIA, AMD ya da Intel GPU; Google TPU ve başkaları eklentiyle. README x86, ARM ve PowerPC işlemcileri de sayıyor.
- Apple Silicon Mac'te ayrı bir proje olan vLLM-Metal kullanılıyor.
- Modelin sığacağı kadar ekran kartı belleği ve disk alanı.

## Kurulum

README'deki kısa yol:

```bash
uv pip install vllm
vllm download-kernels  # precompiled kernels for faster startup
```

NVIDIA GPU için Quickstart sayfasındaki ayrı ortamlı kurulum:

```bash
uv venv --python 3.14 --seed
source .venv/bin/activate
uv pip install vllm --torch-backend=auto
vllm download-kernels
```

AMD, Intel, TPU ve öbür donanımların komutları aynı sayfada ayrı sekmelerde.

## İlk çalıştırma

1. Küçük bir modelle sunucuyu başlat (model ilk seferde Hugging Face'ten iner):

```bash
vllm serve Qwen/Qwen2.5-1.5B-Instruct
```

2. Sunucu `http://localhost:8000` adresinde açılır. Modeli listele:

```bash
curl http://localhost:8000/v1/models
```

3. Bir soru gönder:

```bash
curl http://localhost:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "Qwen/Qwen2.5-1.5B-Instruct",
        "messages": [
            {"role": "system", "content": "You are a helpful assistant."},
            {"role": "user", "content": "Who won the world series in 2020?"}
        ]
    }'
```

## Sık takılınan yerler

- `vllm download-kernels` adımını atlarsan çekirdekler açılışta indirilip derlenir; bu, yeni GPU'larda birkaç dakika ekleyebilir (Quickstart sayfası).
- Sunucu aynı anda tek bir model barındırır (Quickstart sayfası).
- Sunucu varsayılan hâliyle anahtar sormaz. Ağa açacaksan `--api-key` ya da `VLLM_API_KEY` ile bir anahtar belirle.

## Bağlantılar

- Repo: https://github.com/vllm-project/vllm
- Belgeler: https://docs.vllm.ai/en/latest/ · Quickstart: https://docs.vllm.ai/en/latest/getting_started/quickstart.html
- Desteklenen modeller: https://docs.vllm.ai/en/latest/models/supported_models.html
- Sürümler: https://github.com/vllm-project/vllm/releases (son sürüm v0.35.0, 8 Aralık 2026)
- Issues: https://github.com/vllm-project/vllm/issues
- Video: Haftanın Popüler Repoları, 23–25 Aralık 2026 bölümü (listenin 4. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-3 bölümü](../bolumler/2026-W52-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=fX9iKjDZyYU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
