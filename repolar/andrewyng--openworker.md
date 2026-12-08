---
repo: andrewyng/openworker
url: https://github.com/andrewyng/openworker
lisans: MIT
surum: v0.3.1 (2026-10-05)
readme_tarihi: 2026-11-30
dogrulama: denenmedi
bolum: 2026-W49
ozet: Bilgisayarında çalışan, araştırma, yazma, kod inceleme ve araçlar arası işleri onayınla yapan bir AI iş arkadaşı masaüstü uygulaması ve kendi agent uygulamanı kurmak için Harness SDK.
---

# openworker — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenWorker iki parçadan oluşur. **OpenWorker Desktop App**, günlük işler için bir AI iş arkadaşı: notlardan ve dosyalardan özet, belge, tablo ve rapor hazırlar, kodu ve bağımlılıkları güvenlik açısından tarar, GitHub, Slack, e-posta ve takvim gibi bağlı uygulamalarda iş yapar (MCP ile araç eklenebilir), Slack'te `@OpenWorker` diye çağrılınca işi masaüstünde çalıştırıp cevabı thread'e yazar, tekrarlayan işleri zamanlar. Bilgisayarında çalışır; modeli sen seçersin (bulut sağlayıcısı ya da Ollama ile yerel model). Hangi eylemlerin onayını isteyeceğine sen karar verirsin; her araç çağrısı kayda geçer, komutlar isteğe bağlı olarak NVIDIA OpenShell sandbox'ında ya da macOS/Windows'un kendi yalıtımında çalışabilir.

**OpenWorker Harness SDK** ise kendi masaüstü ya da web uygulamana agent döngüsü, araç çağrıları, onaylar, akış ve kalıcı oturumlar eklemek için TypeScript SDK'sı (npm) ve gömülebilir Rust motoru. README çoğunlukla masaüstü uygulamasını anlatıyor; SDK'nın ayrıntısı `harness/README.md`'de. Masaüstü uygulamasının motoru aisuite üzerine kurulu. Lisansı MIT.

## Gereksinimler

- Hazır uygulama için macOS 12 ya da üstü (Apple Silicon) veya Windows 10/11 (x64). Uygulama açık beta aşamasında ve kendini günceller.
- Bir model: OpenAI, Anthropic, Google Gemini, OpenRouter gibi bir sağlayıcının kendi API anahtarın, ya da Ollama, LM Studio, llama.cpp veya vLLM ile yerel model. Sağlayıcı hesabı ve koşulları sana aittir.
- README'ye göre uygulama oturum açmadan kullanılabilir; bağlayıcıların OAuth bağlantısı için küçük bir bulut servisi kullanılır, istersen bağlayıcılara elle oluşturduğun anahtarlarla bağlanırsın.
- Kaynaktan çalıştırmak için Python 3.10+, Node 20+ ve masaüstü kabuğu için rustup ile Rust toolchain. Windows'ta kurulum betiği Git Bash ya da WSL içinden çalıştırılır.
- Harness SDK için npm.

## Kurulum

Hazır uygulama (README'deki indirme bağlantıları):

- macOS (Apple Silicon): https://download.openworker.com/mac (imzalı ve notarize edilmiş)
- Windows 10/11 (x64): https://download.openworker.com/windows (henüz kod imzalı değil; SmartScreen uyarır)

Harness SDK:

```sh
npm install @openworkerai/harness-sdk
```

Masaüstü uygulamasını kaynaktan çalıştırma (README "Run the Desktop App from source"):

```shell
git clone https://github.com/andrewyng/openworker
cd openworker

# 1. One-time bootstrap - creates the Python venv at .venv
#    (on Windows, run from Git Bash or WSL)
bash packaging/setup_dev_env.sh

# 2. Start the local agent server
.venv/bin/python -m coworker.server.run --cwd ~/some/project --port 8765
#    (Windows: .venv\Scripts\python -m coworker.server.run ...)

# 3. In a second terminal, start the UI
cd surfaces/gui
npm install
npm run dev        # browser UI on the Vite dev port
```

Tarayıcı arayüzü yerine tam masaüstü uygulaması için 3. adımda `surfaces/gui/` içinden `npm run tauri dev` çalıştırılır; Tauri kabuğu pencereyi açar ve sunucuyu kendisi yönetir. Testler: sunucu için `.venv/bin/pytest`, arayüz için `surfaces/gui` içinde `npm test` ve `npm run e2e`.

## İlk çalıştırma

README'nin "Try your first task" örneği bağlı uygulama istemiyor, yalnız birkaç not dosyası olan bir klasör yeter:

1. **Model seç.** **Settings → Models & Keys** bölümünde bir sağlayıcı (`<API_ANAHTARI>` ile) ya da yerel model bağla.
2. **Çalışma klasörünü seç.** Oturuma, içinde birkaç metin ya da Markdown not dosyası olan bir klasöre erişim ver.
3. **Özet iste.** README'deki istek (agent'a yazılan metin, olduğu gibi):

```text
Read the meeting notes in this folder. Create a one-page brief with the key decisions, open questions and next steps. Save it as `brief.md`. Leave the original notes unchanged and ask before writing the brief.
```

Araç etkinliğini izle ve onay isteklerini inceleyip onayla. Sonra çalışma klasöründeki `brief.md`'yi aç. Aynı oturumda devam etmek için README'nin örneği: "Make the next steps more specific, and flag anything without an owner."

## Sık takılınan yerler

- Windows sürümü henüz kod imzalı değil, SmartScreen uyarır (README).
- Kaynaktan çalıştırılan bağımsız sunucu her açılışta `<state-dir>/sidecar-8765.token` dosyasına bir token yazar; doğrudan API çağrılarında bu değer `X-OpenWorker-Token` başlığında gönderilir. Masaüstü uygulaması ise token'ı diske yazmaz (README).
- Başında kimse olmayan çalışmalar kendi kendini onaylamaz; onay istekleri biri cevaplayana kadar bir gelen kutusunda bekler (README).
- Pull request'lerde README neyin bozuk olduğunu ve nasıl düzeldiğini gösteren ekran görüntüsü istiyor; geliştirilmekte olan ya da projenin yönüne uymayan özellik PR'ları kabul edilmeyebilir.

## Bağlantılar

- Repo: https://github.com/andrewyng/openworker
- Site: https://openworker.com
- Harness SDK: https://github.com/andrewyng/openworker/blob/main/harness/README.md
- Model kurulumu: https://github.com/andrewyng/openworker/blob/main/docs/desktop-models.md · yerel modeller: https://github.com/andrewyng/openworker/blob/main/docs/local-servers.md
- NVIDIA OpenShell sandbox: https://github.com/andrewyng/openworker/blob/main/docs/openshell.md
- Sürümler: https://github.com/andrewyng/openworker/releases (son sürüm etiketi v0.3.1, 5 Ekim 2026)
- Issues: https://github.com/andrewyng/openworker/issues
- aisuite: https://github.com/andrewyng/aisuite
- Video: Haftanın Popüler Repoları, 30 Kasım – 6 Aralık 2026 bölümü (listenin 9. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49 bölümü](../bolumler/2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Y82whhqAo7k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
