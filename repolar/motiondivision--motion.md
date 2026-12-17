---
repo: motiondivision/motion
url: https://github.com/motiondivision/motion
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-11
dogrulama: denenmedi
bolum: 2026-W51-2
ozet: React, JavaScript ve Vue için hareket, jest, yay ve sayfa kaydırma animasyonları sunan açık kaynak animasyon kütüphanesi (eski adıyla Framer Motion).
---

# motion — kurulum ve ilk örnek

> **Bu belge, README'nin 11 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Motion, JavaScript, React ve Vue için açık kaynak bir animasyon kütüphanesidir; eski adı Framer Motion. README'ye göre JavaScript'i tarayıcının yerel API'larıyla birleştiren karma bir motorla 120 fps, GPU hızlandırmalı animasyon yapar. Jestler, yaylar, yerleşim geçişleri, kaydırmaya bağlı efektler ve zaman çizelgeleri hazır gelir; TypeScript ile yazılmış ve tree-shakable. 450'den fazla resmî örnek var. Coding agent'lar için bir skill ve MCP sunucusu da sunuyor. Lisansı MIT. Ayrıca ücretli bir Motion+ paketi var; bu belge yalnız açık kaynak kütüphaneyi anlatıyor.

## Gereksinimler

- Node.js ve npm ile bir JavaScript, React ya da Vue projesi.

## Kurulum

README'deki komutlar:

```bash
# React / JavaScript
npm install motion

# Vue
npm install motion-v
```

## İlk çalıştırma

React:

```jsx
import { motion } from "motion/react"

function Component() {
    return <motion.div animate={{ x: 100 }} />
}
```

Düz JavaScript (sayfada `id="box"` olan bir öğe olmalı):

```javascript
import { animate } from "motion"

animate("#box", { x: 100 })
```

## Sık takılınan yerler

- Framer Motion'dan geçenler: README'ye göre içe aktarma artık `framer-motion` yerine `motion/react`.
- Coding agent'ına güncel belgeleri vermek için README: `npx motion-ai` (skill'i kurar ve Claude Code, Cursor gibi araçlar için MCP sunucularını ayarlar) ya da https://mcp.motion.dev.

## Bağlantılar

- Repo: https://github.com/motiondivision/motion
- Belgeler: https://motion.dev/docs/react · https://motion.dev/docs/quick-start · https://motion.dev/docs/vue
- Örnekler: https://motion.dev/examples
- Issues: https://github.com/motiondivision/motion/issues
- Lisans: MIT

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-2 bölümü](../bolumler/2026-W51-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=e1xgP7voLEc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
