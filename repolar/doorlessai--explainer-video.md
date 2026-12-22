---
repo: doorlessai/explainer-video
url: https://github.com/doorlessai/explainer-video
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-21-3
ozet: Coding agent'ına tek prompttan, 100'den fazla popüler YouTube tarzında Three.js ve Canvas koduyla çizilmiş sesli anlatım videosu yaptıran skill.
---

# Explainer Video — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Explainer Video, Claude Code, Codex, Google Antigravity ve Cursor için bir skill. Tek bir prompt yazarsın, 100'den fazla popüler YouTube anlatım kanalından esinlenen tarzlardan birini seçersin; sesli, altyazılı ve efektli 1080p MP4 çıkar. README'ye göre toplam 132 şablon var: 100'den fazlası anlatım kanallarından esinlenen tarzlar, 32'si SaaS 3D tanıtımları, CLI demoları ve Shorts için. Görüntüler yapay zekâ ile üretilmiş video değil; Three.js, WebGL ve Canvas koduyla, bilgisayarında çizilir. README ücretli görsel ya da video API anahtarı gerekmediğini söylüyor. Lisansı MIT.

## Gereksinimler

- Claude Code, OpenAI Codex, Google Antigravity ya da Cursor.
- Node.js ve npm (elle kurulumda `npm install` için; skills.sh yolu için `npx`).
- Git (elle kurulumda).

## Kurulum

**Agent'ına tek prompt göndererek** (README'deki metin olduğu gibi):

```text
Help me install https://github.com/doorlessai/explainer-video — clone it, run npm install, connect skills/explainer-video, and read SKILL.md.
```

**Ya da skills.sh ile tek komut:**

```bash
npx skills add doorlessai/explainer-video
```

**Elle kurulum:**

```bash
# One-line CLI install via skills.sh (Claude Code / Codex / Cursor / Antigravity)
npx skills add doorlessai/explainer-video

# Or manual full-engine clone
git clone https://github.com/doorlessai/explainer-video.git
cd explainer-video
npm install

# Google Antigravity (loads Skill + Explainer Studio side-pane + director agent)
agy plugin install .

# Claude Code
ln -s "$PWD/skills/explainer-video" ~/.claude/skills/explainer-video

# OpenAI Codex / Cursor
ln -s "$PWD/skills/explainer-video" ~/.codex/skills/explainer-video
```

## İlk çalıştırma

Agent'ına istediğin filmi anlat. README'deki iki örnek prompt:

```text
Using explainer-video, create a 25-second 16:9 film in the wealth-scale-skyscraper style comparing $1M vs $1B in physical height, with narration, captions, Foley, and -14 LUFS 1080p MP4 output.
```

```text
Using explainer-video, read the core highlights of my project and direct a 20-second 16:9 3D product launch film in the saas-spatial-tour or macbook-3d-showcase style, export 1080p MP4.
```

Tarzların canlı önizlemesi ve her tarzın prompt'u projenin sayfasında.

## Bağlantılar

- Repo: https://github.com/doorlessai/explainer-video
- Tarzlar ve canlı önizleme: https://doorlessai.github.io/explainer-video/
- Issues: https://github.com/doorlessai/explainer-video/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-21-3 videosu için hazırlandı: https://www.youtube.com/shorts/6biUBHiEIL4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
