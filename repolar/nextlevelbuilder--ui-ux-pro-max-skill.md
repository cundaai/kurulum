---
repo: nextlevelbuilder/ui-ux-pro-max-skill
url: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
lisans: MIT
surum: v2.15.0 (2026-08-13)
readme_tarihi: 2026-12-05
dogrulama: denenmedi
bolum: trend-short/t2026-12-07-5
ozet: Claude Code, Cursor, Codex gibi coding agent'lara projeye uygun bir design system çıkarıp arayüzü buna göre yazdıran açık kaynak UI/UX skill'i.
---

# ui-ux-pro-max-skill — kurulum ve ilk örnek

> **Bu belge, README'nin 5 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

UI UX Pro Max, AI asistanına (coding agent) tasarım bilgisi ekleyen bir skill. Bir arayüz istediğinde (örneğin "SaaS ürünüm için bir landing page yap") ürün türüne ve isteğe bakıp önce eksiksiz bir design system çıkarır: uygun stil, renk paleti, yazı tipi, efektler ve "yapılmaması gerekenler" listesi. Sonra arayüzü bu kurallarla yazar ve teslimden önce sık yapılan UI/UX hatalarına karşı denetler. README'ye göre 194 sektöre özel kural var. HTML + Tailwind (varsayılan), React, Next.js, Vue, Angular, Laravel, Svelte, SwiftUI, Jetpack Compose, React Native, Flutter gibi pek çok stack için ayrı yönergeler içerir. Var olan bir uygulamaya yeni tema uygulamak için de kullanılabilir. Claude Code, Cursor, Windsurf, Codex CLI, Gemini CLI, GitHub Copilot, Kiro, OpenCode ve daha birçok agent'ı destekler. Lisansı MIT.

## Gereksinimler

- Desteklenen bir AI asistanı (Claude Code, Cursor, Windsurf, Codex CLI, Gemini CLI, GitHub Copilot, Kiro, Roo Code, OpenCode, Antigravity…).
- Python 3.x: skill'in arama betiği için gerekir. Yalnız standart kütüphaneyi kullanır; README'ye göre betikler bir şey kurmaz ve ağa bağlanmaz. Kurulu mu diye bak:

```bash
python3 --version
```

  Yoksa python.org'dan ya da işletim sisteminin paket yöneticisiyle (Homebrew, apt, winget) kendin kur. README açıkça yazıyor: agent'lar bilgisayarına yazılım kurmaz, sana sorar.
- CLI yoluyla kuracaksan Node.js ve npm (`npm install -g` için). README Node sürümü belirtmiyor.
- GitHub CLI yolunu seçersen `gh`.

## Kurulum

README üç yol veriyor. Birini seçmen yeterli.

**1. Claude Code'un plugin marketplace'i** (Claude Code içinde iki komut):

```
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

**2. GitHub CLI ile:**

```bash
gh skill install nextlevelbuilder/ui-ux-pro-max-skill .claude/skills/ui-ux-pro-max
```

**3. Kendi CLI'ı ile (README'nin önerdiği yol):** önce CLI'ı kur, sonra proje klasöründe kullandığın asistanı seç.

```bash
# Install CLI globally
npm install -g ui-ux-pro-max-cli

# Go to your project
cd /path/to/your/project
```

Asistana göre `init` satırlarından bazıları (README'deki tam listede 27 seçenek var):

```bash
uipro init --ai claude      # Claude Code
uipro init --ai cursor      # Cursor
uipro init --ai copilot     # GitHub Copilot
uipro init --ai codex       # Codex CLI
uipro init --ai gemini      # Gemini CLI
uipro init --ai all         # All assistants
```

npm paketinin adı `ui-ux-pro-max-cli`, kurduğu komut `uipro`. README'ye göre eski `uipro-cli` paketi güncel değil, kullanılmamalı.

Skill'i bütün projelerde kullanmak için `--global` ekle (Claude Code için `~/.claude/skills/` altına kurar):

```bash
uipro init --ai claude --global   # Install to ~/.claude/skills/
```

Dosya yazmadan ne yapacağını görmek için `uipro init --dry-run`; skill dosyalarını tazelemek için `uipro update`; kaldırmak için `uipro uninstall`.

## İlk çalıştırma

1. Kurduğun proje klasörünü asistanında aç.
2. Claude Code, Cursor, Codex CLI, Gemini CLI, GitHub Copilot gibi "Skill Mode" destekleyen asistanlarda ayrı bir komut gerekmez; arayüzle ilgili bir istek yazınca skill kendiliğinden devreye girer. README'nin örneği:

```
Build a landing page for my SaaS product
```

3. Kiro, Roo Code ve KiloCode'da (Workflow Mode) slash komutuyla çağır:

```
/ui-ux-pro-max Build a landing page for my SaaS product
```

4. Trae'de önce SOLO kipine geç (README notu).

README'deki başka örnek istekler: "Create a dashboard for healthcare analytics", "Design a portfolio website with dark mode", "Build a fintech banking app with dark theme". İstediğin stack'i istekte belirt; belirtmezsen HTML + Tailwind kullanılır.

Var olan bir uygulamaya tema uygulamak için README uzun bir hazır istek veriyor ("Use the ui-ux-pro-max skill to retheme my existing React app. Target style: Minimalism & Swiss Style. …"); hedef stili `src/ui-ux-pro-max/data/styles.csv` içindeki katalogdan seçebilirsin. README'nin uyarısı: arama sonuçları yön gösterir, uygulamanı kendiliğinden yeniden yazmaz.

Design system'i doğrudan betikle görmek de mümkün; uzun alanların kesilmeden gelmesi için README `--json` öneriyor:

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "SaaS" --domain style --json
```

## Sık takılınan yerler

README'nin sorun giderme bölümünden:

- `uipro: unknown command 'uninstall'` ya da `'update'` hatası: kurulu CLI eski. Güncelleyip yeniden dene:

```bash
npm install -g ui-ux-pro-max-cli@latest
uipro uninstall
```

- `uipro uninstall` "No installed AI skill directories detected" diyorsa: komutu skill'i kurduğun proje klasöründe çalıştır, genel kurulum içinse `uipro uninstall --global` kullan ya da klasörü elle sil (örneğin Claude Code için `rm -rf .claude/skills/ui-ux-pro-max`).
- Claude marketplace kurulumu "Zip file contains a symbolic link" hatası verirse: README'ye göre v2.5.1 öncesi sürümlerde bilinen bir sorun; CLI ile kur:

```bash
npm install -g ui-ux-pro-max-cli
uipro init --ai claude
```

- `npm install -g ui-ux-pro-max-cli` izin hatası verirse: bir Node sürüm yöneticisi kullan ya da genel kurulum yapmadan çalıştır:

```bash
npx ui-ux-pro-max-cli init --ai claude
```

- Design system komutlarında "Python not found": Python 3.x'i kendin kur (agent kurmaz, sana sorar).
- Design system çıktısında alanlar kesik görünüyorsa: okunabilir çıktı uzun alanları 300 karakterde keser; `--json` ile tam veri gelir.

## Bağlantılar

- Repo: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- Site: https://www.uupm.cc/
- npm paketi: `ui-ux-pro-max-cli`
- Stil kataloğu: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/src/ui-ux-pro-max/data/styles.csv
- Sürümler: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/releases (son sürüm etiketi v2.15.0, 13 Ağustos 2026)
- Issues: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-07-5 videosu için hazırlandı: https://www.youtube.com/shorts/zbjC26MZLYY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
