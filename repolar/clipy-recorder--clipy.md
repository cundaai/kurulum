---
repo: clipy-recorder/clipy
url: https://github.com/clipy-recorder/clipy
lisans: Apache-2.0
surum: v1.1.82 (2026-11-23)
readme_tarihi: 2026-12-01
dogrulama: denenmedi
bolum: trend-short/t2026-12-02-1
ozet: AI agent'larına video izleten ve ekranını gösteren, kayıtları agent'ın okuyabileceği AREC dosyasına çeviren açık kaynak ekran kaydedici.
---

# Clipy — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Clipy, ekranını, kameranı ve sesini kaydeden bir ekran kaydedici; her kaydı hem insanların izleyebileceği bir paylaşım bağlantısına hem de AI agent'ların okuyabileceği bir dosyaya çevirir. Bu dosya AREC biçiminde: transcript, tıklamalar, önemli anlar ve her anın ekran görüntüsü düz Markdown olarak içinde. Claude Code'a bir plugin kurup YouTube ya da Loom bağlantısı ya da video dosyası verdiğinde, Claude cevabı her iddianın zaman damgasıyla verir. README'ye göre transcript senin bilgisayarında çıkar; bu repodaki masaüstü uygulaması ve CLI, AREC'i yerelde, cihaz içi konuşma tanımayla üretir. Codex, Cursor ve dosya okuyabilen her agent ile kullanılabilir. Lisansı Apache-2.0.

## Gereksinimler

- Claude Code plugin'leri için: Claude Code. README "No account and no login" diyor.
- CLI için: npm (`npm i -g @clipy/cli`); macOS, Windows ve Linux'ta çalışır.
- Masaüstü uygulamasını kaynaktan derlemek için: Rust 1.88 ya da üstü, Node.js 20.19 ya da üstü ve pnpm. Windows'ta FFmpeg 7 paylaşımlı kütüphaneleri gerekir (ayrıntı `desktop/README.md`).
- Konuşulan "anları" bir modelin de seçmesi istenirse isteğe bağlı: Ollama, LM Studio ya da kendi anahtarınla bir hosted sağlayıcı (`openrouter`, `openai`, `gemini`, `groq`).
- Hazır uygulamalar da var: Mac ve Windows masaüstü uygulaması, iPhone, Android, Chrome eklentisi ve web uygulaması (README'deki "Get Clipy" tablosu).

## Kurulum

Claude Code'da video izletme plugin'i (README'nin "30 saniyede" yolu):

```text
/plugin marketplace add clipy-recorder/clipy
/plugin install watch@clipy
```

Ekranını Claude'a göstermek için iki plugin daha:

```text
/plugin install clipy-record@clipy   # a Record with Clipy button above the prompt
/plugin install record@clipy         # the /record command
```

Kayıt düğmesi, bu repodaki masaüstü uygulaması Clipy Local üzerinden ya da Mac ve Windows için Clipy uygulaması üzerinden çalışır. Clipy uygulamasında README tek satırlık kurulumu şöyle veriyor: `npx @clipy/cli@latest setup claude`.

Codex, Cursor ve öbür agent'lar için CLI:

```bash
npm i -g @clipy/cli
clipy agents install codex        # or: cursor, claude
clipy context import "https://www.youtube.com/watch?v=<id>"
```

Her şeyi kendi bilgisayarında çalıştırmak için CLI ve cihaz içi konuşma tanıma (README'nin "Self-hosting" bölümü):

```bash
npm i -g @clipy/cli
clipy models download english-fast          # on-device speech, one-time download
clipy speech install                        # the engine that runs it (about 35 MB)
clipy record --local --mic --max 120        # press Enter or Ctrl-C to stop
```

Masaüstü uygulamasını kaynaktan derlemek:

```bash
cd desktop
pnpm install --frozen-lockfile
pnpm setup:native-deps  # macOS, once: downloads the FFmpeg framework
pnpm tauri:dev          # run it
pnpm tauri:build        # build the app bundle or installer
```

## İlk çalıştırma

1. `watch` plugin'ini kurduktan sonra Claude Code'a bir video ver ve soru sor (README'nin örnekleri):

```text
/watch https://www.youtube.com/watch?v=<id> what are the setup steps?
/watch https://www.loom.com/share/<id> list every bug the speaker points out
/watch ./demo.mov summarize this
```

2. Ekranını göstermek için **Record with Clipy** düğmesine bas, hatayı, tasarımı ya da akışı konuşarak göster, sonra **Stop and send** de. Claude söylediklerini, tıkladıklarını ve önemli anların ekran görüntülerini alır.
3. CLI ile yerel kayıtta `clipy record --local --mic --max 120` komutunun son satırı `recording.arec` dosyasının yolunu yazar; bu yolu agent'ına ver. Bir video dosyası için `clipy context import demo.mov --local`, ayarlarını görmek için `clipy local status`.
4. Konuşulan dil İngilizce değilse README, yerel ayar dosyasında `transcription.language` alanını ayarlamayı ve `multilingual` modeli indirmeyi söylüyor; İspanyolca örneği:

```json
{ "transcription": { "kind": "local", "model": "multilingual", "language": "es" } }
```

   README'ye göre `english-fast` modeli yalnız `en` kabul eder. Hosted bir sağlayıcı kullanırsan anahtar `CLIPY_MODEL_API_KEY` ortam değişkeniyle verilir (örneğin `<API_ANAHTARI>`), ya da seçim `clipy local setup --model-provider ...` ile kaydedilir.

## Sık takılınan yerler

- Yerel kayıtta mikrofon sesi ancak `--mic` verilirse kayda girer; verilmezse konuşma transcript'e girmez (README).
- `CLIPY_TRANSCRIBE_LANGUAGE` ortam değişkeni ayar dosyasındaki dili ezer; motorun varsayılanını kullanmak için alanı sil ve değişkeni kaldır (README).
- Ollama ile model kullanırken model adını `ollama list` çıktısının `NAME` sütunundan, etiketiyle birlikte yaz (README).
- macOS'ta agent'ın masaüstü uygulaması üzerinden kayıt alması için uygulama açık kalmalı; agent'ın başlattığı ilk kayıt uygulamada senden onay ister (README'nin "Drive it from an agent" bölümü).

## Bağlantılar

- Repo: https://github.com/clipy-recorder/clipy
- Site ve belgeler: https://clipy.online · https://clipy.online/docs · Clipy Local: https://clipy.online/docs/clipy-local
- AREC biçimi: https://arecformat.org/spec
- Sürümler: https://github.com/clipy-recorder/clipy/releases (son sürüm v1.1.82, 23 Kasım 2026)
- Issues: https://github.com/clipy-recorder/clipy/issues · Discussions: https://github.com/clipy-recorder/clipy/discussions
- Video: Haftanın Popüler Repoları, 2 Aralık 2026 trend Short'u

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-02-1 videosu için hazırlandı: https://www.youtube.com/shorts/RQ7PIq7G6gs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
