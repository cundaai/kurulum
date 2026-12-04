---
repo: wshobson/agents
url: https://github.com/wshobson/agents
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-11-24
dogrulama: denenmedi
bolum: 2026-W49-3
ozet: Claude Code, Codex CLI, Cursor ve başka coding agent'lar için tek kaynaktan üretilen 93 plugin, yüzlerce agent, skill ve komut koleksiyonu.
---

# agents — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

AI coding araçları için hazır plugin, agent, skill ve komut koleksiyonu. Her bileşen bir kez, Markdown olarak Claude Code plugin biçiminde yazılır; `tools/adapters/` altındaki adapter'lar bunu Claude Code, OpenAI Codex CLI, Cursor, OpenCode, Antigravity CLI, GitHub Copilot ve Pi'nin okuduğu biçime çevirir. README'ye göre katalogda 93 plugin var (91'i yerel); yerel kaynakta 199 agent, 185 skill ve 103 komut bulunuyor. Plugin'ler Python ve JavaScript geliştirme, kod incelemesi, test, altyapı, güvenlik gibi işleri kapsıyor. Lisansı MIT; repoda sürüm etiketi yok, doğrudan ana daldan kurulur.

## Gereksinimler

- Kullandığın coding aracı (Claude Code, Codex CLI, Cursor, OpenCode, Antigravity CLI, GitHub Copilot ya da Pi). Hangi bileşenin çalıştığı araca ve kurulum yoluna göre değişir; README'deki capability matrix'e bak.
- Codex CLI için güncel bir sürüm.
- Yalnız skill kurmak için: GitHub CLI 2.90 ya da üstü (`gh skill`) veya Node.js ve npm (`npx skills`).
- Klondan kurulum için (OpenCode, Antigravity CLI, Copilot, Pi): uv, Python 3.12 ya da üstü ve GitHub CLI.

## Kurulum

Önce işine uygun bir plugin seç. README'nin önerdikleri: `python-development` (Python, Django, FastAPI, test, paketleme), `javascript-typescript`, `developer-essentials` (kod incelemesi, debug, Git, test kalıpları), `security-scanning`. Tam liste plugin kataloğunda.

**Claude Code** (komutlar Claude Code içinde yazılır; örnek Python plugin'i):

```text
/plugin marketplace add wshobson/agents
/plugin install python-development@claude-code-workflows
```

**Codex CLI** (terminalde):

```bash
codex plugin marketplace add wshobson/agents
codex plugin add python-development@claude-code-workflows
```

Codex'te yerel kurulum ile üretilmiş kopyalar arasında farklar var (8 KB sınırı için bölünen skill'ler gibi); seçmeden önce README'nin bağlantı verdiği Codex kurulum ayrıntılarına bak.

**Cursor**: README komut vermiyor; repodaki `.cursor-plugin/marketplace.json` kaydını ve `docs/harnesses.md` içindeki Cursor adımlarını izle.

**Yalnız tek bir skill** (plugin'in agent, komut ve hook'ları olmadan; kurarken aracını seçersin):

```bash
gh skill install wshobson/agents python-testing-patterns
npx skills add wshobson/agents --skill python-testing-patterns
```

**Klondan kurulum** (OpenCode, Antigravity CLI, GitHub Copilot ve Pi için):

```bash
gh repo clone wshobson/agents ~/agents
cd ~/agents
```

Sonra aracına uygun komutu çalıştır; her hedef dosyaları üretir ve bütün yerel plugin'leri o aracın kullanıcı ayarlarına bağlar:

```bash
make install-opencode
make install-antigravity
make install-copilot
make install-pi
```

## İlk çalıştırma

Claude Code'da Python plugin'ini kurduktan sonra Claude'dan görevin için Python agent'larını kullanmasını iste ya da plugin'in iskelet komutunu çalıştır:

```text
/python-development:python-scaffold Create a FastAPI service with tests
```

Diğer komutlar ve örnekler README'nin bağlantı verdiği kullanım rehberinde (docs/usage.md).

## Sık takılınan yerler

- Pi'deki agent'lar Pi'nin `subagent` eklentisini ya da uyumlu bir eklentiyi ister (README).
- Hangi aracın model eşlemesini, araç izinlerini ve hook'ları desteklediği araca göre değişir; capability matrix'e bakmadan bütün bileşenlerin her araçta çalışacağını varsayma.

## Bağlantılar

- Repo: https://github.com/wshobson/agents
- Plugin kataloğu: https://github.com/wshobson/agents/blob/main/docs/plugins.md
- Kullanım rehberi: https://github.com/wshobson/agents/blob/main/docs/usage.md
- Araç bazında kurulum (yerel kurulum, skill-only, global kurulum ve kaldırma): https://github.com/wshobson/agents/blob/main/docs/harnesses.md
- Mimari: https://github.com/wshobson/agents/blob/main/ARCHITECTURE.md
- Issues: https://github.com/wshobson/agents/issues
- Video: Haftanın Popüler Repoları, 2–4 Aralık 2026 Cuma bölümü (listenin 2. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-3 bölümü](../bolumler/2026-W49-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=_J1YrJsOimE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
