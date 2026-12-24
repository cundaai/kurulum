---
repo: scenario-labs/skills
url: https://github.com/scenario-labs/skills
lisans: MIT
surum: skills-v0.64.0 (2026-12-14)
readme_tarihi: 2026-12-20
dogrulama: denenmedi
bolum: 2026-W52-2
ozet: Coding agent'lara Scenario MCP sunucusu üzerinden görsel, video, ses, doku ve 3B içerik ürettiren, ayrıca Blender, Unity ve Unreal gibi programları sürdüren skill koleksiyonu.
---

# Scenario Agent Skills — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bu skill'ler Claude Code, Cursor, Codex, Copilot ve README'ye göre 70'ten fazla başka agent'a, Scenario MCP sunucusu üzerinden içerik üretmeyi öğretiyor: görsel, video, ses, doku, skybox, 3B model ve özel eğitilmiş modeller. Oyun, eğlence ve her türlü yaratıcı iş için. Skill'ler doğru modeli seçiyor, harcamadan önce fiyatı gösteriyor, karakterleri ve marka öğelerini tutarlı tutuyor. Listenin sonundaki "expert tools" farklı çalışıyor: bilgisayarında kurulu ZBrush, Blender, Maya, 3ds Max, Unreal Engine, Unity, Godot, Roblox Studio ve After Effects'i süren skill takımları; bunlar Scenario MCP'yi değil, o programı ister. Lisansı MIT.

## Gereksinimler

- Node.js (`npx skills` aracı için).
- Skill okuyabilen bir coding agent.
- Scenario skill'leri için Scenario MCP sunucusuna bağlantı ve bir Scenario hesabı (OAuth ile oturum ya da API anahtarı). Scenario bir hizmet; kullanımı hesabına bağlı.
- Expert tools için ilgili programın bilgisayarında kurulu olması.

## Kurulum

Kurulum menüsünden seçerek (menü boş açılır, Enter'dan önce seç):

```bash
npx skills add scenario-labs/skills
```

Tek bir skill (temel `scenario` skill'i):

```bash
npx skills add scenario-labs/skills --skill scenario
```

README'de "Every Scenario skill, without the expert tools" başlıklı uzun komut bütün Scenario skill'lerini tek seferde kurar; rol ya da hedefe göre gruplanmış komutlar INSTALL.md'de. İncelenmiş bir sürüme sabitlemek için (commit'i bir sürüm etiketinden al):

```bash
npx skills@1.7.4 add scenario-labs/skills#<commit> --skill <name>
```

Scenario MCP sunucusunu Claude Code'a bağla:

```bash
claude mcp add --transport http scenario https://mcp.scenario.com/mcp
```

Başka bir MCP istemcisinde `https://mcp.scenario.com/mcp` adresini ekleyip Scenario hesabınla oturum aç ya da app.scenario.com/settings/api sayfasından aldığın API anahtarını kullan (anahtarı belgeye ya da repoya yazma). Ayrıntılı kurulum `scenario` skill'inde.

## İlk çalıştırma

Skill'ler kurulup MCP bağlandıktan sonra README'deki örnek prompt'lardan birini dene:

- "Generate four style-matched potion icons with transparent backgrounds for my RPG inventory"
- "Make a seamless brick texture, then upscale it to 2048 without breaking the tiling"
- "Turn this concept sketch into a 3D prop and let me preview it before I export the GLB"

Temel `scenario` skill'i bütün öbür skill'lerin dayandığı döngüyü anlatıyor: keşfet, şemaya bak, çalıştır, bekle, göster, indir.

## Sık takılınan yerler

- Menüdeki konu grupları komut satırından seçilemiyor; `--skill` yalnız tam skill adlarını eşliyor (vercel-labs/skills issue 992). Betikte ya da CI'da varsayılan komutu ya da INSTALL.md'deki bir rol komutunu `-y` ile çalıştır (README).
- Expert tools bir aile olarak kurulur, çünkü uzman skill'ler baş skill'in script'lerini kullanır: menüde "Expert tools" grubunu seç ya da ailenin README'sindeki komutu çalıştır.
- Blender eklentisinin yerel MCP sunucusu için `scenario-blender` skill'i ayrı repodan (scenario-labs/blender-plugin) kurulur.

## Bağlantılar

- Repo: https://github.com/scenario-labs/skills
- skills.sh sayfası: https://www.skills.sh/scenario-labs/skills
- Rol ve hedefe göre kurulum: https://github.com/scenario-labs/skills/blob/main/INSTALL.md
- Sürümler: https://github.com/scenario-labs/skills/releases (son sürüm skills-v0.64.0, 14 Aralık 2026)
- Issues: https://github.com/scenario-labs/skills/issues
- Video: Haftanın Popüler Repoları, 21–23 Aralık 2026 bölümü (listenin 8. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-2 bölümü](../bolumler/2026-W52-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=LA3G4YNf04A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
