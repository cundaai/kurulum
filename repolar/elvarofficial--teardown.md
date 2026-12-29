---
repo: elvarofficial/teardown
url: https://github.com/elvarofficial/teardown
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-10-31
dogrulama: denenmedi
bolum: trend-short/t2026-12-28-4
ozet: Bir makinenin çalışmasını, parçalarına ayrılabilen 3D simülatör sayfasına çeviren Claude Code skill'i.
---

# teardown — kurulum ve ilk örnek

> **Bu belge, README'nin 31 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

teardown, "bu nasıl çalışıyor" sorusunu 3D simülatöre çeviren bir Claude Code skill'idir. Claude, makineyi internetsiz açılan tek bir HTML sayfası olarak kurar: makine ortada çalışır, çevresindeki paneller değerleri gösterir, bir düğme işi yapan parçayı açar. Kimse dokunmazsa sayfa kendi kendine tur atar. İstersen kısa bir video da kaydeder. Lisansı MIT.

## Gereksinimler

- Claude Code.
- Node.js 20 ya da üstü.
- Video için `ffmpeg`, ses için Python 3.

## Kurulum

```
npx skills add elvarofficial/teardown -g -a claude-code
```

Sonra, kurulan skill klasöründe bir kez:

```
npm install && npx playwright install chromium
```

## İlk çalıştırma

Claude Code'a düz cümleyle yaz. README örnekleri:

```text
Build me a simulator of a 4-stroke motorcycle engine I can take apart.
How does a mechanical watch keep time? Show me as a simulator.
Make a teardown of a hydraulic excavator arm and record a 20-second video of it.
```

Önce hazır üç örnekten birini açmak istersen:

```
node sims/build.mjs v8-live          # teardown-out/dist/v8-live.html
node sims/build.mjs cessna-live
node sims/build.mjs strandbeest-live
```

İlk komutun çıktısı `teardown-out/dist/v8-live.html` dosyasıdır; tarayıcıda aç.

## Sık takılınan yerler

- `npm install` ve `npx playwright install chromium` komutları projende değil, skill'in kurulduğu klasörde çalıştırılır.
- Video almayacaksan `ffmpeg` ve Python 3 gerekmez.

## Bağlantılar

- Repo: https://github.com/elvarofficial/teardown
- Üzerine kurulduğu proje: https://github.com/whaleyxbt/claude-motion
- Issues: https://github.com/elvarofficial/teardown/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-28-4 videosu için hazırlandı: https://www.youtube.com/shorts/3aeJXl1tmsk. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
