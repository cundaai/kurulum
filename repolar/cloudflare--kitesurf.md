---
repo: cloudflare/kitesurf
url: https://github.com/cloudflare/kitesurf
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-16
dogrulama: denenmedi
bolum: 2026-W53-3
ozet: Chrome olmadan sayfa açan, JavaScript çalıştıran ve ekran görüntüsü alan deneysel tarayıcı motoru.
---

# Kitesurf — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Kitesurf, Cloudflare Workers üzerinde çalışan deneysel bir tarayıcı motoru. HTML'i ayrıştırıyor, CSS'i uyguluyor, sayfanın JavaScript'ini çalıştırıyor ve ekran görüntüsü alıyor; arkada Chrome yok. Chrome DevTools Protocol konuştuğu için Puppeteer ve Playwright ile bağlanabiliyorsun. Docker imajı Cloudflare hesabı istemiyor; CI'da uçtan uca test için kullanılabiliyor.

## Gereksinimler

- En kısa yol için Docker.
- Kaynaktan çalıştırmak için Bazelisk (`bazel` adıyla), Node.js 22 ya da üstü ve pnpm 9.15.4. macOS'ta Apple geliştirici araçları, Linux'ta GCC ve libstdc++ geliştirme dosyaları.
- Cloudflare üzerinde yayınlamak için Workers Paid planı.

## Kurulum

Docker ile:

```bash
docker run --rm -p 127.0.0.1:8787:8787 ghcr.io/cloudflare/kitesurf
```

Kaynaktan:

```bash
git clone https://github.com/cloudflare/kitesurf.git
cd kitesurf
pnpm install --frozen-lockfile
```

```bash
pnpm run dev
```

pnpm yoksa README'deki komut: `npm install --global pnpm@9.15.4`. İlk derleme uzun sürer.

## İlk çalıştırma

Motorun çalıştığını http://127.0.0.1:8787/health adresinden denetle. Ana adres, sayfa açma formunu ve örnek sayfaları gösterir.

Playwright ile bağlanıp ekran görüntüsü almak için README'deki örnek:

```js
import { chromium } from "playwright";

const browser = await chromium.connectOverCDP("ws://127.0.0.1:8787/devtools/browser");
const page = await browser.contexts()[0].newPage();
await page.goto("https://example.com/");
await page.screenshot({ path: "page.png" });
await browser.close();
```

## Sık takılınan yerler

- README uyarısı: yerelde ve Docker'da güvenmediğin siteleri açma. Sayfa kodunun çalıştığı `workerd` güçlendirilmiş bir sandbox değil.
- Motorda kimlik doğrulama yok; portu herkese açık ağa verme.
- 8787 doluysa kaynaktan çalıştırırken `KITESURF_PORT=8799 pnpm run dev` kullan.
- Container içinden bilgisayarındaki uygulamaya ulaşmak için `host.docker.internal` adresini yaz.

## Bağlantılar

- Repo: https://github.com/cloudflare/kitesurf
- Docker örnekleri: https://github.com/cloudflare/kitesurf/tree/main/docker/examples
- Issues: https://github.com/cloudflare/kitesurf/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-3 bölümü](../bolumler/2026-W53-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=CVk_HqmWe7o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
