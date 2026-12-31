---
repo: AgriciDaniel/claude-seo
url: https://github.com/AgriciDaniel/claude-seo
lisans: MIT
surum: v3.0.1 (2026-12-24)
readme_tarihi: 2026-12-24
dogrulama: denenmedi
bolum: trend-short/t2026-12-30-6
ozet: Bir siteyi Claude Code içinde SEO denetiminden geçirip önem sırasına dizilmiş iş listesi çıkaran plugin.
---

# Claude SEO — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Claude SEO, Claude Code için bir plugin'dir. Adresini verdiğin siteyi teknik SEO, içerik kalitesi, yapısal veri, yapay zekâ aramalarında kaynak gösterilme, yerel SEO ve e-ticaret açısından denetler. README'ye göre tam denetim 10–15 dakika sürer ve sonunda öncelik sırasına dizilmiş bir eylem planı verir. İçinde 30 alt skill ve 20 agent var. Lisansı MIT.

## Gereksinimler

- Claude Code 1.0.33 ya da üstü.
- Python 3.11–3.14 ve `PATH`'te Node.js.
- MCP sunucusu kuran eklentiler için Node.js 22 ya da üstü.
- API anahtarı şart değil; gerçek kullanıcı verisi için Google API'ları sonradan bağlanabilir.

## Kurulum

Claude Code'un içinde şu üç komutu çalıştır:

```bash
/plugin marketplace add AgriciDaniel/claude-seo
/plugin install claude-seo@agricidaniel-claude-seo
/seo setup
```

`/seo setup` kendi Python ortamını ve ekransız tarayıcıyı hazırlar. Denetlemek için `/seo doctor`.

Elle kurulum (macOS ve Linux):

```bash
git clone --depth 1 https://github.com/AgriciDaniel/claude-seo.git
bash claude-seo/install.sh
```

Elle kurulum (Windows, PowerShell):

```powershell
git clone --depth 1 https://github.com/AgriciDaniel/claude-seo.git
powershell -ExecutionPolicy Bypass -File claude-seo\install.ps1
```

README, script'i çalıştırmadan önce okumanı öneriyor.

## İlk çalıştırma

```bash
claude                                   # start Claude Code

/seo audit https://example.com           # full site audit with a prioritized plan
/seo page https://example.com/pricing    # one page, in depth
/seo geo https://example.com             # how ready you are for AI search
/seo schema https://example.com          # check and generate structured data
/seo local https://example.com           # local SEO and Google Business Profile
```

Önce `/seo page` ile tek sayfa denemek daha az kota harcar.

## Sık takılınan yerler

- Tam denetim, Claude planından tek sayfalık denetime göre daha çok harcar.
- Google API anahtarı olmadan Core Web Vitals değerleri laboratuvar tahminidir, dizine eklenme durumu sayfadan çıkarılır.
- İçeriği kaydırınca ya da tıklayınca yüklenen sayfalarda sonuç gürültülü olabilir.
- Codex kurulumu README'de "limited, untested" diye geçiyor: 20 agent ve koruma hook'ları orada çalışmıyor.
- Kaldırmak için `/plugin uninstall claude-seo@agricidaniel-claude-seo`. `~/.config/claude-seo/` içindeki kayıtlar yerinde kalır.

## Bağlantılar

- Repo: https://github.com/AgriciDaniel/claude-seo
- Sürümler: https://github.com/AgriciDaniel/claude-seo/releases
- Issues: https://github.com/AgriciDaniel/claude-seo/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-30-6 videosu için hazırlandı: https://www.youtube.com/shorts/PNe-frAUTNs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
