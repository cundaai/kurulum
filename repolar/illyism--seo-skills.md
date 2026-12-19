---
repo: Illyism/seo-skills
url: https://github.com/Illyism/seo-skills
lisans: MIT
surum: v1.5.2 (2026-12-14)
readme_tarihi: 2026-12-14
dogrulama: denenmedi
bolum: trend-short/t2026-12-18-4
ozet: Claude Code, Cursor, Codex ve benzeri coding agent'lara teknik SEO, Search Console ve anahtar kelime işlerini öğreten 32 açık kaynak skill.
---

# seo-skills — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

seo-skills, coding agent'lar için 32 SEO skill'inden oluşan MIT lisanslı bir koleksiyon. Her skill agent'ına tekrarlanabilir bir SEO ya da yapay zekâ araması (GEO/AEO) işini öğretiyor: teknik ve sayfa içi SEO denetimi, Google Search Console'da sıralamaya yakın sayfalar, Ahrefs ve DataForSEO ile anahtar kelime ve SERP araştırması, iç bağlantı, rakip karşılaştırma sayfaları, bağlantı kazanma ve içerik yenileme. README'ye göre her iş bir rapor dosyasıyla değil, repoda bir diff, yeni bir sayfa ya da birleştirmeye hazır bir pull request ile bitiyor.

## Gereksinimler

- Skill'leri okuyabilen bir agent: Claude Code, Cursor, Codex, Antigravity, OpenCode, Windsurf, Cline ya da Roo Code. Claude Code plugin olarak kurmak için Claude Code 2.1.275 ya da üstü.
- `npx` ile kurmak için Node.js.
- ChatGPT, Claude.ai, Perplexity ya da Grok'ta kurulum yok; skill'in Markdown metni il.ly/skills sitesinden kopyalanıp yapıştırılır.
- Bazı skill'ler dış hizmet kullanır (Google Search Console, Ahrefs, DataForSEO); bunların hesabı ve anahtarı sende olmalı.

## Kurulum

`npx skills` ile (Claude Code, Cursor, Codex, Antigravity, OpenCode, Windsurf):

```bash
# All 32 SEO skills
npx skills add Illyism/seo-skills

# One skill
npx skills add Illyism/seo-skills --skill seo-autopilot

# List all available skills
npx skills add Illyism/seo-skills --list
```

Claude Code içinde plugin olarak:

```text
/plugin install illyism-seo-skills --marketplace Illyism/seo-skills
```

Belirli bir agent için: Claude Code'a `npx skills add Illyism/seo-skills -a claude-code` (`.claude/skills/` ya da `~/.claude/skills/`), Cursor'a `npx skills add Illyism/seo-skills -a cursor`.

## İlk çalıştırma

README'ye göre her skill tek bir `SKILL.md` dosyasından oluşan bir klasör; agent açılışta yalnız ad ve açıklamayı okur, isteğin bir skill'e uyduğunda dosyanın tamamını açar. Yani ayrı bir komut yok: kurduktan sonra agent'ına sitenin SEO'suyla ilgili işi yazman yeterli. Hangi skill'lerin olduğunu görmek için `npx skills add Illyism/seo-skills --list` ya da il.ly/skills kataloğu. README tek tek adımlı bir "ilk görev" örneği vermiyor.

## Bağlantılar

- Repo: https://github.com/Illyism/seo-skills
- Web katalog: https://il.ly/skills
- Agent Skills belirtimi: https://agentskills.io
- Sürümler: https://github.com/Illyism/seo-skills/releases (son sürüm v1.5.2, 14 Aralık 2026)
- Issues: https://github.com/Illyism/seo-skills/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-18-4 videosu için hazırlandı: https://www.youtube.com/shorts/52XW2kCdbgM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
