---
repo: jesdga95/basalt
url: https://github.com/jesdga95/basalt
lisans: MIT
surum: v0.7.1 (2026-12-06)
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: trend-short/t2026-12-07-6
ozet: Büyük dil modellerini NVIDIA Blackwell GPU'lu bilgisayarda yerel çalıştıran, OpenAI ve Anthropic API'leriyle konuşan açık kaynak inference engine.
---

# basalt — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Basalt, büyük dil modellerini kendi bilgisayarında çalıştıran bir inference engine. README'deki model listesi: Qwen3.8-Flash-Next, DeepSeek-V4.1-Flash, Qwen3.8-27B, Qwen4-35B-A3B, Qwen3.6-35B-A3B, Hy4-flash, Inkling 2 Mini, ERNIE-5.5-Flash, Gemma 4 ve GLM-5.3-Flash. NVIDIA Blackwell GPU'lar için hazırlanmış: modelin VRAM'e sığmayan kısmını (mixture-of-experts modellerde expert'leri) sistem RAM'inde tutar, istersen birden fazla GPU kullanır. Çalıştırdığın sunucu OpenAI ve Anthropic API'lerini konuşur; yani bu API'lerle çalışan araçları yerel modele bağlayabilirsin. Lisansı MIT.

## Gereksinimler

README'ye göre şunlardan biri:

- Linux x86-64 (AVX2 destekli) ya da Windows 10 1903+ x64, üstünde NVIDIA Blackwell GPU (compute capability 12.0).
- DGX Spark ya da başka bir GB10 makinesi: Linux Arm64, tümleşik Blackwell GPU (12.1).
- RTX Spark dizüstü: Windows on Arm, N1X'in tümleşik Blackwell GPU'su (12.1); bu durumda kaynaktan derlenir.

Ayrıca:

- CUDA 13.
- CMake 3.24+, GCC 13+ (Linux), Python 3.12+.
- VRAM'e sığmayan expert'ler için yeterli sistem RAM'i.
- Hazır Linux arşivleri glibc 2.38 ve `GLIBCXX_3.4.32` içeren libstdc++ (GCC 13'ünkü) ister; bu yüzden Ubuntu 22.04'te (glibc 2.35) çalışmaz. Orada kaynaktan derle ya da container image'ı kullan.
- Modeli indirmek için `hf` komutu (Hugging Face CLI). README bu aracın nasıl kurulacağını ayrıca yazmıyor.

Blackwell olmayan bir NVIDIA kartı, AMD ya da Apple Silicon README'de desteklenen donanım olarak geçmiyor.

## Kurulum

İki yol var:

**Hazır arşiv:** Her sürümün sayfasında Linux (x64 ve Arm64) ve Windows için hazır arşivler var: https://github.com/jesdga95/basalt/releases. Neye ihtiyaç duydukları `docs/platforms.md` belgesinde.

**Kaynaktan derleme** (README'deki komutlar):

```sh
git clone https://github.com/jesdga95/basalt && cd basalt
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=all
cmake --build build -j                  # bin/basalt, bin/basalt-bench, bin/basalt-probe, bin/basalt-vision
                                        # Windows: add -G Ninja to the first line, from an x64 VS 2022 prompt ([platforms](docs/platforms.md#building-on-windows))
                                        # -DBASALT_MODELS is required: all, or the ids of the models you want, such as -DBASALT_MODELS=qwen4exp ([building](docs/building.md#building-only-some-models))
pip install -r requirements.txt
hf download jesdga/Qwen3.8-Flash-Next-Basalt Qwen3.8-FN-NVFP4-DQ6_K.basalt --local-dir models
```

Açıklamalar:

- `-DBASALT_MODELS` zorunlu: `all` ya da yalnız istediğin modellerin kimlikleri (örneğin `-DBASALT_MODELS=qwen4exp`). Yalnız bazı modelleri derlemek `docs/building.md` belgesinde.
- Windows'ta ilk `cmake` satırına `-G Ninja` eklenir ve komutlar x64 VS 2022 komut isteminden çalıştırılır (`docs/platforms.md`).
- Derleme `bin/basalt`, `bin/basalt-bench`, `bin/basalt-probe` ve `bin/basalt-vision` dosyalarını üretir.
- Son satır örnek modeli (Qwen3.8-Flash-Next, `.basalt` biçiminde) `models` klasörüne indirir.

## İlk çalıştırma

1. Ayarları `basalt_config.json` dosyasına yaz. README'nin örneği:

```json
{
  "version": 2,
  "models": [{ "model": "models/Qwen3.8-FN-NVFP4-DQ6_K.basalt", "gpu": "0,1", "gpu-mode": "peer", "kv": "int8" }],
  "engine": { "resident-experts": true },
  "server": { "port": 8080 }
}
```

   Bu örnek iki GPU (`"gpu": "0,1"`) kullanıyor. Tek GPU'n varsa ya da başka bir model çalıştıracaksan ayarları `docs/configuration/index.md` ve `docs/configuration/examples.md` belgelerine göre değiştir; README tek GPU için ayrı bir örnek vermiyor.

2. Sunucuyu başlat:

```sh
bin/basalt serve --config basalt_config.json
```

3. Sunucu 127.0.0.1 adresinde, yukarıdaki ayarla 8080 portunda dinler. OpenAI ya da Anthropic API'siyle çalışan bir aracı bu adrese yönlendirebilirsin. README bir istek örneği (örneğin `curl` komutu) vermiyor; uç noktaların ayrıntısı için configuration belgelerine bak.

## Sık takılınan yerler

- Ubuntu 22.04'te hazır Linux arşivi çalışmaz (glibc 2.35, arşiv 2.38 ister). Kaynaktan derle ya da container image'ı kullan (README, `docs/platforms.md#release-archives`).
- `cmake` aşamasında `-DBASALT_MODELS` vermeyi unutma; README bunun zorunlu olduğunu yazıyor.
- Model VRAM'e sığmazsa expert'ler sistem RAM'ine taşınır; README "enough system RAM" diyor, bu yüzden RAM'i modelin boyutuna göre planla.

## Bağlantılar

- Repo: https://github.com/jesdga95/basalt
- Site: https://basalt.jgulfo.com
- Sürümler ve hazır arşivler: https://github.com/jesdga95/basalt/releases (son sürüm v0.7.1, 6 Aralık 2026)
- Belgeler: docs/platforms.md (platformlar, Windows derlemesi, hazır arşivler), docs/arm64.md (DGX Spark, Windows on Arm), docs/building.md, docs/configuration/index.md (bütün ayarlar), docs/configuration/examples.md (örnek ayarlar)
- Örnek model: https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt
- Issues: https://github.com/jesdga95/basalt/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-07-6 videosu için hazırlandı: https://www.youtube.com/shorts/NWvuS-06EX8. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
