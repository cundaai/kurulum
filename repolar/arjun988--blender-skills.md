---
repo: arjun988/blender-skills
url: https://github.com/arjun988/blender-skills
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-07
dogrulama: denenmedi
bolum: 2026-W51
ozet: Claude Code, Cursor, Kiro ve Codex'e Blender'da modelleme, malzeme, ışık ve dışa aktarma yaptıran 95 skill'lik paket; işi Blender MCP üzerinden doğrudan Blender'da yürütür.
---

# blender-skills — kurulum ve ilk örnek

> **Bu belge, README'nin 7 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Blender Skills, coding agent'ına (Claude Code, Cursor, Kiro, Codex) Blender için 95 uzman skill ekler: modelleme, retopoloji, UV, malzeme, ışık, sahne kurma, oyun motoruna dışa aktarma, sanat tarzları ve korku temalı paketler. `blender-director` skill'i isteğini okur ve hangi skill'lerin hangi sırayla çalışacağını kendisi seçer. Skill'ler Blender'ı bir eğitim anlatısıyla değil, Blender MCP üzerinden doğrudan açık Blender'da çalıştırır. Lisansı MIT.

## Gereksinimler

- Kurulu ve açık bir Blender.
- Coding agent'lardan biri: Claude Code, Cursor, Kiro ya da Codex.
- Blender MCP için `uv` ve Blender'a kurulan BlenderMCP eklentisi (https://github.com/ahujasid/blender-mcp).
- Repoyu indirmek için `git`.

## Kurulum

README'ye göre Anthropic'teki marketplace kaydı incelemede; o zamana dek doğrudan GitHub'dan kurulur.

Claude Code:

```bash
git clone https://github.com/arjun988/blender-skills.git
cp -r blender-skills/.claude/skills /path/to/your/project/.claude/skills/
```

Cursor (Windows, PowerShell):

```powershell
git clone https://github.com/arjun988/blender-skills.git
Copy-Item -Recurse -Force "blender-skills\.claude\skills\*" ".cursor\skills\"
```

Kiro (skill klasörlerini Kiro'nun skill klasörüne kopyala, sonra Kiro'yu yeniden başlat):

```bash
cp -r blender-skills/.claude/skills/* /path/to/kiro/skills/
```

Codex:

```bash
cp -r blender-skills/.claude/skills/* /path/to/codex/skills/
# or: ln -s /path/to/blender-skills/.claude/skills /path/to/codex/skills/blender-skills
```

Blender MCP'yi bağla (README'deki dört adım):

1. `uv`'yi kur (https://docs.astral.sh/uv/getting-started/installation/).
2. BlenderMCP eklentisini Blender'a kur.
3. Blender'da yan panel `N` → **BlenderMCP** → **Connect to Claude**.
4. Agent'ını yeniden başlat: Cursor `.cursor/mcp.json`, Claude Code `.mcp.json` dosyasını kullanır.

Ayrıntılı kılavuz: repodaki `docs/BLENDER_MCP_SETUP.md`.

## İlk çalıştırma

Blender açıkken ve MCP bağlıyken agent'a isteğini düz cümleyle yaz; `blender-director` yönlendirmeyi yapar. README'deki örnekler:

```
"Build a game-ready sci-fi rifle for Unreal Engine, 3k tris, realistic PBR"
→ blender-director → hard-surface → uv-workflow → materials → asset-optimization → export-pipeline
```

```
"Match this reference — industrial spaceship, analyze first then build in Blender"
→ blender-director → reference-image-match
  → Camera match → Geometry tiers → Materials → Lighting → Screenshot comparison loop
```

İkinci örnekte bir fotoğraf ya da konsept çizim eklersin; agent önce görseli inceler, sonra Blender'da kurar ve ekran görüntüsüyle karşılaştırarak düzeltir.

## Bağlantılar

- Repo: https://github.com/arjun988/blender-skills
- Belgeler ve hızlı başlangıç: https://blender-skills.vercel.app · https://blender-skills.vercel.app/getting-started/
- Skill listesi: repodaki `SKILLS_GUIDE.md`
- BlenderMCP eklentisi: https://github.com/ahujasid/blender-mcp
- Issues: https://github.com/arjun988/blender-skills/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51 bölümü](../bolumler/2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=BwmwCLxhRsc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
