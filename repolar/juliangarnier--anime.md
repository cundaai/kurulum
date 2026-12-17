---
repo: juliangarnier/anime
url: https://github.com/juliangarnier/anime
lisans: MIT
surum: v5.0.0 (2026-12-01)
readme_tarihi: 2026-12-01
dogrulama: denenmedi
bolum: trend-short/t2026-12-16-9
ozet: CSS, SVG, HTML, WebGL, WebGPU ve Canvas2D nesnelerini aynı basit API ile hareket ettiren, görsel editörü de olan hafif ve açık kaynak JavaScript animasyon motoru.
---

# anime — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Anime.js, README'ye göre web için hızlı, çok yönlü ve hafif bir animasyon motorudur; sade ama güçlü bir API'ı ve görsel bir editörü vardır. CSS, SVG, HTML, WebGL, WebGPU ve Canvas2D nesneleriyle çalışır. README kütüphanenin tamamen ücretsiz olduğunu ve sponsorlarla sürdüğünü söylüyor. Lisansı MIT.

## Gereksinimler

- ES modüllerini destekleyen bir JavaScript projesi (tarayıcı ya da paketleyici).
- Repoyu geliştirmek için Node.js ve npm.

## Kurulum

README paket kurulumunu ayrıca anlatmıyor; yalnız kütüphanenin `animejs` adlı ES modülü olarak içe aktarıldığını gösteriyor (README'deki rozetler paketin npm ve jsDelivr'da yayımlandığını gösteriyor). Ayrıntılı kurulum seçenekleri resmî belgelerde: https://animejs.com

Repoyu kendi bilgisayarında geliştirmek ya da örnekleri çalıştırmak için README'ye göre önce bağımlılıkları kur:

```sh
npm i
```

Sonra README'deki tabloda listelenen script'leri `npm run <script>` ile çalıştır; örneğin `open:examples:editor` örnekleri Anime.js editörüyle açar.

## İlk çalıştırma

README'deki örnek: `.square` sınıflı öğeleri sağa kaydırıp döndüren, ortadan dışa doğru gecikmeli ve döngülü bir animasyon.

```javascript
import {
  animate,
  stagger,
} from 'animejs';

animate('.square', {
  x: 320,
  rotate: { from: -180 },
  duration: 1250,
  delay: stagger(65, { from: 'center' }),
  ease: 'inOutQuint',
  loop: true,
  alternate: true
});
```

Sayfanda `class="square"` olan birkaç öğe olmalı.

## Sık takılınan yerler

- Sürüm geçişleri: README'ye göre v4'ten gelenler kırıcı değişiklikleri v5 sürüm notlarında bulur; v3'ten gelenler önce v3'ten v4'e geçiş rehberini izlemeli.

## Bağlantılar

- Repo: https://github.com/juliangarnier/anime
- Site ve belgeler: https://animejs.com
- Sürümler: https://github.com/juliangarnier/anime/releases
- Issues: https://github.com/juliangarnier/anime/issues
- Lisans: MIT

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-16-9 videosu için hazırlandı: https://www.youtube.com/shorts/Ym6zyboKhh0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
