---
repo: patch-gg/pixelfx
url: https://github.com/patch-gg/pixelfx
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-11-12
dogrulama: denenmedi
bolum: trend-short/t2026-12-23-3
ozet: Her biri küçük bir kod parçası olan 244 piksel sanat efekti ve yenilerini yapan bir Claude Code skill'i.
---

# PixelFX — kurulum ve ilk örnek

> **Bu belge, README'nin 12 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

PixelFX, 244 piksel sanat efekti ve animasyonu sunan bir kütüphane: ateş, patlama, büyü, hava, arayüz, toplanan nesneler, küçük canlılar ve daha fazlası. Her efekt `src/fx/` altında tek bir dosya. Efektleri canlı oynatabilir, yeniden renklendirip aynalayabilir, bir tarayıcı oyununa koyabilir ya da her motor için sprite sheet olarak dışa aktarabilirsin. Karakter içeren efektlerde karakter hamle yapar, vurur, temas anında donar ve toparlanır; bir hedef darbeyi alır. Ayrıca yeni efektleri "taslak, çiz, bak, düzelt" döngüsüyle yapan bir Claude Code skill'i gelir. Lisansı MIT.

## Gereksinimler

- Tarayıcı oyunu için: canvas, Phaser, PixiJS, Kaplay ya da three.js; bağımlılık yok.
- Başka motorlar (Godot, Unity, GameMaker, Defold, LÖVE, Bevy) için sprite sheet; dışa aktarma araçları için Node.js.
- Skill için Claude Code.

## Kurulum

README ayrı bir kurulum bölümü yazmıyor; "use one" bölümünde kodu GitHub'dan npm ile kurmayı ya da `src/core` ile istediğin efektleri kopyalamayı söylüyor:

```bash
npm i github:patch-gg/pixelfx
```

Claude Code skill'i:

```
/plugin marketplace add patch-gg/pixelfx
/plugin install pixelfx@pixelfx
```

## İlk çalıştırma

Tarayıcı oyununda bir efekt (README'nin örneği):

```js
import { createFrame, clearFrame, createFx, composite } from "pixelfx";
import * as frostNova from "pixelfx/fx/ice/frost-nova";

const frame = createFrame(320, 180);                   // your game's pixel resolution
const img = new ImageData(320, 180);
const fx = createFx(frostNova, { x: 160, y: 140 });   // also: flip, angle, seed, palette, light...

function tick(dt) {
  fx.update(dt);
  clearFrame(frame);
  fx.draw(frame, "back");                              // behind characters
  drawCharacters();
  fx.draw(frame, "front");
  composite(frame, img.data, backgroundColor);         // color, then light added on top
  ctx.putImageData(img, 0, 0);                         // scale up with image-rendering: pixelated
}
```

Başka bir motor için sprite sheet çıkarmak (repo klasöründe):

```bash
node tools/render.mjs ice/frost-nova --sheet
```

Kendi efektini başlatıp çizdirmek ve denetlemek:

```bash
node tools/new.mjs arcane/my-spell       # a working starting point (add --loop for a loop)
node tools/render.mjs arcane/my-spell    # records/arcane/my-spell/contact.png: look at it
node tools/check.mjs arcane/my-spell     # spills, seams, unseeded randomness, slow frames
```

Bütün efektleri tarayıcıda görmek için galeri: https://patch-gg.github.io/pixelfx/

## Bağlantılar

- Repo: https://github.com/patch-gg/pixelfx
- Galeri: https://patch-gg.github.io/pixelfx/
- Issues: https://github.com/patch-gg/pixelfx/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-23-3 videosu için hazırlandı: https://www.youtube.com/shorts/XxFFnKEx-3E. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
