---
repo: mrdoob/three.js
url: https://github.com/mrdoob/three.js
lisans: MIT
surum: r188 (2026-12-21)
readme_tarihi: 2025-11-01
dogrulama: denenmedi
bolum: trend-short/t2026-12-24-3
ozet: Web sayfasında üç boyutlu sahneler kurmak için JavaScript kütüphanesi.
---

# three.js — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Kasım 2025 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README paket kurulumunu anlatmıyor, yalnız kullanım örneği veriyor. Kurulum adımları reponun kendi belgesinden: manual/pages/installation.html (12 Temmuz 2026).

## Ne işe yarar

three.js, tarayıcıda üç boyutlu sahne kurmak için hafif ve genel amaçlı bir JavaScript kütüphanesi. Sahneyi, kamerayı, nesneleri ve malzemeleri kodla tanımlarsın; kütüphane bunları WebGL ya da WebGPU ile çizer. SVG ve CSS3D çizicileri ek olarak gelir. Lisansı MIT.

## Gereksinimler

- Node.js (bağımlılıklar ve geliştirme aracı için).
- Bir HTML dosyası ve bir JavaScript dosyası (`index.html` ve `main.js`).
- Belgenin önerdiği geliştirme aracı Vite; başka bir modern build aracı da olur.

## Kurulum

Proje klasöründe (kurulum belgesi):

```bash
# three.js
npm install --save three
# vite
npm install --save-dev vite
```

Reponun kendisini incelemek istersen README, bütün geçmişin yaklaşık 2 GB olduğunu söylüyor ve kısa yolu veriyor:

```sh
git clone --depth=1 https://github.com/mrdoob/three.js.git
```

## İlk çalıştırma

1. `index.html` dosyasını oluştur (kurulum belgesindeki örnek):

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>My first three.js app</title>
    <style>
      body { margin: 0; }
    </style>
  </head>
  <body>
    <script type="module" src="/main.js"></script>
  </body>
</html>
```

2. `main.js` dosyasına README'deki dönen küp örneğini koy:

```javascript
import * as THREE from 'three';

const width = window.innerWidth, height = window.innerHeight;

// init

const camera = new THREE.PerspectiveCamera( 70, width / height, 0.01, 10 );
camera.position.z = 1;

const scene = new THREE.Scene();

const geometry = new THREE.BoxGeometry( 0.2, 0.2, 0.2 );
const material = new THREE.MeshNormalMaterial();

const mesh = new THREE.Mesh( geometry, material );
scene.add( mesh );

const renderer = new THREE.WebGLRenderer( { antialias: true } );
renderer.setSize( width, height );
renderer.setAnimationLoop( animate );
document.body.appendChild( renderer.domElement );

// animation

function animate( time ) {

	mesh.rotation.x = time / 2000;
	mesh.rotation.y = time / 1000;

	renderer.render( scene, camera );

}
```

3. Geliştirme sunucusunu başlat ve terminalde yazan adresi (örneğin `http://localhost:5173`) aç:

```bash
npx vite
```

Yayına hazır dosyalar için `npx vite build`; çıktı `dist/` klasörüne yazılır.

## Sık takılınan yerler

- `index.html` dosyasını çift tıklayıp açma; tarayıcının güvenlik kuralları yüzünden bazı özellikler çalışmaz, yerel sunucu gerekir.
- Kontroller ve model yükleyiciler gibi ekler ayrıca kurulmaz ama ayrıca import edilir: `three/addons/...`.
- CDN kullanıyorsan bütün dosyaları aynı three.js sürümünden ve aynı CDN'den al.

## Bağlantılar

- Repo: https://github.com/mrdoob/three.js
- Site, örnekler ve belgeler: https://threejs.org/
- README örneğinin çalışan hâli: https://jsfiddle.net/w43x5Lgh/
- Sürümler: https://github.com/mrdoob/three.js/releases (son sürüm r188, 21 Aralık 2026)
- Issues: https://github.com/mrdoob/three.js/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-24-3 videosu için hazırlandı: https://www.youtube.com/shorts/46aDTDLWsV4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
