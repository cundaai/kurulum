---
repo: obsidianmd/obsidian-skills
url: https://github.com/obsidianmd/obsidian-skills
lisans: MIT
surum: 1.2.3 (2026-11-25)
readme_tarihi: 2026-11-26
dogrulama: denenmedi
bolum: 2026-W48
ozet: Obsidian ekibinin resmî agent skill paketi; agent'ına Obsidian Markdown, Bases, JSON Canvas ve Obsidian CLI kullanmayı öğretir.
---

# obsidian-skills — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Obsidian'ın kendi ekibinden gelen agent skill'leri. Agent Skills belirtimine uydukları için skill destekleyen her agent'ta çalışırlar: README'de Claude Code, Claude, ChatGPT, Antigravity, Cursor, GitHub Copilot, Grok Bot, Hermes Agent, Kiro, Muse ve OpenCode sayılıyor. Paketteki skill'ler:

- `obsidian-markdown`: wikilink, embed, callout ve properties içeren Obsidian Markdown (`.md`) dosyaları yazar ve düzenler.
- `obsidian-bases`: görünüm, filtre ve formüllerle Obsidian Bases (`.base`) dosyaları.
- `json-canvas`: düğüm, bağlantı ve gruplarla JSON Canvas (`.canvas`) dosyaları.
- `obsidian-cli`: Obsidian CLI üzerinden kasa (vault) işlemleri, plugin ve tema geliştirme.
- `obsidian-headless`: masaüstü uygulaması olmadan komut satırından kasa eşitleme ve yayınlama.
- `defuddle`: web sayfalarından fazlalığı atıp temiz Markdown çıkarır, token tasarrufu sağlar.
- `knap`: JSON ya da CSV veriden Markdown şablonları üretir, toplu dosya oluşturur.

Lisansı MIT.

## Gereksinimler

- Skill destekleyen bir agent (yukarıdaki liste ya da Agent Skills uyumlu başka biri).
- Obsidian; Claude, ChatGPT, Dots, Cursor, Grok Bot, Hermes ve Kiro'da resmî plugin olarak hazır. Öbür agent'lar skill'leri GitHub'dan kurar.
- `npx skills` yolu için Node.js (`npx`).
- `obsidian-cli` ve `obsidian-headless` skill'leri için ilgili Obsidian araçları (README skill tablosundaki bağlantılar); `obsidian-cli` skill'i Muse'da çalışmaz.

## Kurulum

Claude Code CLI'da:

```sh
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills
```

Açık bir Claude Code oturumunun içinden:

```sh
/plugin marketplace add obsidianmd/obsidian-skills
/plugin install obsidian@obsidian-skills
```

Claude uygulamasında Obsidian'ı resmî Claude plugin dizininden ekleyebilirsin. Sonradan gelen yeni skill'ler için: `claude plugin update obsidian@obsidian-skills`.

ChatGPT, Codex ve Dots: Obsidian'ı ChatGPT plugin dizininden ekle. Bu repodan kurmak istersen:

```sh
codex plugin marketplace add obsidianmd/obsidian-skills
```

ardından Codex'te ya da ChatGPT masaüstü uygulamasında plugin dizininden Obsidian'ı kur.

Antigravity CLI'da:

```sh
agy plugin install https://github.com/obsidianmd/obsidian-skills
```

Hermes Agent (ya da Hermes Marketplace'ten):

```sh
hermes plugins install obsidian
```

Kiro:

```sh
kiro-cli powers install obsidian
```

GitHub Copilot, OpenCode ve diğer agent'lar: `npx skills` hangi agent'lara kuracağını sorar.

```sh
npx skills add https://github.com/obsidianmd/obsidian-skills
```

Cursor'da Cursor Marketplace'ten, Grok Bot'ta "Obsidian for Grok Bot" sayfasındaki **Add to Grok Bot** düğmesiyle kurulur. Muse'a skill'leri `https://github.com/obsidianmd/obsidian-skills` adresinden kurmasını söylemen yeter. Elle kurmak için `plugins/obsidian/skills/` altındaki klasörleri agent'ının skill klasörüne kopyala (GitHub Copilot için örneğin `~/.copilot/skills/`).

## İlk çalıştırma

README bir örnek prompt vermiyor. Kurulumdan sonra agent'ın skill'leri kendisi seçer; bir Obsidian kasasında, skill tablosundaki işlerden birini isteyerek dene. Örneğin agent'tan wikilink ve callout içeren bir not yazmasını (`obsidian-markdown`), notlarından filtreli bir `.base` görünümü kurmasını (`obsidian-bases`) ya da bir fikir haritasını `.canvas` dosyası olarak çizmesini (`json-canvas`) iste. Bir web sayfasını nota çevirmek için `defuddle` skill'i kullanılır.

## Sık takılınan yerler

- Muse, Meta'nın bulutunda çalıştığı için `obsidian-cli` skill'i orada çalışmaz; Muse'da Obsidian Headless kullanırsan kasan Meta'nın bulutunda oturum açılıp eşitlenir (README).
- Gemini CLI son GitHub sürümünden kurar ve sürümde tek bir dosya olmasını bekler; birden çok dosya varsa Gemini manifest'i olmayan kaynak arşivine düşer (README'nin bakım notu, kendi fork'unu yayınlayanlar için).

## Bağlantılar

- Repo: https://github.com/obsidianmd/obsidian-skills
- Agent Skills belirtimi: https://agentskills.io/specification · destekleyen agent'lar: https://agentskills.io/clients
- `npx skills`: https://github.com/vercel-labs/skills
- Obsidian belgeleri: Obsidian Flavored Markdown https://help.obsidian.md/obsidian-flavored-markdown · Bases https://help.obsidian.md/bases/syntax · CLI https://help.obsidian.md/cli · Headless https://help.obsidian.md/headless · JSON Canvas https://jsoncanvas.org/
- Cursor Marketplace: https://cursor.com/marketplace/obsidian · Hermes Marketplace: https://hermes-agent.nousresearch.com/marketplace/obsidian
- Sürümler: https://github.com/obsidianmd/obsidian-skills/releases (son sürüm 1.2.3, 25 Kasım 2026)
- Issues: https://github.com/obsidianmd/obsidian-skills/issues
- Video: Haftanın Popüler Repoları, 23–29 Kasım 2026 bölümü (listenin 2. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W48 bölümü](../bolumler/2026-W48.md) videosu için hazırlandı: https://www.youtube.com/watch?v=qD5hwLwbUyM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
