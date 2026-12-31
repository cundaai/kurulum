---
repo: context-dot-dev/blood-browser
url: https://github.com/context-dot-dev/blood-browser
lisans: MIT
surum: v0.1.12 (2026-12-28)
readme_tarihi: 2026-12-28
dogrulama: denenmedi
bolum: trend-short/t2026-12-30-4
ozet: Web sayfalarını script'le okumak ve otomasyon için sıfırdan yazılmış, tek dosyalık ekransız tarayıcı.
---

# Blood Browser — kurulum ve ilk örnek

> **Bu belge, README'nin 28 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Blood Browser, içinde Chromium olmayan, 26 MB'lık tek dosya hâlinde ekransız (headless) bir tarayıcıdır. Sayfanın JavaScript'ini çalıştırıp HTML, Markdown, bağlantı listesi, ekran görüntüsü ya da PDF verir. Playwright, Puppeteer ve Selenium script'leri ona bağlanabilir; AI agent'lar için MCP sunucusu içindedir. Lisansı MIT.

## Gereksinimler

- Linux: AVX2'li x64 ya da Armv8.2 dot-product destekli Arm64, glibc 2.28 ya da üstü. Raspberry Pi 4 desteklenmiyor.
- macOS: Apple Silicon. Intel Mac için Docker.
- Windows: AVX2'li x64; yerel sürüm deneysel, tam komut seti için WSL ya da Docker.
- Kurmadan denemek için Node.js.

## Kurulum

Node varsa kurmadan:

```sh
npx -y @context-dot-dev/blood-browser html example.com
```

Linux ve macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/context-dot-dev/blood-browser/main/install.sh | sh
```

Windows x64: son sürümden `install.ps1` dosyasını indir, içine bak, sonra indirdiğin klasörde x64 PowerShell ile çalıştır:

```powershell
.\install.ps1 -AddToPath
blood-browser html example.com
```

Docker:

```sh
docker run --rm ghcr.io/context-dot-dev/blood-browser html example.com
```

## İlk çalıştırma

Yeni bir terminal aç. Sayfanın HTML'ini al:

```sh
blood-browser html example.com
```

Ekran görüntüsü al:

```sh
blood-browser screenshot example.com -o page.png
```

Markdown olarak al:

```sh
blood-browser markdown example.com
```

Playwright ya da Puppeteer için sunucuyu `blood-browser serve --cdp` ile başlat, sonra script'inde bağlantı satırını değiştir:

```js
const browser = await chromium.connectOverCDP('http://127.0.0.1:9222');
```

Claude Code'a MCP olarak eklemek için:

```sh
claude mcp add blood-browser -- "$(command -v blood-browser)" mcp
```

## Sık takılınan yerler

- README projenin erken aşamada olduğunu söylüyor: ses ve video oynatmıyor, çok ağır web uygulamaları yavaş olabilir.
- Güvenlik denetiminden geçmedi; README, gizli bilgi duran bir makinede güvenmediğin sayfaları açmamanı istiyor.
- Bot engelleyen siteler bunu da engeller; tarayıcı kendi adını söyler, gizlenmez.
- Docker'da sunucu portunu internete açma ve kendi token'ını seç.
- Linux ve macOS'ta günlük güncelleme denetimini kapatmak için `BLOOD_BROWSER_NO_UPDATE_NOTIFIER=1`.

## Bağlantılar

- Repo: https://github.com/context-dot-dev/blood-browser
- Site: https://bloodbrowser.context.dev
- Neyin çalışıp çalışmadığı: https://github.com/context-dot-dev/blood-browser/blob/main/docs/SUPPORT.md
- Sürümler: https://github.com/context-dot-dev/blood-browser/releases
- Issues: https://github.com/context-dot-dev/blood-browser/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-30-4 videosu için hazırlandı: https://www.youtube.com/shorts/UNbGyHhTV5g. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
