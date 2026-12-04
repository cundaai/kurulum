---
repo: DeadInternetStudios/100x-engineer-skill
url: https://github.com/DeadInternetStudios/100x-engineer-skill
lisans: MIT
surum: v0.1.5 (2026-12-02)
readme_tarihi: 2026-12-03
dogrulama: denenmedi
bolum: trend-short/t2026-12-04-1
ozet: Claude Code, Cursor, Codex ve Pi için işi küçük bloklara bölüp her bloğu formal verification ile denetleyen, ikinci bir modelle inceleyip kanıtlı rapor yazan açık kaynak skill.
---

# 100x Engineer Skill — kurulum ve ilk örnek

> **Bu belge, README'nin 3 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

100x, coding agent'ın "neredeyse çalışıyor" dediği işi bitirmesi için yazılmış bir skill. README'ye göre Claude Code, Cursor, Codex ve Pi ile çalışır. Ona tek bir iş verirsin (uygulamana bir özellik eklemek ya da sıfırdan küçük bir uygulama kurmak gibi): önce işi tarif eden ayrıntılı bir prompt yazar, işi planlar, kurar ve en riskli parçayı test eder. İşi küçük bloklara böler, her blok için durum, geçiş, ön koşul, son koşul ve değişmezleri yazıp formal verification ile denetler, sonra blokların birlikte çalıştığını kontrol eder. İkinci bir model kodu ve ekranları turlar hâlinde inceler. Sonunda ekran görüntüleri, test sonuçları ve açık kalan maddelerle bir rapor gelir; `100x finish`, kanıtı olmayan bir madde varken raporu yazmayı reddeder. Doğrulama kayıtları repodaki `verify/ledger.tsv` dosyasında tutulur. Lisansı MIT; README durumu "beta" olarak gösteriyor.

## Gereksinimler

- Claude Code, Cursor, Codex ya da Pi.
- Node.js 22 ya da daha yeni.
- Ekran görüntüleri için Playwright; yoksa `100x browsers` kurar (kurulum belgesi).
- Windows'ta Git for Windows ile gelen `sh.exe` (kurulum belgesinin "On Windows" bölümü).
- README'ye göre kurulumdan sonra `/100x-setup`, kullandığın planı sorar (Claude Pro, Max ya da Ultra; OpenAI Go, Plus ya da Pro) ve hangi modelin kuracağını, hangisinin değerlendireceğini seçer. Küçük planda bunu söylersen hafif ayar açılır.

## Kurulum

README'nin kendisinde kurulum komutu yok: komutlar, sürüm dosyasının SHA-256 denetimiyle birlikte `docs/install.md` içindeki "Install a pinned release" bölümünde. Aşağıdakiler o bölümden olduğu gibi alındı (v0.1.5 için; yeni sürümde dosya adı ve özet değeri değişir, güncel hâlini o sayfadan al).

macOS ve Linux:

```bash
curl -fsSLO https://github.com/DeadInternetStudios/100x-engineer-skill/releases/download/v0.1.5/100x-engineer-skill-0.1.5.tgz &&
echo "94dcea793f2ad99b04c74bb62d2427b8c007a3f321e978975c89695528066c45  100x-engineer-skill-0.1.5.tgz" | shasum -a 256 -c - &&
npm install -g ./100x-engineer-skill-0.1.5.tgz &&
100x install
```

Denetim `100x-engineer-skill-0.1.5.tgz: OK` yazar; özet tutmazsa zincir durur ve hiçbir şey kurulmaz.

Windows, PowerShell:

```powershell
curl.exe -fsSLO https://github.com/DeadInternetStudios/100x-engineer-skill/releases/download/v0.1.5/100x-engineer-skill-0.1.5.tgz
if ((Get-FileHash .\100x-engineer-skill-0.1.5.tgz -Algorithm SHA256).Hash -eq '94dcea793f2ad99b04c74bb62d2427b8c007a3f321e978975c89695528066c45') { npm install -g .\100x-engineer-skill-0.1.5.tgz; if ($LASTEXITCODE -eq 0) { 100x install } } else { Write-Error 'The checksum does not match. Nothing was installed.' }
```

Skill'leri skills.sh üzerinden almak istersen önce aracı yukarıdaki gibi kur, sonra (README):

```bash
npx skills add DeadInternetStudios/100x-engineer-skill --skill '*' -g
100x install
```

Repoyu klonlayarak (README'ye göre reponun kendi test ettiği yol), repo klasöründe:

```bash
./scripts/install.sh --dry-run   # preview
./scripts/install.sh
```

Kurulum betiği yalnız sembolik bağ, birkaç küçük dosya ve klasör oluşturur; `100x doctor` sonucu denetler, `./scripts/install.sh --uninstall` kaldırır.

## İlk çalıştırma

1. Agent'ının içinde kurulumu tamamla:

```text
/100x-setup
```

2. Ona bir iş ver (README'nin örneği):

```text
/100x Let me compare any stock with the S&P 500 in my stock market research app
```

Claude Code ve Cursor skill'i `/` ile başlatır. Codex `$` kullanır (`$100x-setup`, `$100x`), Pi `/skill:` kullanır (`/skill:100x-setup`, `/skill:100x`). Gece bırakacağın işler için `/100x-overnight`, ilk görünüm için `/100x-mockup` var.

3. İş bitince 100x ekran görüntüleri, test sonuçları ve inceleme bulgularıyla bir özet yazar; ayrıntılı rapor projedeki `.100x/REPORT.html` dosyasındadır (README'deki örnek çıktı).

Doğrulamayı istemiyorsan isteğe `no verification` yaz ya da `100x config set verify.enabled false` çalıştır; rapor bu durumda hiçbir şeyin doğrulanmadığını söyler (README).

## Sık takılınan yerler

- Paket dosyadan kurulduğu için `npm update -g` yeni sürümü bulmaz: yeni sürümü aynı yolla, o sürümün özet değeriyle kurup `100x install`'ı yeniden çalıştır (kurulum belgesi).
- Windows'ta `%USERPROFILE%\.local\bin` klasörü, Windows ayarlarından eklenene kadar PATH'te değildir; `npm install -g` ile kurduysan `100x` zaten PATH'tedir (kurulum belgesi).
- skills.sh ile kopyalanan skill'ler `-g` olmadan kurulursa `100x install` onları görmez; skills aracı yalnız skill'leri kopyalar, `100x` aracını ayrıca kurmak gerekir (kurulum belgesi).
- Özet denetimi iki kez tutmazsa dosyayı çalıştırma, issue aç (kurulum belgesi).

## Bağlantılar

- Repo: https://github.com/DeadInternetStudios/100x-engineer-skill
- Kurulumun tamamı: https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/docs/install.md
- Plan ve kurulum ayarları: https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/docs/plans-and-setup.md
- Doğrulamanın ayrıntısı: https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/docs/verification.md
- Türkçe README: https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/i18n/README.tr.md
- Sürümler: https://github.com/DeadInternetStudios/100x-engineer-skill/releases (son sürüm v0.1.5, 2 Aralık 2026)
- Issues: https://github.com/DeadInternetStudios/100x-engineer-skill/issues
- Video: Haftanın Popüler Repoları, 4 Aralık 2026 Short'u

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-04-1 videosu için hazırlandı: https://www.youtube.com/shorts/9pSJtYVTAto. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
