---
repo: jundot/omlx
url: https://github.com/jundot/omlx
lisans: Apache-2.0
surum: v0.8.6rc1 (2026-12-07)
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: 2026-W50-2
ozet: Apple Silicon Mac'lerde yerel modelleri OpenAI ve Anthropic uyumlu API ile sunan, KV önbelleğini RAM ve SSD'de tutan, menü çubuğundan yönetilen LLM sunucusu.
---

# oMLX — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

oMLX, Apple Silicon Mac'ler için bir LLM inference sunucusudur ve menü çubuğundan yönetilir. Aynı anda gelen istekleri birlikte işler (continuous batching) ve KV önbelleğini iki katmanda tutar: sık kullanılan bloklar RAM'de, taşanlar SSD'de. Böylece konuşmanın önceki bağlamı yeniden hesaplanmadan, sunucu yeniden başlasa bile diskten geri gelir; README'ye göre bu, yerel modelleri Claude Code gibi araçlarla gerçek kodlama işinde kullanılır kılıyor. Metin modelleri, görsel-dil modelleri (VLM), OCR, embedding ve reranker modellerini aynı sunucuda çalıştırır; OpenAI ve Anthropic API'lerinin yerine geçer. Web yönetim paneli (`/admin`) ile izleme, model indirme, sohbet ve ölçüm yapılır; OpenClaw, OpenCode, Codex, Hermes Agent, Copilot, Pi, Mistral Vibe ve DeepSeek Harness tek tıkla bağlanır. Ücretsiz ve açık kaynak; lisansı Apache-2.0.

## Gereksinimler

- Apple Silicon Mac (M1/M2/M3/M4/M5) ve macOS 15.0+ (Sequoia).
- Kaynaktan kurulum için Python 3.11–3.13.
- İsteğe bağlı native custom kernel'ler (GLM-5.2, MiniMax M3 ve Qwen3.5 aileleri bunlarsız çok daha yavaş çalışır): tam Xcode ve Metal araç zinciri gerekir; yalnız Command Line Tools yetmez. Xcode yoksa hazır `.dmg` kernel'leri derlenmiş olarak getirir.
- MLX biçiminde modeller (GGUF dosyaları harici motorla çalışır); modeller yönetim panelinden Hugging Face'ten de indirilebilir.

## Kurulum

En kolay yol, macOS uygulaması: Releases sayfasından `.dmg` dosyasını indir, Applications klasörüne sürükle. Uygulama kendini günceller ve terminal için `~/.omlx/bin/omlx` komutunu da kurar.

Homebrew ile (README):

```bash
brew tap jundot/omlx https://github.com/jundot/omlx
brew install jundot/omlx/omlx --with-custom-kernel   # With native custom kernels (needs full Xcode)
# No full Xcode? brew install jundot/omlx/omlx installs without the kernels

# Upgrade to the latest version
brew update && brew upgrade omlx

# Run as a background service (auto-restarts on crash)
omlx start

# Optional: MCP (Model Context Protocol) support, then restart to load it
/opt/homebrew/opt/omlx/libexec/bin/pip install mcp
omlx restart
```

Kaynaktan (README):

```bash
git clone https://github.com/jundot/omlx.git
cd omlx
make install                # Editable install with the web UI and native custom kernels
# No full Xcode? make install-no-kernels installs without the kernels
make mcp                    # Optional: MCP support, restart `omlx serve` to load it
```

Kernel'lerin yüklenip yüklenmediğini denetlemek için (README):

```bash
python -c "from omlx.custom_kernels import native_kernel_status; print(native_kernel_status())"
```

## İlk çalıştırma

macOS uygulamasında: oMLX'i Applications klasöründen aç. Karşılama ekranı üç adımda yönlendirir: model klasörü, sunucuyu başlatma ve ilk modeli indirme.

Komut satırında (README):

```bash
# Managed background server (macOS app or Homebrew install)
omlx start
omlx stop
omlx restart

# Foreground server attached to this terminal
omlx serve --model-dir ~/models
```

Sunucu model klasörünün alt klasörlerindeki modelleri kendisi bulur. Sonra:

- OpenAI uyumlu her istemci `http://localhost:8000/v1` adresine bağlanır.
- Yerleşik sohbet ekranı: `http://localhost:8000/admin/chat`; yönetim paneli: `http://localhost:8000/admin`.
- Homebrew servisi ayarsız varsayılanlarla `~/.omlx/models` klasörünü ve 8000 portunu kullanır; ayarları kalıcı yapmak için bir kez `omlx serve --model-dir /your/path` çalıştır (ayarlar `~/.omlx/settings.json`'a yazılır).
- Codex'i sunucudaki modellerle açmak için `omlx launch codex`, Copilot CLI için `omlx launch copilot`.

Diğer ayarlar (bellek sınırı, SSD önbellek klasörü, eşzamanlı istek sayısı, MCP, HTTPS) README'nin "CLI Configuration" bölümünde; çoğu yönetim panelinden de yapılır.

## Sık takılınan yerler

- `xcrun: error: unable to find utility "metal"`: kernel'ler tam Xcode ve Metal araç zinciri ister (`xcodebuild -downloadComponent MetalToolchain`); Xcode yoksa `.dmg` ya da `make install-no-kernels` kullan. Düz `pip install -e .` kernel'leri atlar (README).
- Sunucuyu ağa açarken (`--host 0.0.0.0`) önce ana API anahtarını ayarla: oMLX, anahtar olmadan yerel olmayan adrese başlamayı reddeder. Anahtarı `--api-key <API_ANAHTARI>` ile ver; README'deki örnek değeri kullanma (README).
- Kısıtlı bölgelerde Hugging Face indirmeleri için `--hf-endpoint` ile ayna adres verilebilir (README).
- Loglar: Homebrew servisinde `$(brew --prefix)/var/log/omlx.log`, sunucu logu `~/.omlx/logs/server.log` (README).

## Bağlantılar

- Repo: https://github.com/jundot/omlx
- Site: https://omlx.ai · Ölçümler: https://omlx.ai/benchmarks
- Admin API: https://github.com/jundot/omlx/blob/main/docs/admin-api.md
- Sürümler: https://github.com/jundot/omlx/releases (son sürüm v0.8.6rc1, 7 Aralık 2026; ön sürüm)
- Issues: https://github.com/jundot/omlx/issues
- Video: Haftanın Popüler Repoları, 7–9 Aralık 2026 Çarşamba bölümü (listenin 3. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-2 bölümü](../bolumler/2026-W50-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=67TdTcGYh8s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
