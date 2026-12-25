---
repo: pbakaus/impeccable
url: https://github.com/pbakaus/impeccable
lisans: Apache-2.0
surum: skill-v4.13.20 (2026-12-21)
readme_tarihi: 2026-12-20
dogrulama: denenmedi
bolum: trend-short/t2026-12-23-6
ozet: Coding agent'lara tasarım sözcükleri, denetim komutları ve yapay zekâya özgü tekdüze arayüz kalıplarını yakalayan bir dedektör kazandıran skill paketi.
---

# Impeccable — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Impeccable, yapay zekâ agent'larıyla arayüz yaparken kaliteyi yükselten bir skill paketi. README'ye göre agent'ların başka yönerge verilmediğinde tekrar tekrar ürettiği kalıpları (her yerde Inter, mordan maviye geçişler, iç içe kartlar, renkli zemin üstünde gri yazı) yakalar. "Make it pop" yerine `/impeccable bolder` gibi tek bir hamleye yazılmış komutlar verir; critique ve audit ile sonucu denetler. Bir design hook, agent'ın düzenlediği her arayüz dosyasını tarar; aynı dedektör CLI'dan, CI'dan ve Chrome eklentisinden de çalışır. Claude Code, Codex CLI, GitHub Copilot, Gemini CLI, OpenCode ve daha birçok araçla çalışır. Hesap gerekmez. Lisansı Apache-2.0.

## Gereksinimler

- Desteklenen bir coding aracı (Claude Code, Codex CLI, GitHub Copilot, Gemini CLI, OpenCode, Devin…).
- `npx` için Node.js (elle kopyalamada gerekmez; skill kendi motor dosyasıyla çalışır).
- Rendered sayfa taraması için kurulu Chrome ya da Edge.

## Kurulum

Proje kökünde:

```bash
npx impeccable install
```

Kurucu araçlarını bulur, proje için mi genel mi kurulacağını sorar ve aracın destekliyorsa design hook'u önerir; hook'u kabul et ve aracını yeniden yükle. Var olan kurulumu yenilemek için `npx impeccable update`.

Claude Code eklentisi olarak: `/plugin marketplace add pbakaus/impeccable`, sonra `/plugin` ekranından Impeccable'ı kur. VS Code'da GitHub Copilot için:

```bash
code --install-extension renaissance-geek.impeccable
```

Takım için sabit sürüm (git submodule):

```bash
git submodule add https://github.com/pbakaus/impeccable vendor/impeccable
npx impeccable link --source=vendor/impeccable --providers=claude,cursor
```

Codex'te `/hooks` ekranından proje hook'unu onayla; Hermes Agent'ta bir kez `hermes plugins enable impeccable-design-hook`.

## İlk çalıştırma

Aracını yeniden yükle, sonra agent'ın içinde `/impeccable init` çalıştır (Codex'te `$impeccable init`). Agent'sız tarama için:

```bash
npx impeccable detect src/                   # scan a directory
npx impeccable detect https://example.com    # scan a rendered page (uses your installed Chrome or Edge)
npx impeccable detect --list-rules           # every rule with its id and description
```

Düşük kontrast ve küçük yazı gibi kurallar yalnız rendered sayfada çalışır; geliştirme sunucunu da tara: `npx impeccable detect http://localhost:5173`.

## Sık takılınan yerler

- Elle kopyalama design hook'u ve subagent'ları atlar; onlar için `npx impeccable install` gerekir.
- Çıkış kodu `2` bulgu var, `1` bir hedef taranamadı demektir.
- Marka yazı tipine izin vermek için: `npx impeccable ignores add-value overused-font Inter --reason "Brand font"`.

## Bağlantılar

- Repo: https://github.com/pbakaus/impeccable
- Belgeler: https://impeccable.style/docs
- Hook'lar: https://impeccable.style/docs/hooks
- Sürümler: https://github.com/pbakaus/impeccable/releases (son sürüm skill-v4.13.20, 21 Aralık 2026)
- Issues: https://github.com/pbakaus/impeccable/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-23-6 videosu için hazırlandı: https://www.youtube.com/shorts/obCF5MbtUmI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
