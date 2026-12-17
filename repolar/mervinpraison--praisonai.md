---
repo: MervinPraison/PraisonAI
url: https://github.com/MervinPraison/PraisonAI
lisans: MIT
surum: v4.9.1 (2026-12-14)
readme_tarihi: 2026-12-15
dogrulama: denenmedi
bolum: 2026-W51-2
ozet: Yapay zekâ agent takımlarını Python ile kurup Telegram, Discord, Slack ya da WhatsApp'ta, zamanlı ve harcama sınırlı ya da tamamen çevrimdışı çalıştıran açık kaynak framework.
---

# PraisonAI — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

PraisonAI, yapay zekâ agent'larını kendi bilgisayarında, istersen tamamen çevrimdışı çalıştıran bir Python framework'üdür. Takımlar, iş akışları, hafıza ve araçlar sunar. Ayrı paketlerle aynı agent'ları Telegram, Discord, Slack ve WhatsApp bot'u olarak (`praisonai-bot`), terminalde kod okuyup düzenleyen bir agent olarak (`praisonai-code`), Cursor ve Claude Desktop gibi MCP istemcilerinde (`praisonai-mcp`) ya da kendi GPU'larında model ince ayarıyla (`praisonai-train`) kullanabilirsin. README'deki takım sohbeti örneğinde dört agent sırayla konuşur; üye ve sohbet başına harcama sınırı vardır. Lisansı MIT.

## Gereksinimler

- Python ve `pip`.
- Desteklenen bir sağlayıcının API anahtarı (README örneği OpenAI) ya da anahtarsız çalışmak için Ollama ile yerel bir model.

## Kurulum

README'deki hızlı başlangıç:

```bash
pip install praisonai
export OPENAI_API_KEY="your-api-key"
```

`your-api-key` yerine kendi anahtarını yaz. Yalnız hafif çekirdek için: `pip install praisonaiagents` (kod aynı, içe aktarma `from praisonaiagents import Agent`).

Tamamen çevrimdışı çalışmak için (internet varken bir kez):

```bash
# Start Ollama first (the app, or "ollama serve" in another terminal)
ollama pull llama3.2
export DO_NOT_TRACK=true   # keeps telemetry off (PraisonAI sends none unless you turn it on)
```

## İlk çalıştırma

README'deki ilk agent:

```python
from praisonai import Agent

agent = Agent(instructions="You are a helpful assistant.")
print(agent.start("In two sentences, why do some companies keep their data on their own computers?"))
```

Aynı agent yerel modelle:

```python
from praisonai import Agent

agent = Agent(instructions="You are a helpful assistant.", model="ollama/llama3.2")
print(agent.start("Why is the sky blue?"))
```

Bot olarak çalıştırmak için README: `pip install praisonai-bot` ve `praisonai-bot onboard`. Hepsi bir arada (CLI, bot'lar, dashboard): `pip install "praisonai[dashboard]"` ve `praisonai setup`.

## Sık takılınan yerler

- Ollama başka bir bilgisayardaysa `base_url` ver ya da `OLLAMA_API_BASE` ortam değişkenini ayarla (README).
- Yalnız çekirdek kitaplıkla yerel model için `pip install "praisonaiagents[llm]"` gerekir.

## Bağlantılar

- Repo: https://github.com/MervinPraison/PraisonAI
- Belgeler: https://praison.ai/docs
- Ollama rehberi: https://praison.ai/docs/models/ollama
- Sürümler: https://github.com/MervinPraison/PraisonAI/releases (son sürüm v4.9.1, 14 Aralık 2026)
- Issues: https://github.com/MervinPraison/PraisonAI/issues
- Lisans: MIT

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-2 bölümü](../bolumler/2026-W51-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=e1xgP7voLEc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
