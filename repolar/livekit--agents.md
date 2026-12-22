---
repo: livekit/agents
url: https://github.com/livekit/agents
lisans: Apache-2.0
surum: livekit-agents@1.9.6 (2026-12-18)
readme_tarihi: 2026-11-30
dogrulama: denenmedi
bolum: trend-short/t2026-12-21-9
ozet: Ses tanıma, LLM ve seslendirme sağlayıcılarını birleştirerek gerçek zamanlı sesli yapay zekâ agent'ları yazmaya yarayan açık kaynak Python framework'ü.
---

# LiveKit Agents — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

LiveKit Agents, sunucuda çalışan, gerçek zamanlı, programlanabilir katılımcılar yazmak için bir framework: görebilen, duyabilen ve anlayabilen sesli agent'lar. README'ye göre STT, LLM, TTS ve Realtime API sağlayıcılarını istediğin gibi birleştirirsin; işleri dağıtan zamanlama yerleşik; telefon altyapısıyla agent arama yapabilir ya da gelen aramayı karşılayabilir. Bir transformer modeli konuşmacının sözünü bitirdiğini anlayarak sözün kesilmesini azaltır. MCP desteği ve agent'ı test etmek için yerleşik bir test framework'ü var. JS/TS için ayrı kütüphane AgentsJS. Lisansı Apache 2.0.

## Gereksinimler

- Python ve pip (geliştirme kurulumu için uv).
- LiveKit Cloud ya da kendi LiveKit sunucun; `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` ortam değişkenleri.
- Kullanacağın model sağlayıcılarının anahtarları (örneğin OpenAI, Deepgram, Cartesia) ya da LiveKit Inference.

## Kurulum

Çekirdek kütüphane ve yaygın sağlayıcı plugin'leri (README'den olduğu gibi):

```bash
pip install "livekit-agents[openai,deepgram,cartesia]"
```

Bir AI coding agent'ıyla yazıyorsan README, LiveKit Docs MCP sunucusunu ve LiveKit Agent Skill'i öneriyor:

```shell
npx skills add livekit/agent-skills --skill livekit-agents
```

## İlk çalıştırma

README'deki "Simple voice agent" örneğini `myagent.py` olarak kaydet (hava durumu aracı olan, kullanıcıyı selamlayan bir sesli asistan). Ortam değişkenlerini ayarla:

```bash
export LIVEKIT_URL=<LIVEKIT_ADRESI>
export LIVEKIT_API_KEY=<API_ANAHTARI>
export LIVEKIT_API_SECRET=<API_SIRRI>
```

Sonra:

```shell
python myagent.py console
```

Bu kip agent'ı terminalde, bilgisayarının mikrofonu ve hoparlörüyle çalıştırır; README'ye göre dış sunucu gerektirmez. LiveKit istemcileriyle geliştirmek için (dosya değişince yeniden yüklenir):

```shell
python myagent.py dev
```

Canlı kullanım için:

```shell
python myagent.py start
```

Hızlı deneme için Agents Playground'u kullanabilirsin. Repodaki örnekler için `examples/.env` dosyasını `examples/.env.example` dosyasına göre doldurup:

```shell
uv run examples/voice_agents/basic_agent.py dev
```

## Bağlantılar

- Repo: https://github.com/livekit/agents
- Belgeler: https://docs.livekit.io/agents
- Agents Playground: https://agents-playground.livekit.io/
- Sürümler: https://github.com/livekit/agents/releases (son sürüm livekit-agents@1.9.6, 18 Aralık 2026)
- Issues: https://github.com/livekit/agents/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-21-9 videosu için hazırlandı: https://www.youtube.com/shorts/Pkvg_YMLuNw. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
