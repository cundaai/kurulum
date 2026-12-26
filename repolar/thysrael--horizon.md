---
repo: Thysrael/Horizon
url: https://github.com/Thysrael/Horizon
lisans: MIT
surum: v2.0.0 (2026-12-24)
readme_tarihi: 2026-12-24
dogrulama: denenmedi
bolum: trend-short/t2026-12-25-5
ozet: Takip ettiğin kaynakları toplayıp yapay zekâyla puanlayan ve günlük haber özeti çıkaran araç.
---

# Horizon — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Horizon; RSS, Hacker News, Reddit, Telegram, X, GitHub, Google News gibi kaynakları toplar, tekrarları ayıklar, her içeriği yapay zekâyla 0–10 arası puanlar ve eşiği geçenlerden günlük bir özet hazırlar. Neyin değerli olduğunu ve özetin nasıl yazılacağını "profile" denen Markdown kuralları belirler. Özetler Markdown olarak kaydedilir; GitHub Pages'e, e-postaya, WeChat'e ya da webhook ile Slack ve Discord'a gönderilebilir. Lisansı MIT.

## Gereksinimler

- Python 3.11.5 ve üstü; `uv` önerilir
- Bir yapay zekâ sağlayıcısının API anahtarı; README'ye göre uygun ChatGPT aboneleri "Sign in with ChatGPT" ile anahtarsız da kullanabilir
- Agent skill yolu için Node.js 22.20 ve üstü

## Kurulum

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
uv sync
```

Agent skill olarak (Claude Code, Codex, OpenCode ya da OpenClaw için):

```bash
npx skills add Thysrael/Horizon --skill horizon -g
```

Docker ile:

```bash
docker compose run --rm horizon [OPTIONS]
```

## İlk çalıştırma

1. Sihirbazı çalıştır; ilgi alanlarını sorar ve `data/config.json` dosyasını oluşturur:

```bash
uv run horizon-wizard
```

2. Özeti üret:

```bash
uv run horizon [OPTIONS]
```

Varsayılan olarak son 24 saate bakar; `--hours N` ile değiştirilir. Özetler `data/summaries/` klasörüne yazılır.

Elle ayarlamak istersen:

```bash
cp .env.example .env                          # Add your API keys
cp data/config.example.json data/config.json  # Customize your sources
```

## Sık takılınan yerler

- `api_key_env` alanına anahtarın kendisi değil, ortam değişkeninin adı yazılır; gerçek anahtar `.env` dosyasına konur.
- `twitter` eki, varsayılan Dockerfile'da bulunmayan bir Playwright tarayıcısı ve sistem paketleri ister.
- GitHub Actions ile her gün çalıştırmak için `.github/workflows/daily-summary.yml.disabled` dosyası ayarlanıp `daily-summary.yml` adıyla kaydedilir.

## Bağlantılar

- Repo: https://github.com/Thysrael/Horizon
- Site: https://www.horizon1123.top
- Ayar rehberi: https://github.com/Thysrael/Horizon/blob/main/docs/configuration.md
- Profiller: https://github.com/Thysrael/Horizon/blob/main/docs/profiles.md
- Issues: https://github.com/Thysrael/Horizon/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-25-5 videosu için hazırlandı: https://www.youtube.com/shorts/BtWbEumUH5g. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
