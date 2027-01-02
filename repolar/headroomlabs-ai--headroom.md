---
repo: headroomlabs-ai/headroom
url: https://github.com/headroomlabs-ai/headroom
lisans: Apache-2.0
surum: v0.47.0 (2026-12-31)
readme_tarihi: 2026-12-29
dogrulama: denenmedi
bolum: 2026-W53-3
ozet: Agent'ın okuduğu log, dosya ve araç çıktılarını modele gitmeden önce sıkıştırıp token harcamasını azaltan araç.
---

# Headroom — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Headroom, agent'ının okuduğu araç çıktılarını, logları, dosyaları ve konuşma geçmişini modele gitmeden önce sıkıştırıyor. README'nin dört agent senaryosunda girdi token'ı %21 ile %57 arasında azalmış; düz yazıda kazanç az. Sıkıştırma kendi bilgisayarında yapılıyor ve asıl metin yerelde saklanıyor. Kütüphane, proxy ya da MCP sunucusu olarak kullanılabiliyor.

## Gereksinimler

- Python. README'deki `uv` komutu Python 3.13 ile kuruyor.
- Agent'larla kullanmak için `uv` ve kurulu bir coding agent: Claude Code, Codex, Cursor, Aider gibi.
- TypeScript uygulaması için Node.js ve çalışan bir Headroom proxy'si.

## Kurulum

Coding agent'larla kullanmak için:

```bash
uv tool install --python 3.13 "headroom-ai[all]"
```

Kendi Python uygulamanda kullanmak için:

```bash
pip install headroom-ai
```

## İlk çalıştırma

Claude Code'u Headroom üzerinden başlat:

```bash
headroom wrap claude
```

Yönlendirmeyi ve kazancı denetle:

```bash
headroom doctor                         # health check — confirms routing works
headroom perf
headroom dashboard                      # live savings (proxy must be running)
```

Python kodunda:

```python
from headroom import compress

result = compress(messages, model="gpt-4o")  # OpenAI or Anthropic message dicts
client.chat.completions.create(model="gpt-4o", messages=result.messages)
```

## Sık takılınan yerler

- `headroom` komutu yalnız PyPI paketinde; npm paketi TypeScript kütüphanesi.
- `headroom wrap` ile başlayan proxy, agent kapandıktan sonra varsayılan olarak 15 dakika daha açık kalabilir.
- Kalıcı ayarı geri almak için `headroom unwrap <tool>`.
- DeepSeek ya da OpenRouter gibi başka bir sağlayıcıda `--openai-api-url` vermezsen anahtarın OpenAI'a gönderilir ve 401 alırsın (README notu).

## Bağlantılar

- Repo: https://github.com/headroomlabs-ai/headroom
- Belgeler: https://docs.headroomlabs.ai/docs
- Hızlı başlangıç: https://docs.headroomlabs.ai/docs/quickstart
- Issues: https://github.com/headroomlabs-ai/headroom/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-3 bölümü](../bolumler/2026-W53-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=CVk_HqmWe7o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
