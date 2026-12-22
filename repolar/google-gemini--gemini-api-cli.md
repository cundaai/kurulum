---
repo: google-gemini/gemini-api-cli
url: https://github.com/google-gemini/gemini-api-cli
lisans: Apache-2.0
surum: v0.8.0 (2026-12-17)
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-21-6
ozet: Claude Code, Codex gibi shell erişimi olan agent'lara Gemini modellerini, medya üretimini ve managed agent'ları tek komutla kullandıran deneysel CLI.
---

# Gemini API CLI — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

`gemini-api`, Google'ın Gemini API için yazdığı deneysel ve durumsuz bir CLI. Codex, Claude Code, Antigravity, OpenClaw, Hermes ya da shell erişimi olan başka bir agent'a Gemini API'ı kullanma yeteneği verir. Agent işi planlar; gerektiğinde model seçer, görsel üretir, bir dosyayı analiz eder, seslendirme ya da döküm çıkarır veya arka planda bir managed agent başlatır. Üretilen dosyanın yolu ya da işin kimliği agent'a döner, agent işine devam eder. Repo pull request kabul etmiyor; hata bildirimi issues üzerinden. Lisansı Apache 2.0.

## Gereksinimler

- macOS, Linux ya da Windows.
- Bir Gemini API anahtarı (Google AI Studio). README'ye göre ücretsiz katmanda `-m gemini-4-hydrogen` modeli kullanılır; varsayılan `gemini-4-neon` modeli ile görsel, video ve müzik komutları ücretli (faturalı) bir API anahtarı ister.
- İsteğe bağlı: `go install` yolu için Go; `main` dalını derlemek için Go 1.26.10 veya üstü.

## Kurulum

**macOS ve Linux:**

```bash
curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash
```

**Windows (PowerShell):**

```powershell
iwr -useb https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.ps1 | iex
```

**Go ile:**

```bash
go install github.com/google-gemini/gemini-api-cli/cmd/gemini-api@latest
```

Hazır dosyalar GitHub Releases sayfasında; indirip `gemini-api` dosyasını `PATH` üzerine koy.

## İlk çalıştırma

1. Anahtarını ayarla. Anahtarı doğrulayıp işletim sisteminin anahtar zincirine kaydeden komut:

```bash
gemini-api auth login
```

   Ya da AI Studio'da anahtar oluşturup ortam değişkeni olarak ver:

```bash
export GEMINI_API_KEY="YOUR_API_KEY"
```

2. Önce ağa çıkmadan dene, sonra gerçek çağrı yap:

```bash
gemini-api generate "Hello from my agent" --dry-run
gemini-api generate -m gemini-4-hydrogen "Hello from my agent"
gemini-api generate "Hello from my agent"
```

   Son satır varsayılan modeli kullanır ve ücretli anahtar ister.

3. Agent'ına skill'i kur (dosya CLI'ın içinde gelir):

```bash
# Pick agents and location interactively
gemini-api install-skill

# Or name them: this project, or --global for every project
gemini-api install-skill --agent antigravity
gemini-api install-skill --agent antigravity,claude-code --global

# From a script or an agent: flags never prompt; preview with --dry-run first
gemini-api install-skill --agent claude-code --dry-run
```

4. Agent'ına her zamanki gibi iş ver; örneğin bir sayfa için maskot görseli ve karşılama seslendirmesi üretmesini iste. Agent komutları kendisi seçip çalıştırır.

## Sık takılınan yerler

- Agent'ın skill yüklemiyorsa README'deki talimat bloğunu `AGENTS.md`, `CLAUDE.md` ya da `.cursorrules` dosyana ekle.
- Etkin ayarı ve anahtarın nereden okunduğunu görmek için `gemini-api whoami`.

## Bağlantılar

- Repo: https://github.com/google-gemini/gemini-api-cli
- Gemini API belgeleri: https://ai.google.dev/gemini-api/docs
- Anahtar oluşturma: https://aistudio.google.com/api-keys
- Sürümler: https://github.com/google-gemini/gemini-api-cli/releases (son sürüm v0.8.0, 17 Aralık 2026)
- Issues: https://github.com/google-gemini/gemini-api-cli/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-21-6 videosu için hazırlandı: https://www.youtube.com/shorts/CSdXr8PNyek. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
