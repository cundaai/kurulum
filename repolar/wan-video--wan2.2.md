---
repo: Wan-Video/Wan2.2
url: https://github.com/Wan-Video/Wan2.2
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-09-21
dogrulama: denenmedi
bolum: 2026-W50
ozet: Metinden, görselden ve sesten video üreten açık ağırlıklı Wan2.2 video modellerinin çıkarım kodu; büyük GPU ister.
---

# Wan2.2 — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Eylül 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Wan2.2, Wan ekibinin açık ağırlıklı video üretim modelleridir; bu repo modelleri kendi bilgisayarında çalıştırmak için çıkarım (inference) kodunu verir. Modeller:

- **T2V-A14B:** metinden video (480P ve 720P).
- **I2V-A14B:** görselden video (480P ve 720P).
- **TI2V-5B:** metinden ve görselden video, 720P ve 24 fps; README'ye göre RTX 4090 gibi tüketici kartlarında çalışabilen hızlı model.
- **S2V-14B:** sesten video.
- **Animate-14B:** karakter animasyonu ve karakter değiştirme.

A14B modelleri Mixture-of-Experts (MoE) yapısındadır: iki uzman toplam 27B parametre taşır, adım başına 14B'si çalışır. Modeller ComfyUI ve Diffusers'a da eklenmiştir. Model lisansı Apache 2.0; README üretilen içerik üzerinde hak iddia etmediklerini, kullanımın sorumluluğunun kullanıcıda olduğunu yazıyor.

## Gereksinimler

- NVIDIA GPU ve README'deki bellek sınırları:
  - T2V-A14B ve I2V-A14B, tek GPU: **en az 80 GB VRAM**.
  - TI2V-5B, tek GPU: **en az 24 GB VRAM** (örneğin RTX 4090).
  - Daha hızlı çalıştırma için 8 GPU'lu (FSDP + DeepSpeed Ulysses) örnekler de var.
- Python ve PyTorch `torch >= 2.4.0`; bağımlılıklar arasında `flash_attn` var.
- Model ağırlıkları için Hugging Face ya da ModelScope'tan indirme ve yeterli disk alanı (README model boyutlarını yazmıyor).
- İsteğe bağlı: prompt genişletme için Dashscope API anahtarı ya da yerelde çalışan bir Qwen modeli; sesten videoda konuşma sentezi için CosyVoice.
- GPU'n yoksa README, modelleri wan.video sitesinde, Hugging Face Space'te ve ModelScope Studio'da denemeyi gösteriyor.

## Kurulum

Repoyu klonla:

```sh
git clone https://github.com/Wan-Video/Wan2.2.git
cd Wan2.2
```

Bağımlılıkları kur (README'nin notu: `flash_attn` kurulumu başarısız olursa önce öbür paketleri kur, `flash_attn`'ı en sona bırak):

```sh
# Ensure torch >= 2.4.0
# If the installation of `flash_attn` fails, try installing the other packages first and install `flash_attn` last
pip install -r requirements.txt
# If you want to use CosyVoice to synthesize speech for Speech-to-Video Generation, please install requirements_s2v.txt additionally
pip install -r requirements_s2v.txt
```

Modeli indir. README'nin örneği T2V-A14B için; başka model için adı değiştir (örneğin `Wan-AI/Wan2.2-TI2V-5B`):

```sh
pip install "huggingface_hub[cli]"
huggingface-cli download Wan-AI/Wan2.2-T2V-A14B --local-dir ./Wan2.2-T2V-A14B
```

ModelScope ile:

```sh
pip install modelscope
modelscope download Wan-AI/Wan2.2-T2V-A14B --local_dir ./Wan2.2-T2V-A14B
```

## İlk çalıştırma

24 GB'lık bir kartta denenebilecek en hafif örnek, TI2V-5B ile metinden video (720P için boyut `1280*704`). Önce `Wan-AI/Wan2.2-TI2V-5B` modelini `./Wan2.2-TI2V-5B` klasörüne indir, sonra:

```sh
python generate.py --task ti2v-5B --size 1280*704 --ckpt_dir ./Wan2.2-TI2V-5B --offload_model True --convert_model_dtype --t5_cpu --prompt "Two anthropomorphic cats in comfy boxing gear and bright gloves fight intensely on a spotlighted stage"
```

`--image examples/i2v_input.JPG` eklersen aynı model görselden video üretir. README'ye göre TI2V-5B, 5 saniyelik 720P videoyu tek bir tüketici GPU'sunda 9 dakikadan kısa sürede üretir.

80 GB'lık kartta T2V-A14B ile metinden video:

```sh
python generate.py  --task t2v-A14B --size 1280*720 --ckpt_dir ./Wan2.2-T2V-A14B --offload_model True --convert_model_dtype --prompt "Two anthropomorphic cats in comfy boxing gear and bright gloves fight intensely on a spotlighted stage."
```

Prompt genişletme videoyu ayrıntılandırır; README bunu öneriyor. Yerel Qwen modeliyle (8 GPU'lu örnek):

```sh
torchrun --nproc_per_node=8 generate.py  --task t2v-A14B --size 1280*720 --ckpt_dir ./Wan2.2-T2V-A14B --dit_fsdp --t5_fsdp --ulysses_size 8 --prompt "Two anthropomorphic cats in comfy boxing gear and bright gloves fight intensely on a spotlighted stage" --use_prompt_extend --prompt_extend_method 'local_qwen' --prompt_extend_target_lang 'zh'
```

Dashscope ile genişletmek için `--prompt_extend_method 'dashscope'` kullanılır ve anahtar `DASH_API_KEY` ortam değişkenine verilir (`DASH_API_KEY=<API_ANAHTARI>`); Alibaba Cloud'un uluslararası sitesindeysen `DASH_API_URL` değişkeni de `https://dashscope-intl.aliyuncs.com/api/v1` olmalı. Sesten video ve Wan-Animate adımları README'nin ilgili bölümlerinde.

## Sık takılınan yerler

- Bellek yetmezse (OOM) README `--offload_model True`, `--convert_model_dtype` ve `--t5_cpu` seçeneklerini öneriyor. 80 GB'lık kartta TI2V-5B için bu üç seçenek kaldırılırsa çalışma hızlanır.
- `flash_attn` kurulumu sık başarısız olur; README öbür paketleri önce, `flash_attn`'ı en son kurmayı söylüyor.
- TI2V-5B'nin 720P boyutu `1280*720` değil `1280*704` (ya da `704*1280`).
- Görselden videoda `--size` videonun alanını belirler; en-boy oranı girilen görselden gelir.

## Bağlantılar

- Repo: https://github.com/Wan-Video/Wan2.2
- Site ve çevrimiçi deneme: https://wan.video
- Modeller: https://huggingface.co/Wan-AI/ · https://modelscope.cn/organization/Wan-AI
- Makale: https://arxiv.org/abs/2503.20314
- ComfyUI rehberi: https://docs.comfy.org/tutorials/video/wan/wan2_2
- Issues: https://github.com/Wan-Video/Wan2.2/issues · Discord: https://discord.gg/AKNgpMK4Yj
- Video: Haftanın Popüler Repoları, 7–13 Aralık 2026 Pazartesi bölümü (listenin 9. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50 bölümü](../bolumler/2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=uBaBwABImDU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
