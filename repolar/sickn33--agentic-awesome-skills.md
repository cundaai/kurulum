---
repo: sickn33/agentic-awesome-skills
url: https://github.com/sickn33/agentic-awesome-skills
lisans: MIT
surum: v23.1.0 (2026-12-22)
readme_tarihi: 2026-12-22
dogrulama: denenmedi
bolum: 2026-W52-2
ozet: Claude Code, Codex, Cursor ve Gemini CLI gibi coding agent'larına kurulabilen 3.913'ten fazla hazır skill ve bunları agent'ın aramasını sağlayan AAS Core.
---

# Agentic Awesome Skills — kurulum ve ilk örnek

> **Bu belge, README'nin 22 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Ayrıntılar reponun docs/users/getting-started.md belgesinden (23 Aralık 2026'da okundu).

## Ne işe yarar

Agentic Awesome Skills (AAS, eski adı Antigravity Awesome Skills), coding agent'lar için 3.913'ten fazla kurulabilir skill'den oluşan bir kütüphane. Her skill bir `SKILL.md` dosyası: agent'a bir işi tekrar edilebilir biçimde nasıl yapacağını anlatıyor; pull request incelemekten veritabanı geçişi planlamaya kadar. Katalog konulara göre taranabiliyor, tek tek skill'ler GitHub CLI ile belirli bir sürüme sabitlenerek kurulabiliyor. AAS Core, Codex ya da Claude Code'un kataloğu kendi içinde aramasını, seçtiği skill'lerin planını önizlemesini sağlıyor; uzak bir MCP sunucusuyla kataloğa salt okunur erişim de var. README Codex, Claude Code, Cursor, Gemini CLI, GitHub Copilot, Kiro, OpenCode ve T3 Code gibi araçları listeliyor. Lisans: özgün kod MIT, özgün yazılar CC BY 4.0; dışarıdan alınan skill'lerde kendi koşulları geçerli.

## Gereksinimler

- Kullandığın bir coding agent (Codex, Claude Code, Cursor, Gemini CLI…).
- Tek skill kurmak için GitHub CLI ve `gh skill` komutu (README).
- AAS Core için Git 2.25+ ve Node.js 22+ (getting-started belgesi). npm üzerinden `aas_core` yayını kalıcı olarak kapalı; dağıtım GitHub Releases üzerinden.

## Kurulum

Tek bir skill'i önizle ve kur (README'nin örneği Codex'e kullanıcı kapsamında, v23.1.0 sürümüne sabitli):

```sh
gh skill preview sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md@v23.1.0
gh skill install sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md --agent codex --scope user --pin v23.1.0
```

Sabitlenmiş bir skill'i güncellemek için yeni sürüm etiketiyle önizle ve kurulumu o etiketle tekrarla. Başka agent'lar, ZIP indirme ve git kopyası için README'deki installation and update guide bağlantısına bak.

AAS Core için sürüm kopyasını hazırla (getting-started belgesi; tekrarlanabilir kurulum için `main` yerine bir sürüm etiketi kullan):

```bash
AAS_SOURCE="$HOME/.local/share/aas-source"
git clone --depth 1 --branch main https://github.com/sickn33/agentic-awesome-skills.git "$AAS_SOURCE"
git -C "$AAS_SOURCE" rev-parse HEAD
npm --prefix "$AAS_SOURCE" ci --omit=dev --ignore-scripts
```

Sonra Codex için docs/users/codex-cli-skills.md, Claude Code için docs/users/claude-code-skills.md belgesindeki altı adımı izle.

## İlk çalıştırma

1. Kurduğun skill'i agent'ında bir gerçek işte dene. README'nin AAS Core örnek sorusu: "Which skill should I use for an accessibility audit of my website?"
2. AAS Core'u bağladıysan agent'ın seçtiği skill kimliklerini `aas-stack.json` dosyasında incele, manifest'i doğrula ve planı önizle. Kurulumun neyi değiştireceğini görmek için README'deki komut:

```sh
node "$AAS_SOURCE/tools/bin/aas.js" stack install-preview
```

3. getting-started belgesindeki aşamalar: bağlan (arama ve okuma skill'i ve katalog sürümünü döndürmeli), seç, önizle, kullan. Bir denetim başarısız olursa devam etmeden önce bildirilen hatayı çöz.

## Sık takılınan yerler

- Belgeye göre skill seçimini agent yapar; AAS Core katalog erişimi, doğrulama ve plan önizlemesi sağlar, "apply" ve geri alma adımları hâlâ deneysel.
- 3.913 skill'in hepsini birden kurmak yerine işine yarayanları seç; dışarıdan alınan skill'lerin lisansı ayrı.

## Bağlantılar

- Repo: https://github.com/sickn33/agentic-awesome-skills
- Site: https://aaskills.tech/
- Başlangıç belgesi: https://github.com/sickn33/agentic-awesome-skills/blob/main/docs/users/getting-started.md
- Sürümler: https://github.com/sickn33/agentic-awesome-skills/releases (son sürüm v23.1.0, 22 Aralık 2026)
- Issues: https://github.com/sickn33/agentic-awesome-skills/issues
- Video: Haftanın Popüler Repoları, 21–23 Aralık 2026 bölümü (listenin 2. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-2 bölümü](../bolumler/2026-W52-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=LA3G4YNf04A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
