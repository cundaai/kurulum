---
repo: mutonby/openshorts
url: https://github.com/mutonby/openshorts
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-18-1
ozet: Uzun videolardan yapay zekâyla dikey (9:16) Shorts, TikTok ve Reels klipleri çıkaran, Docker ile kendi makinende çalışan açık kaynak video aracı.
---

# openshorts — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenShorts, uzun bir videoyu yükleyince en dikkat çekici anları yapay zekâyla seçip dikey 9:16 kliplere çevirir: yüz takibiyle kadrajlar, altyazı ve dublaj ekler. README'ye göre kamerada iki kişi varsa geniş planı küçültmek yerine ikisini üst üste dizer ve altyazıyı kimseyi kapatmayacak yere koyar. Aynı panelde üç araç daha var: AI Shorts (yapay zekâ oyuncularıyla UGC tarzı tanıtım videoları), YouTube Studio (küçük resim, başlık ve açıklama üretimi) ve agent'lar için MCP server ile API. Kendi makinende Docker ile ücretsiz çalışır (MIT); aynı yazılımın barındırılan bulut sürümü de var, onun ücretsiz planı sınırlı ve filigranlı.

## Gereksinimler

README'nin "Requirements" bölümünden:

- Docker ve Docker Compose.
- Google Gemini API anahtarı: bütün yapay zekâ özellikleri için gerekli (README "Free" diyor). Yerine kendi yerel LLM sunucunu da bağlayabilirsin (aşağıda).
- fal.ai API anahtarı: yalnız AI Shorts için (kullandıkça ödenir).
- ElevenLabs API anahtarı: seslendirme ve dublaj için.
- Upload-Post API anahtarı: sosyal medyaya doğrudan gönderim için.
- İsteğe bağlı: NVENC destekli bir NVIDIA ekran kartı (README: 8 dakikalık video 5–8 dakika yerine yaklaşık 1 dakikada kesiliyor).

## Kurulum

1. Repoyu indir:

```bash
git clone https://github.com/mutonby/openshorts.git
cd openshorts
```

2. Ayar dosyası (isteğe bağlı; README'ye göre S3 yedeği için AWS anahtarları buraya yazılır):

```bash
cp .env.example .env
# Edit .env with your AWS keys for S3 backup
```

3. Başlat:

```bash
docker compose up --build
```

## İlk çalıştırma

1. Tarayıcıda `http://localhost:5175` adresini aç.
2. **Settings** bölümüne API anahtarlarını gir (Gemini, fal.ai, ElevenLabs, Upload-Post; kullanmayacağın özelliğin anahtarı gerekmez).
3. **Clip Generator** bölümüne uzun bir video yükle; araç klipleri üretir.
4. Öbür bölümler: **AI Shorts** (ürününü anlat ya da adresini yapıştır), **YouTube Studio**, **UGC Gallery** ve **AI Agent** (dikey videoları bir klasöre bırakırsın, agent skill klipleri seçip düzenler ve onayına sıraya koyar).

Gemini anahtarı olmadan, her şeyi kendi makinende tutmak için `.env` içine OpenAI uyumlu bir sunucu yazabilirsin (README'nin örneği, Ollama ile):

```bash
# .env
LLM_BASE_URL=http://host.docker.internal:11434/v1   # Ollama on the host
LLM_MODEL=qwen2.5:14b                                # any chat model that follows instructions
# LLM_API_KEY=...                                    # only if your server checks one (vLLM --api-key, OpenRouter)
```

README'ye göre klip hattındaki tek bulut çağrısı an seçicidir ve Gemini'ye videoyu değil yalnız metin dökümünü gönderir; Ollama, LM Studio, vLLM, llama.cpp server, LocalAI ve OpenRouter ile çalışır.

## Sık takılınan yerler

- Kendi makinende kurulan sürümde oturum açma yok. Portlar yalnız bu makineye açılır; başka makineden erişmek için `.env` içinde `BIND_ADDRESS` ayarlanır (ör. `0.0.0.0`) ve önüne kendi erişim denetimini koyman gerekir (VPN ya da kimlik doğrulamalı reverse proxy).
- Varsayılan imaj yalnız CPU kullanır. NVIDIA ile hızlandırma için NVIDIA sürücüsü, NVIDIA Container Toolkit ve `docker-compose.override.yml` dosyası gerekir; adımlar README'nin "GPU acceleration" bölümünde. README'ye göre whisper'da CUDA hatası olursa iş bir kez CPU'da yeniden denenir; `large-v3-turbo` için 8 GB VRAM yeter.

## Bağlantılar

- Repo: https://github.com/mutonby/openshorts
- Site: https://www.openshorts.app/
- Issues: https://github.com/mutonby/openshorts/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-18-1 videosu için hazırlandı: https://www.youtube.com/shorts/k9D6oM1doIQ. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
