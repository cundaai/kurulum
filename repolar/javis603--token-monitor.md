---
repo: Javis603/token-monitor
url: https://github.com/Javis603/token-monitor
lisans: MIT
surum: v0.110.0 (2026-12-19)
readme_tarihi: 2026-12-18
dogrulama: denenmedi
bolum: trend-short/t2026-12-21-10
ozet: Claude Code, Codex, Cursor dahil 57'den fazla yapay zekâ kodlama aracının token kullanımını, maliyetini ve limitlerini tek panelde gösteren masaüstü uygulaması.
---

# Token Monitor — kurulum ve ilk örnek

> **Bu belge, README'nin 18 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Token Monitor, yapay zekâ kodlama araçlarının canlı token kullanımını ve limitlerini tek bir panelde gösteren masaüstü uygulaması. README'ye göre Claude Code, Codex, Cursor, GitHub Copilot ve Antigravity dahil 57'den fazla aracı izler; kullanımı araca, cihaza, modele, oturuma ya da projeye göre ayırır, maliyeti birçok para biriminde gösterir. Ana pencerenin yanında MacBook çentiğinde, menü çubuğunda, ekran kenarında, yüzen bir balonda ve macOS widget'larında da durur. Birden çok bilgisayarı gerçek zamanlı eşitleyebilir; eşitleme sunucusunu kendin barındırırsın. Prompt'lar, cevaplar, kaynak kod ve dosya içerikleri bilgisayarından çıkmaz. Lisansı MIT.

## Gereksinimler

- macOS (Apple Silicon ya da Intel), Windows 10/11 ya da Linux x64.
- Tek cihaz için sunucu gerekmez. Çok cihaz için kendi eşitleme sunucun (uygulama içi hub, Node CLI hub ya da Cloudflare Worker).
- Kaynaktan derlemek için hedef işletim sisteminde Node.js 22.22 veya üstü.

## Kurulum

macOS'ta resmî Homebrew Cask ile (README'den olduğu gibi):

```bash
brew install --cask token-monitor
```

Ya da macOS, Windows veya Linux dosyasını GitHub Releases sayfasından indir: macOS için imzalı `.dmg`, Windows için `.exe` kurucu, Linux için `.AppImage`.

Kaynaktan derleme:

```bash
npm install
npm run dist:mac     # macOS arm64 .dmg           → dist/
npm run dist:mac:x64 # macOS Intel x64 .dmg       → dist/
npm run dist:win     # Windows x64 installer .exe → dist/
npm run dist:linux   # Linux x64 AppImage         → dist/
npm run pack         # unpacked app dir (no installer), for quick local testing
```

## İlk çalıştırma

Uygulamayı aç. Varsayılan yerel kipte bu bilgisayarı hemen izlemeye başlar; hub, agent ya da ayar gerekmez. Bir aracın oturumlarını görmek için kodlama aracını her zamanki gibi kullan, panel birkaç saniye içinde güncellenir. Bir oturumu açınca prompt başına token sayısını görebilirsin. Oturum klasörlerin varsayılan yerde değilse Ayarlar'dan ek tarama yolu ekleyebilirsin.

## Sık takılınan yerler

- Windows'ta WSL kullanımı varsayılanda kapalı; OpenCode ve Hermes gibi SQLite kullanan araçlar için README, WSL içinde headless agent kurmayı öneriyor (`docs/wsl-sqlite-setup.md`).
- macOS `.dmg` dosyasını Windows'ta derleyemezsin; her işletim sistemi için derlemeyi o sistemde yap.

## Bağlantılar

- Repo: https://github.com/Javis603/token-monitor
- Site: http://javis-ai.com/token-monitor/
- Sürümler: https://github.com/Javis603/token-monitor/releases (son sürüm v0.110.0, 19 Aralık 2026)
- Issues: https://github.com/Javis603/token-monitor/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-21-10 videosu için hazırlandı: https://www.youtube.com/shorts/TJl7N6gaijk. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
