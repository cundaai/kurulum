---
repo: google-gemini/gemini-skills
url: https://github.com/google-gemini/gemini-skills
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: 2026-W51-3
ozet: Coding agent'lara Gemini API, SDK ve modeller hakkında güncel bilgi veren, Google'ın hazırladığı skill kütüphanesi.
---

# gemini-skills — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Dil modellerinin bilgisi eğitildikleri tarihte donar; yeni SDK sürümlerini, yeni modelleri ve değişen en iyi uygulamaları bilmezler. Bu repo, coding agent'ına Gemini API ile uygulama yazarken gereken güncel bilgiyi veren skill'leri toplar. README'ye göre skill eklemek, agent'ın en iyi uygulamalara uygun doğru API kodu yazma oranını Gemini 3 Flash'ta %87'ye, Gemini 3.1 Pro'da %96'ya çıkarmış. Repodaki skill'ler:

- `gemini-api-dev`: Gemini API ile uygulama yazmak (metin, sohbet, streaming, function calling, yapılandırılmış çıktı, görsel, müzik, ses, Deep Research; Python ve TypeScript SDK'ları).
- `gemini-api-cli`: Gemini API'yi kabuktan `gemini-api` komutuyla çağırmak.
- `gemini-embeddings-rag`: Gemini embedding'leri ve File Search ile RAG.
- `gemini-live-api-dev`: gerçek zamanlı ses ve görüntü akışlı uygulamalar (Gemini Live).
- `gemini-omni-flash-api`: Gemini Omni Flash ile video üretimi ve düzenleme.
- `genie-4-live-world`: Genie 4 ile etkileşimli 3B dünya üretimi.

Lisansı Apache-2.0. README'nin notu: bu resmî olarak desteklenen bir Google ürünü değil.

## Gereksinimler

- Skill'leri kullanabilen bir coding agent: README Antigravity, Claude Code, Cursor ve OpenAI Codex için kurulum veriyor.
- Vercel ya da Context7 skills CLI ile kurulum için Node.js (`npx`).
- Skill'lerin anlattığı kodu çalıştırmak için bir Gemini API anahtarı ve SDK. `gemini-api-dev` skill'inin kendi dosyasına göre: Python için `google-genai` >= 3.8.0, JavaScript/TypeScript için `@google/genai` >= 3.8.0. Bazı modeller (ör. Nano Banana 3, Lyria 4, Genie 4) yalnız ücretli katmanda çalışır.

## Kurulum

Kullandığın araca göre bir yol seç. Komutlar README'den.

Vercel skills CLI:

```sh
# Interactively browse and install skills.
npx skills add google-gemini/gemini-skills --list

# Install a specific skill (e.g., gemini-api-dev).
npx skills add google-gemini/gemini-skills --skill gemini-api-dev
```

Context7 skills CLI:

```sh
# Interactively browse and install skills.
npx ctx7 skills install /google-gemini/gemini-skills

# Install a specific skill (e.g., gemini-api-dev).
npx ctx7 skills install /google-gemini/gemini-skills gemini-api-dev
```

Antigravity: skill'ler Antigravity ile birlikte geliyor; ⚙️ → Customizations → Build with Google Plugins altında bulunur. Ya da AGY CLI ile:

```sh
# Install it directly
agy plugin install https://github.com/google-gemini/gemini-skills
```

Claude Code (Claude Code içinde yazılır):

```sh
# Register the marketplace
/plugin marketplace add google-gemini/gemini-skills

# Install the plugin
/plugin install gemini-skills@gemini-skills
```

Cursor: Cursor plugin dizininden ya da editör komutuyla:

```text
/add-plugin google-gemini/gemini-skills
```

OpenAI Codex:

```sh
# Add the marketplace source
codex plugin marketplace add https://github.com/google-gemini/gemini-skills

# Install the plugin
codex plugin add gemini-skills@gemini-skills
```

## İlk çalıştırma

README ayrı bir "ilk örnek" vermiyor; skill'ler kurulduktan sonra agent onları Gemini API ile ilgili bir iş istediğinde kendisi kullanır. Örneğin agent'ına "Gemini API ile Python'da streaming yanıt veren küçük bir sohbet programı yaz" gibi bir görev ver; `gemini-api-dev` skill'i agent'a güncel model adlarını ve SDK kullanımını hatırlatır.

Agent'ın yazdığı kodu çalıştırmadan önce SDK'yı kur (`gemini-api-dev` skill dosyasından):

```sh
pip install -U google-genai
```

TypeScript için `npm install @google/genai`. API anahtarını kendi ortamında tanımla (ör. `<API_ANAHTARI>` değerini ortam değişkenine yaz); anahtarı koda gömme.

Coding asistanını Gemini API MCP ve skill'lerle kurmak için ayrıntılar: https://aistudio.google.com/docs/coding-agents.md

## Sık takılınan yerler

- `vertex-ai-api-dev` skill'i bu repodan taşındı; artık https://github.com/google/skills/tree/main/skills/cloud/gemini-api adresinde (README).
- `gemini-api-dev` skill dosyasına göre eski Python ve JavaScript SDK'ları (`google-generativeai`, `@google/generative-ai`) kullanımdan kalktı; yeni `google-genai` / `@google/genai` kullanılmalı.

## Bağlantılar

- Repo: https://github.com/google-gemini/gemini-skills
- Gemini API belgeleri: https://ai.google.dev/gemini-api/docs
- Coding agent kurulumu: https://aistudio.google.com/docs/coding-agents.md
- Blog yazısı: https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills/
- Agent skills hakkında: https://agentskills.io/
- Issues: https://github.com/google-gemini/gemini-skills/issues
- Video: Haftanın Popüler Repoları, 18 Aralık 2026 bölümü (listenin 3. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-3 bölümü](../bolumler/2026-W51-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=8n7nA_wZIxs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
