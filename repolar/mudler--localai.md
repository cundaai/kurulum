---
repo: mudler/LocalAI
url: https://github.com/mudler/LocalAI
lisans: MIT
surum: v5.3.0 (2026-12-18)
readme_tarihi: 2026-12-19
dogrulama: denenmedi
bolum: 2026-W51
ozet: Sohbet, görsel, ses ve video için açık modelleri kendi bilgisayarında ya da sunucunda, OpenAI ve Anthropic biçiminde bir API ve web arayüzüyle çalıştıran, GPU zorunlu olmayan açık kaynak yapay zekâ sunucusu.
---

# LocalAI — kurulum ve ilk örnek

> **Bu belge, README'nin 19 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

LocalAI, açık modelleri kendi makinelerinde çalıştırır: sohbet, görme, konuşmadan yazıya, yazıdan konuşmaya, görsel, video, müzik, embedding ve reranking. API'si OpenAI ve Anthropic biçimini konuşur, yani o API'leri kullanan uygulamalar adresi değiştirerek LocalAI'ye bağlanabilir. Üstünde sohbetler, araç kullanan kayıtlı agent'lar, MCP sunucuları, dosyalar, bilgi koleksiyonları ve skill'ler, takım için kullanıcılar, roller ve kotalar var. Dizüstü bilgisayarda, sunucuda, container'da ya da Kubernetes'te çalışır; dağıtık kipte modelleri birden çok makineye yayar. GPU gerekmez ama hızlandırır (NVIDIA, AMD, Intel, Apple Silicon, Vulkan, Jetson). 80'den fazla backend var; her backend yalnız bir model ona ihtiyaç duyunca indirilir. Sunucu, modeller ve dosyalar kendi makinelerinde kalır. Lisansı MIT.

## Gereksinimler

- Betik kurulumu için Linux ya da Apple Silicon Mac.
- Container için Docker ve Docker Compose (GPU imajları için ilgili sürücüler).
- Masaüstü uygulaması için macOS (Apple Silicon) ya da Linux; Windows sürümü deneysel.
- Model için disk alanı: README'nin örnek küçük Gemma 4 modeli 4,3 GB indirir.

## Kurulum

Betik (Linux ve Apple Silicon Mac; sürüm dosyasını indirir ve sağlama toplamlarıyla denetler, programı kurar ama başlatmaz):

```bash
curl -sSL https://localai.io/install.sh | sh
local-ai
# open http://localhost:8080 and install a model from there
```

Container (Docker Compose; modeller, backend'ler, ayarlar ve veriler adlı birimlerde tutulur):

```bash
curl -fsSL https://localai.io/install/docker-compose.yaml -o docker-compose.yaml
docker compose up -d
```

Masaüstü uygulaması: sunucuyu kurar, günceller, başlatıp durdurur ve web arayüzünü kendi penceresinde gösterir. İndirme: https://github.com/mudler/LocalAI/releases/latest (macOS DMG, Linux AppImage, deneysel Windows kurucusu).

GPU imajları için README'nin `docker run` örnekleri, örneğin NVIDIA CUDA 13:

```bash
docker run -ti --name local-ai -p 8080:8080 --gpus all localai/localai:latest-gpu-nvidia-cuda-13
```

AMD (ROCm), Intel (oneAPI), Vulkan ve Jetson etiketleri README'nin "GPU images" bölümünde. LocalAI GPU'yu tanır ve uygun backend'i indirir.

## İlk çalıştırma

1. http://localhost:8080 adresini aç ve web arayüzünden bir model kur, ya da komut satırından bir model yükle:

```bash
# From the model gallery (list it with `local-ai models list` or on the Models page of the web UI)
local-ai run gemma-4-e2b-it-qat-q4_0
# From Hugging Face
local-ai run huggingface://TheBloke/phi-2-GGUF/phi-2.Q8_0.gguf
# From the Ollama OCI registry
local-ai run ollama://gemma:2b
```

2. Çalışan sunucuyla terminalden konuşmak için başka bir kabukta yerleşik agent'ı başlat; durumu değiştiren her işi senin onayına sunar:

```bash
local-ai chat --model gemma-4-e2b-it-qat-q4_0
```

Daha fazlası README'nin bağlantı verdiği Quickstart belgesinde.

## Sık takılınan yerler

- Betik programı kurar ama başlatmaz; sunucu `local-ai` ile başlar (README).
- README'ye göre kurulum betiği ve `latest` imajı şu an 5.0.0 sürümünü veriyor; son sürüm etiketi v5.3.0.
- Container'ı güncellemek için: `docker compose pull && docker compose up -d` (README).
- Verilerin kalıcı olması için `docker run` ile çalıştırırken Containers belgesindeki `-v` seçeneklerini ekle (README).

## Bağlantılar

- Repo: https://github.com/mudler/LocalAI
- Site ve belgeler: https://localai.io · kurulum: https://localai.io/docs/start/install/ · Quickstart: https://localai.io/docs/start/quickstart/
- Container'lar: https://localai.io/docs/start/install/containers/ · GPU: https://localai.io/docs/models/gpu-acceleration/
- Sürümler: https://github.com/mudler/LocalAI/releases (son sürüm v5.3.0, 18 Aralık 2026)
- Issues: https://github.com/mudler/LocalAI/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51 bölümü](../bolumler/2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=BwmwCLxhRsc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
