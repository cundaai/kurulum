---
repo: microsoft/playwright
url: https://github.com/microsoft/playwright
lisans: Apache-2.0
surum: v1.66.1 (2026-12-18)
readme_tarihi: 2026-12-27
dogrulama: denenmedi
bolum: trend-short/t2026-12-28-7
ozet: Web sitelerini Chromium, Firefox ve WebKit üzerinde otomatik test eden ve tarayıcıyı kodla yöneten framework.
---

# Playwright — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Playwright, tarayıcıyı kodla yöneten ve web sitelerini uçtan uca test eden bir framework'tür. Aynı API ile Chromium, Firefox ve WebKit'i çalıştırır. Öğelerin hazır olmasını kendisi bekler, her testi temiz bir tarayıcı ortamında açar ve hata olduğunda iz, ekran görüntüsü ve video kaydedebilir. Test dışında ekran görüntüsü ve PDF almak için, CLI ve MCP ile de AI agent'lara tarayıcı vermek için kullanılır. Lisansı Apache-2.0.

## Gereksinimler

- Node.js ve npm. README en düşük sürümü yazmıyor; belgelerdeki kurulum sayfasına bak.
- Linux, macOS ya da Windows.
- Python, .NET ve Java sürümleri ayrı belgelerde.

## Kurulum

Yeni bir test projesi için:

```bash
npm init playwright@latest
```

Var olan projeye elle eklemek için:

```bash
npm i -D @playwright/test
npx playwright install
```

Test aracı olmadan, yalnız kütüphane olarak:

```bash
npm i playwright
```

Claude Code'a MCP sunucusu olarak:

```bash
claude mcp add playwright npx @playwright/mcp@latest
```

## İlk çalıştırma

README'deki ilk test:

```TypeScript
import { test, expect } from '@playwright/test';

test('has title', async ({ page }) => {
  await page.goto('https://playwright.dev/');
  await expect(page).toHaveTitle(/Playwright/);
});
```

Testleri çalıştır:

```bash
npx playwright test
```

Testler varsayılan olarak pencere açmadan ve bütün ayarlı tarayıcılarda paralel çalışır.

Ekran görüntüsü almak için kütüphane örneği:

```TypeScript
import { chromium } from 'playwright';

const browser = await chromium.launch();
const page = await browser.newPage();
await page.goto('https://playwright.dev/');
await page.screenshot({ path: 'screenshot.png' });
await browser.close();
```

## Sık takılınan yerler

- Paketi elle ekliyorsan `npx playwright install` adımını atlama; tarayıcıları bu komut indirir.
- Hatanın nedenini görmek için ayarlarda `trace: 'on-first-retry'` kullan, sonra izi aç:

```bash
npx playwright show-trace trace.zip
```

- `auth.json` gibi kaydedilmiş oturum dosyaları giriş bilgisi taşır; git'e ekleme.
- Coding agent ile çalışıyorsan README, MCP'ye göre daha az token harcadığı için Playwright CLI'ı öneriyor.

## Bağlantılar

- Repo: https://github.com/microsoft/playwright
- Belgeler: https://playwright.dev/docs/intro
- MCP sunucusu: https://github.com/microsoft/playwright-mcp
- CLI: https://github.com/microsoft/playwright-cli
- Sürümler: https://github.com/microsoft/playwright/releases

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-28-7 videosu için hazırlandı: https://www.youtube.com/shorts/dvANjo7YCno. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
