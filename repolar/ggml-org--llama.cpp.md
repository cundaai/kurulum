---
repo: ggml-org/llama.cpp
url: https://github.com/ggml-org/llama.cpp
lisans: MIT
surum: v1.1.1 (2026-12-04)
readme_tarihi: 2026-11-19
dogrulama: denenmedi
bolum: trend-short/t2026-12-06-10
ozet: LLM'leri az kurulumla, geniş bir donanım yelpazesinde yerelde ya da bulutta çalıştıran C/C++ inference motoru; komut satırı ve OpenAI uyumlu server içerir.
---

# llama.cpp — kurulum ve ilk örnek

> **Bu belge, README'nin 19 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

llama.cpp, LLM'leri (ve görsel destekli MLLM'leri) C/C++ ile çalıştıran bir inference motoru. README'ye göre ana hedefi, az kurulumla ve geniş bir donanım yelpazesinde, yerelde ve bulutta en iyi performansla çalışmak. ggml kütüphanesi üzerine kurulu. Kurulumdan sonra `llama cli` ile modeli doğrudan Hugging Face'ten indirip terminalde çalıştırabiliyor, `llama serve` ile OpenAI uyumlu bir API server başlatabiliyorsun; yerleşik sohbet uygulaması Llama Chat bu server'a bağlanıyor. Lisansı MIT.

## Gereksinimler

- Windows, macOS ya da Linux; kurulum script'i için `curl` (macOS/Linux) ya da PowerShell (Windows).
- Docker ile çalıştıracaksan Docker.
- Kaynaktan derleyeceksen reponun derleme rehberindeki araçlar (`docs/build.md`).
- Modeli indirmek için internet bağlantısı ve modele yetecek bellek.

## Kurulum

Script ile (README "Quick start"):

```bash
# curl
curl -LsSf https://llama.app/install.sh | sh

# powershell
irm https://llama.app/install.ps1 | iex
```

Öbür yollar (README):

- https://llama.app adresine gidip talimatları izlemek.
- Docker ile çalıştırmak: `docs/docker.md`.
- Hazır binary'leri releases sayfasından indirmek: https://github.com/ggml-org/llama.cpp/releases
- Repoyu klonlayıp kaynaktan derlemek: `docs/build.md`.

## İlk çalıştırma

README'nin kurulum sonrası örnekleri:

```sh
# Download and run a model directly from Hugging Face
llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF

# Launch OpenAI-compatible API server
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

İlk komut modeli indirip terminalde sohbet açar; ikincisi aynı modeli OpenAI uyumlu bir API olarak sunar ve Llama Chat ya da başka bir istemci bu server'a bağlanabilir.

## Bağlantılar

- Repo: https://github.com/ggml-org/llama.cpp
- Site: https://llama.app
- Sürümler: https://github.com/ggml-org/llama.cpp/releases (son sürüm v1.1.1, 4 Aralık 2026)
- Belgeler: derleme `docs/build.md`, Docker `docs/docker.md`
- Issues: https://github.com/ggml-org/llama.cpp/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-06-10 videosu için hazırlandı: https://www.youtube.com/shorts/BDsGHIDMNTU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
