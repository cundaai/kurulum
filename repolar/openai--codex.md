---
repo: openai/codex
url: https://github.com/openai/codex
lisans: Apache-2.0
surum: rust-v0.178.0 (2026-12-15)
readme_tarihi: 2026-07-23
dogrulama: denenmedi
bolum: 2026-W51-2
ozet: OpenAI'ın terminalde, kendi bilgisayarında çalışan açık kaynak coding agent'ı Codex CLI.
---

# codex — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Temmuz 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Codex CLI, OpenAI'ın kendi bilgisayarında çalışan coding agent'ıdır: terminalde kodunu okur, düzenler ve komut çalıştırır. Kod Rust ile yazılmış. README'ye göre editör eklentisi (VS Code, Cursor, Windsurf), `codex app` ile açılan masaüstü uygulaması ve bulutta çalışan Codex Web ayrı seçeneklerdir; bu repo CLI'ın kendisidir. Lisansı Apache-2.0.

## Gereksinimler

- macOS, Linux ya da Windows.
- Bir ChatGPT planı (README: Plus, Pro, Business, Edu ya da Enterprise) ya da ek ayarla bir OpenAI API anahtarı.

## Kurulum

Mac ya da Linux:

```shell
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

Windows:

```shell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

Paket yöneticileriyle:

```shell
# Install using npm
npm install -g @openai/codex
```

```shell
# Install using Homebrew
brew install --cask codex
```

Ya da GitHub Releases'tan platformuna uygun dosyayı indir (örneğin Apple Silicon için `codex-aarch64-apple-darwin.tar.gz`); açtıktan sonra dosyanın adını `codex` yapman gerekebilir.

## İlk çalıştırma

1. Proje klasöründe `codex` komutunu çalıştır.
2. **Sign in with ChatGPT** seçeneğini seç; README ChatGPT hesabıyla oturum açmayı öneriyor.
3. API anahtarıyla kullanmak için README'deki ek ayar sayfasına bak: https://developers.openai.com/codex/auth#sign-in-with-an-api-key

## Sık takılınan yerler

- Kurulum script'i dosyaları önce `https://releases.openai.com/codex` adresinden indirir. GitHub Releases'ı zorlamak için README'deki değişken:

```shell
curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false sh
```

## Bağlantılar

- Repo: https://github.com/openai/codex
- Sürümler: https://github.com/openai/codex/releases (son sürüm rust-v0.178.0, 15 Aralık 2026)
- ChatGPT planında Codex: https://help.openai.com/en/articles/11369540-codex-in-chatgpt
- Codex Web: https://chatgpt.com/codex
- Issues: https://github.com/openai/codex/issues
- Lisans: Apache-2.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-2 bölümü](../bolumler/2026-W51-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=e1xgP7voLEc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
