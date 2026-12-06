---
repo: unslothai/unsloth
url: https://github.com/unslothai/unsloth
lisans: Apache-2.0
surum: v0.1.929-beta (2026-12-04)
readme_tarihi: 2026-12-05
dogrulama: denenmedi
bolum: trend-short/t2026-12-06-9
ozet: LLM'leri ve diffusion modellerini yerelde çalıştırıp fine-tune etmek için masaüstü uygulaması, web arayüzü ve Python kütüphanesi.
---

# unsloth — kurulum ve ilk örnek

> **Bu belge, README'nin 5 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Unsloth, LLM'leri, diffusion, embedding ve ses modellerini yerelde çalıştırmak ve eğitmek için bir araç. Üç biçimde kullanılıyor: Unsloth Desktop (masaüstü uygulaması), Unsloth Studio (web arayüzü) ve Unsloth Core (kodla kullanılan sürüm). README'ye göre yerel modelleri Claude Code, Codex ve MCP ile tool calling ve kod çalıştırma dahil kullanabiliyor, modelleri OpenAI uyumlu bir API ile sunabiliyor, yerel ağdan ya da Cloudflare HTTPS bağlantısıyla uzaktan erişebiliyorsun. Fine-tuning tarafında LoRA, QLoRA, tam fine-tuning, pretraining ve GRPO, DPO gibi reinforcement learning yöntemlerini destekliyor; modelleri GGUF gibi biçimlere dışa aktarabiliyor. README, eğitimin 2 kat hızlı ve yüzde 70 daha az VRAM ile doğruluk kaybı olmadan yapıldığını söylüyor. Lisansı Apache-2.0.

## Gereksinimler

- Windows, Linux, WSL ya da macOS.
- README NVIDIA, AMD ve Intel GPU'larını, CPU'yu, çoklu GPU'yu ve Vulkan backend'ini desteklediğini söylüyor.
- Docker ile kullanacaksan Docker ve (Linux/Mac'te) GPU erişimi için bir kerelik NVIDIA toolkit kurulumu; AMD için ayrı `unsloth/unsloth-rocm` görüntüsü var.

## Kurulum

Unsloth Desktop (README'nin önerdiği yol): https://github.com/unslothai/unsloth/releases/latest sayfasından sistemine uygun dosyayı indir (Windows `.exe`, macOS `.dmg`, Ubuntu `.deb`, Ubuntu ARM64 `.deb`, Linux `.AppImage`).

Unsloth Studio (web arayüzü), macOS, Linux, WSL:

```bash
curl -fsSL https://unsloth.ai/install.sh | sh
```

Windows:

```powershell
irm https://unsloth.ai/install.ps1 | iex
```

Homebrew:

```bash
brew install --cask unsloth
```

Docker: Linux ve Mac'te GPU erişimini bir kez kur:

```bash
curl -fsSL https://raw.githubusercontent.com/unslothai/unsloth/main/docker/install_nvidia_toolkit.sh -o install_nvidia_toolkit.sh && sudo -E bash install_nvidia_toolkit.sh
```

Sonra Linux / WSL'de:

```bash
docker run -d --name unsloth --gpus all --ipc=host \
  -p 8000:8000 -p 8888:8888 \
  -v "$PWD":/workspace/host \
  -v unsloth-workspace:/workspace \
  -v "$HOME/.cache/huggingface":/workspace/.cache/huggingface \
  -v unsloth-studio:/opt/unsloth-studio \
  unsloth/unsloth && docker logs -f unsloth
```

Windows için Docker adımları README'de değil, https://unsloth.ai/docs/get-started/install/docker belgesinde.

## İlk çalıştırma

Desktop'ta uygulamayı aç. Studio'yu terminalden başlatmak için:

```bash
unsloth studio
```

Başka cihazlardan erişmek için (README, ücretsiz Cloudflare bağlantısı oluşturur):

```bash
unsloth studio --secure
```

Ardından arayüzden bir model seçip çalıştırabilir ya da fine-tuning başlatabilirsin. Model ve eğitim örnekleri README'deki Notebooks bölümünde ve https://unsloth.ai/docs adresinde.

## Sık takılınan yerler

- Server tarafı araçlar varsayılan olarak açık; Unsloth'u dışarı açarken parolanı güvende tut ya da `--disable-tools` kullan (README "be careful" uyarısı).
- Dışarı açarken (`--secure`, `--cloudflare` ya da yerel olmayan `-H`) terminal bir kez yeni yönetici parolası sorar; Ctrl+C başlatmayı iptal eder. Parolayı sıfırlamak için `unsloth studio reset-password` (README).
- Desktop'ın yerel HTTP portu varsayılan 8888; değiştirmek için uygulamanın başlatma ortamında `UNSLOTH_DESKTOP_PORT` ayarlanıp uygulama tamamen yeniden başlatılır (README).
- Yönetilen bir bilgisayarda uç nokta koruması `irm ... | iex` komutunu engelliyorsa README winget ile kurmayı öneriyor.

## Bağlantılar

- Repo: https://github.com/unslothai/unsloth
- Site ve belgeler: https://unsloth.ai · https://unsloth.ai/docs
- Sürümler: https://github.com/unslothai/unsloth/releases (son sürüm v0.1.929-beta, 4 Aralık 2026)
- Docker Hub: https://hub.docker.com/r/unsloth/unsloth
- Issues: https://github.com/unslothai/unsloth/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-06-9 videosu için hazırlandı: https://www.youtube.com/shorts/J4QEPXZREZI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
