---
repo: gastownhall/beads
url: https://github.com/gastownhall/beads
lisans: MIT
surum: v1.3.4 (2026-11-04)
readme_tarihi: 2026-12-01
dogrulama: denenmedi
bolum: 2026-W49-3
ozet: Coding agent'lara Markdown planlar yerine bağımlılıkları bilen, Dolt tabanlı kalıcı bir görev ve hafıza grafiği veren CLI aracı (bd).
---

# beads — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Beads (`bd` komutu), AI agent'lar için dağıtık, grafik tabanlı bir issue takipçisi. Agent'lara kalıcı ve yapılı bir hafıza verir: dağınık Markdown planların yerine bağımlılıkları bilen bir görev grafiği kurar, böylece agent uzun işlerde bağlamı kaybetmez. Depolama Dolt üzerinde (sürüm kontrollü SQL veritabanı, hücre düzeyinde birleştirme, dallanma, Dolt remote'larıyla eşitleme). JSON çıktı, bağımlılık takibi, engeli kalmamış işi kendiliğinden bulma, çakışmayı önleyen hash tabanlı kimlikler (`bd-a1b2`) ve eski kapanmış görevleri özetleyen sıkıştırma (compaction) var. macOS, Linux, Windows ve FreeBSD'de çalışır. Lisansı MIT.

## Gereksinimler

- macOS, Linux, Windows ya da FreeBSD.
- Kurulum yoluna göre Homebrew ya da Node.js ve npm (aşağıda).
- Git şart değil: Beads git olmadan da çalışır; git bağlantısı (hook'lar, repo bulma, kimlik) isteğe bağlı.

## Kurulum

Beads bir kez kurulup her yerde kullanılan bir CLI'dır; bu repoyu kendi projene klonlaman gerekmez.

```bash
brew install beads           # macOS / Linux (recommended)
npm install -g @beads/bd     # Node.js users
```

README'nin hızlı başlangıcındaki kurulum betiği:

```bash
# Install beads CLI (system-wide - don't clone this repo into your project)
curl -fsSL https://raw.githubusercontent.com/gastownhall/beads/main/scripts/install.sh | bash
```

Diğer yollar (go install, kaynaktan derleme, Windows, Arch AUR) `docs/getting-started/installation.md` içinde. Elle indirdiğin hazır dosyayı ilk çalıştırmadan önce sürümdeki `checksums.txt` ile doğrula; kurulum betikleri bunu kendisi yapar.

## İlk çalıştırma

Kendi projende başlat:

```bash
cd your-project
bd init
```

`bd init` varsayılan olarak `AGENTS.md` dosyasını oluşturur ya da günceller ve projeye Claude Code, Codex ve Cursor entegrasyonlarını kurar (`--skip-agents` ya da `--stealth` verirsen kurmaz). Agent'ına daha zengin talimat kurmak istersen (isteğe bağlı):

```bash
bd setup codex    # Codex CLI - installs skill, AGENTS.md guidance, and hooks
bd setup claude   # Claude Code - installs hooks/settings
bd setup factory  # Factory.ai Droid - creates/updates AGENTS.md
```

Desteklenen entegrasyonların listesi için `bd setup --list`. Temel komutlar (README tablosu): `bd ready` engeli kalmamış görevleri listeler, `bd create "Title" -p 0` P0 görev açar, `bd update <id> --claim` görevi üzerine alır, `bd dep add <child> <parent>` görevleri bağlar, `bd show <id>` ayrıntı ve geçmişi gösterir, `bd prime` agent'a iş akışı bağlamını ve kalıcı hafızayı yazdırır, `bd remember "a project insight"` proje bilgisini saklar.

Git olmadan deneme (README örneği; `BEADS_DIR` veritabanı klasörünü gösterir, `--stealth` bd'nin git işlemlerini kapatır):

```bash
# Initialize without git
export BEADS_DIR=/path/to/your/project/.beads
bd init --quiet --stealth

# All core commands work with zero git calls
bd create "Fix auth bug" -p 1 -t bug
bd ready --json
bd update bd-a1b2 --claim
bd prime
bd close bd-a1b2 "Fixed"
```

## Sık takılınan yerler

- Sürüm yükseltmek yalnız dosyayı değiştirmek değil. README'nin kısa özeti: uzak veritabanını mevcut `bd` ile eşitle, `bd export --all` ile yedek al, dosyayı yükselt, sonra `bd info --whats-new`, `bd hooks install` ve `bd version` çalıştır. Şema geçişi olan bir yükseltmede yalnız bir klon `bd migrate schema` ve `bd dolt push` çalıştırır, diğerleri `bd bootstrap` yapar; ayrıntı yükseltme rehberinde.
- `.beads/.env` dosyası komut ya da kimlik bilgisi hedefi ayarlarını kabul etmez (yalnız `BEADS_*`, `BD_*` ve iki Dolt remote kimlik değişkeni); bunları shell ortamında ya da kullanıcı ayarında tanımla. Bu dosyadaki `$VAR` biçimli değerler doldurulmaz, uyarıyla yok sayılır.
- `--stealth` Dolt ağ eşitlemesini durdurmaz; onun için `dolt.local-only: true` ayarı gerekir.
- Windows'ta antivirüs yanlış alarmı için `docs/reference/antivirus.md`.

## Bağlantılar

- Repo: https://github.com/gastownhall/beads
- Belgeler: https://beads.gascity.com
- Kurulum rehberi: https://github.com/gastownhall/beads/blob/main/docs/getting-started/installation.md
- Agent ve IDE kurulumu: https://github.com/gastownhall/beads/blob/main/docs/getting-started/ide-setup.md
- Yükseltme rehberi: https://beads.gascity.com/getting-started/upgrading
- Sürümler: https://github.com/gastownhall/beads/releases (son sürüm v1.3.4, 4 Kasım 2026)
- Issues: https://github.com/gastownhall/beads/issues
- Video: Haftanın Popüler Repoları, 2–4 Aralık 2026 Cuma bölümü (listenin 4. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-3 bölümü](../bolumler/2026-W49-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=_J1YrJsOimE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
