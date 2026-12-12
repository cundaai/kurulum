---
repo: browser-use/browser-use
url: https://github.com/browser-use/browser-use
lisans: MIT
surum: 1.0.12 (2026-12-08)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-11-4
ozet: Yazdığın görevi gerçek bir tarayıcıda yapan açık kaynak yapay zekâ agent'ı.
---

# Browser Use — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Browser Use'a görevi düz cümleyle yazarsın; model gerçek bir tarayıcıda sayfaları açar, tıklar, yazar ve sonucu getirir. Python kütüphanesi olarak, coding agent'ına bağlanan CLI ya da MCP olarak, ya da Browser Use'un barındırdığı bulut hizmeti olarak kullanılabilir. Kendi bilgisayarındaki Chrome'u ve istediğin modeli kullanabilirsin. Kütüphanenin lisansı MIT.

## Gereksinimler

- Python 3.11 ya da üstü; `uv` ya da `pip`.
- Varsayılan ayarda Browser Use Cloud anahtarı. Varsayılan model ve tarayıcı buluttadır, kullanımı ücretlidir.
- Kendi bilgisayarında çalıştırmak için Chrome, Chromium ya da Edge ve bir model (OpenAI, Anthropic, Google anahtarı ya da Ollama gibi yerel bir model).

## Kurulum

`uv` ile:

```bash
uv init --python 3.12 my-agent && cd my-agent
uv add 'browser-use==1.0.12'
uv run browser-use login             # sign in once; the key is saved (over SSH: --device-code)
```

`pip` ile:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install 'browser-use==1.0.12'
browser-use login
```

Coding agent'ına bağlamak istersen README, şu prompt'u agent'ına yapıştırmanı söylüyor:

```text
Install browser-use with `uv tool install browser-use==1.0.12`, run `browser-use skill install` to register the skill, and connect it to my browser. If setup or connection fails, run `browser-use --doctor` and follow its output and the error message.
```

MCP olarak: `browser-use --mcp`.

## İlk çalıştırma

Varsayılan (bulut tarayıcısı, Browser Use anahtarıyla):

```python
from browser_use import Agent

result = Agent('Find the number of stars of the browser-use repo').run_sync()
print(result.final_result())
```

Kendi bilgisayarındaki tarayıcı ve kendi modelinle (`OPENAI_API_KEY` ortam değişkeni gerekir):

```python
from browser_use import Agent, Browser, ChatOpenAI

agent = Agent(
    'Find the number of stars of the browser-use repo',
    llm=ChatOpenAI('gpt-6-luna'),        # OPENAI_API_KEY; or ChatOpenAI(model, base_url=...) for any compatible server
    browser=Browser('chromium'),         # a fresh local Chrome with its own temp profile
)
print(agent.run_sync().final_result())  # in async code: result = await agent.run()
```

`Browser('chromium')` geçici profilli yeni bir tarayıcı açar; `Browser('chrome')` oturumlarının açık olduğu kendi Chrome'unu kullanır.

## Sık takılınan yerler

- Sürümü tam sabitle (`==`): README, yeni sürümlerin çalışan kodu bozabileceğini söylüyor. 0.x'ten geçiyorsan MIGRATING.md'yi oku.
- Bulut tarayıcısının canlı izleme bağlantısına sahip olan herkes tarayıcıyı yönetebilir; bağlantıyı paylaşma.
- `Browser('chromium')` ve profil kopyasıyla açılan Chrome, bu bilgisayarda parolasız bir hata ayıklama kapısı açar; ortak bilgisayarda kullanma.
- Kullanım istatistiği gönderir; kapatmak için `ANONYMIZED_TELEMETRY=false` ya da `browser-use telemetry disable`.

## Bağlantılar

- Repo: https://github.com/browser-use/browser-use
- Site: https://browser-use.com · Belgeler: https://docs.browser-use.com
- 0.x'ten geçiş: https://github.com/browser-use/browser-use/blob/main/MIGRATING.md
- Issues: https://github.com/browser-use/browser-use/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-11-4 videosu için hazırlandı: https://www.youtube.com/shorts/AiVxIIP1h6o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
