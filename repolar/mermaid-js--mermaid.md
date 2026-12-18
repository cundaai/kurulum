---
repo: mermaid-js/mermaid
url: https://github.com/mermaid-js/mermaid
lisans: MIT
surum: mermaid@13.0.0 (2026-12-16)
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-18-9
ozet: Markdown'a benzeyen düz metinden akış şeması, sıra diyagramı, Gantt ve benzeri çizimler üreten JavaScript kütüphanesi.
---

# Mermaid — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulum komutları reponun `packages/mermaid/README.md` belgesinden (17 Aralık 2026).

## Ne işe yarar

Mermaid, Markdown'a benzeyen düz metinden diyagram üretir: akış şeması, sıra diyagramı, Gantt şeması, sınıf diyagramı ve daha fazlası. README'ye göre yeni sürüm 13 baştan yazıldı, sürüm 12 ile aynı sözdizimini kabul ediyor, tarayıcı DOM'u olmadan çizebiliyor (Node, Deno, web worker ve tarayıcıda çalışıyor) ve aynı girdi her zaman aynı çıktıyı veriyor. Paket README'sine göre 34 diyagram türü hazır geliyor. Kod yazmadan denemek için canlı editör var.

## Gereksinimler

- Kodla kullanmak için Node.js ve npm (ya da başka bir paket yöneticisi).
- Yalnız bir web sayfasında göstermek için kurulum gerekmez, CDN'den yüklenir.
- Hiç kurmadan denemek için tarayıcıda Live Editor.

## Kurulum

npm ile:

```bash
npm install mermaid
```

Tarayıcıda CDN'den (her diyagram türü ilk kullanıldığında iner):

```html
<pre class="mermaid">
  flowchart LR
    A --> B
</pre>
<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@13/dist/mermaid.esm.min.mjs';
</script>
```

## İlk çalıştırma

Koddan bir diyagramı SVG'ye çevirmek (paket README'sinin örneği):

```js
import mermaid from 'mermaid';
const { svg } = await mermaid.render('id', 'flowchart LR\n  A --> B');
```

README'deki ilk akış şeması örneği; bunu Live Editor'e yapıştırıp sonucu hemen görebilirsin:

```
flowchart LR

A[Hard] -->|Text| B(Round)
B --> C{Decision}
C -->|One| D[Result 1]
C -->|Two| E[Result 2]
```

GitHub da Markdown dosyalarındaki ` ```mermaid ` bloklarını diyagram olarak gösterir; README'deki örnekler böyle çiziliyor.

## Sık takılınan yerler

- Sürüm 13'te repo yapısı değişti: kod artık `packages/` altında birçok pakete bölündü. Eski bir fork, branch ya da açık pull request'in varsa dokunduğu dosyalar taşınmış olabilir; README bunun için ayrı bir geçiş rehberi ve pull request taşıma yönergesi gösteriyor. Pull request'ler yine `develop` branch'ine gider.

## Bağlantılar

- Repo: https://github.com/mermaid-js/mermaid
- Belgeler: https://mermaid.js.org · Sözdizimi: https://mermaid.js.org/intro/syntax-reference.html
- Live Editor: https://mermaid.live/
- npm: https://www.npmjs.com/package/mermaid
- Sürümler: https://github.com/mermaid-js/mermaid/releases (son sürüm mermaid@13.0.0, 16 Aralık 2026)
- Issues: https://github.com/mermaid-js/mermaid/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-18-9 videosu için hazırlandı (video henüz yayında değil). Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
