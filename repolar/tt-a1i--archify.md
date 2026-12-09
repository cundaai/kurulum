---
repo: tt-a1i/archify
url: https://github.com/tt-a1i/archify
lisans: Apache-2.0
surum: v3.3.5 (2026-12-06)
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: trend-short/t2026-12-08-4
ozet: Bir fikri, planı ya da kod tabanını Claude Code, Codex, Cursor gibi agent'larla etkileşimli HTML diyagrama ya da tek sayfalık cevaba çeviren açık kaynak agent skill.
---

# Archify — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Archify, AI agent'ına anlattığın bir fikri, soruyu ya da planı keşfedip özelleştirebileceğin ve paylaşabileceğin etkileşimli bir HTML sayfasına çeviren bir agent skill'dir. README'ye göre 10 diyagram türü, 4 stilde tek sayfalık cevaplar, Architecture Diagnosis, 1080p videolu anlatımlar ve PR/MR anlatımları sunar. Bir repo verirsen kaynağa dayalı mimari diyagram çıkarır; Architecture Diagnosis bağımlılık döngüleri gibi bulguları diyagramdaki bileşenlerin üstünde gösterir. Repo şart değildir, yalnız bir tarifle başlanabilir. Cursor, Claude Code, Codex CLI ve OpenCode ile çalışır. Archify ücretsiz ve açık kaynaktır; README, üçüncü tarafların çevrim içi hizmetlerinin ve ücretli planlarının Archify'ı temsil etmediğini yazar. Lisansı Apache-2.0.

## Gereksinimler

- Desteklenen bir agent: Cursor, Claude Code, Codex CLI, OpenCode (ayrıca GitHub Copilot ve Devin için de kurulum hedefi var).
- Komutla kurulum için Node.js (`npx` ile `skills` aracı çalışır).
- Claude.ai'de kullanım sandbox'ta Node.js erişimine bağlıdır (README'deki tablo).

## Kurulum

Agent'ına şunu yapıştır (README):

```text
Install Archify for me by reading https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt
```

Ya da komut satırından, soru sormadan. Yalnız Cursor için:

```bash
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent cursor --global --copy --yes
```

Beş agent birden için:

```bash
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent cursor --agent codex --agent claude-code --agent opencode --agent github-copilot --agent devin --global --copy --yes
```

`--agent` değerleri: `cursor`, `codex`, `claude-code`, `opencode`, `github-copilot`, `devin`. `--copy` skill'i sembolik bağ yerine kopyalar. Kurmadan denemek için:

```bash
npx skills use tt-a1i/archify@archify --agent codex
```

Kurulum yerleri (README'deki tablo): Claude Code için `~/.claude/skills/` ya da `.claude/skills/`; Codex CLI için `~/.agents/skills/` ya da `.agents/skills/`; opencode için `~/.config/opencode/skills/`, `.opencode/skills/` ya da `.agents/skills/`. Claude.ai'de `archify.zip` dosyası Settings → Capabilities → Skills altından yüklenir.

## İlk çalıştırma

1. Repo gerekmeden bir tarifle başla (README):

```text
Use Archify to draw: Browser -> API -> Redis cache -> PostgreSQL fallback.
```

2. Kaynağa dayalı diyagram için bir repoyu açıp sor:

```text
Analyze this repository, then use archify to create a high-level runtime architecture diagram.
Show 8–12 core components, one primary path, external dependencies, and trust boundaries.
Put supporting detail in cards instead of adding more edges.
```

3. Sohbette düzelt: `add Redis`, `move auth to the left`, `highlight the rollback path` gibi isteklerle devam et.
4. Kod analizi için:

```text
Use archify Code Analysis on this repository: show module coupling, dependency cycles and hotspots.
```

Diagnosis yalnız sen evet dersen başlar ve kurulu skill'den çalışır, ek kurulum istemez.

## Sık takılınan yerler

- Varsayılan kurulum `archify-pr` eşlikçisini de kurar: önemli diff'lerde PR hazırlarken diyagram önerir. Önerileri kapatmak için agent'ın genel kurallar dosyasına `[archify pr: on-demand]` ekle; tamamen kaldırmak için `npx -y skills@latest remove archify-pr --agent cursor --global --yes` (README).
- Archify yalnız hatırlatma göstermek için sabit bir sürüm bildirimini okuyabilir, güncellemeyi kendisi indirmez. Ağı kapatmak için `ARCHIFY_UPDATE_CHECK_DISABLED=1`, sayfadaki bildirimi kapatmak için `--no-update-notice` ya da `ARCHIFY_UPDATE_NOTICE_DISABLED=1` (README).
- Sürüm bildirimlerini almak için yıldız yetmez; GitHub'da Watch → Custom → Releases seç (README).

## Bağlantılar

- Repo: https://github.com/tt-a1i/archify
- Site ve canlı örnekler: https://archify.si · agent seçici: https://archify.si/start.html?agent=cursor&type=architecture
- Agent ile diyagram rehberi: https://archify.si/agent-diagrams
- Sürümler: https://github.com/tt-a1i/archify/releases (son sürüm v3.3.5, 6 Aralık 2026) · değişiklik günlüğü: https://github.com/tt-a1i/archify/blob/main/CHANGELOG.md
- Issues: https://github.com/tt-a1i/archify/issues
- Video: Haftanın Popüler Repoları, Archify Short'u (8 Aralık 2026)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-08-4 videosu için hazırlandı: https://www.youtube.com/shorts/7iS9qZUQSho. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
