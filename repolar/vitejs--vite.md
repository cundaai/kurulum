---
repo: vitejs/vite
url: https://github.com/vitejs/vite
lisans: MIT
surum: v8.4.5 (2026-12-21)
readme_tarihi: 2026-07-28
dogrulama: denenmedi
bolum: 2026-W52-2
ozet: Modern web projeleri için anında açılan geliştirme sunucusu ve Rolldown ile paketleyen build aracı.
---

# Vite — kurulum ve ilk örnek

> **Bu belge, README'nin 28 Temmuz 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README kurulumu kendisi anlatmıyor, belgelere yönlendiriyor. Aşağıdaki adımlar reponun docs/guide/index.md belgesinden (23 Aralık 2026'da okundu).

## Ne işe yarar

Vite (Fransızca "hızlı", okunuşu "vit"), modern web projeleri için bir build aracı. İki parçadan oluşuyor: tarayıcının yerleşik ES modüllerini kullanan, çok hızlı Hot Module Replacement (HMR) sağlayan bir geliştirme sunucusu ve kodunu Rolldown ile paketleyip yayına hazır, optimize edilmiş statik dosyalar üreten bir build komutu. Plugin API'ı ve tam tip destekli JavaScript API'ıyla genişletilebiliyor. React, Vue, Svelte gibi framework'lerin hazır şablonları var. Lisansı MIT, son sürümü v8.4.5 (21 Aralık 2026).

## Gereksinimler

- Node.js 20.19+ ya da 22.12+ (bazı şablonlar daha yeni sürüm ister; paket yöneticin uyarırsa yükselt).
- npm, Yarn, pnpm, Bun ya da Deno.

## Kurulum

Yeni bir Vite projesi oluştur (npm ile; komut proje adını ve şablonu sorar):

```bash
npm create vite@latest
```

Öbür paket yöneticileri: `yarn create vite`, `pnpm create vite`, `bun create vite`, `deno init --npm vite`.

Proje adını ve şablonu doğrudan vermek için (Vue örneği):

```bash
npm create vite@latest my-vue-app -- --template vue
```

## İlk çalıştırma

1. Oluşan proje klasörüne gir ve bağımlılıkları kur: `npm install`.
2. Geliştirme sunucusunu başlat: `npm run dev`; terminalin yazdığı yerel adresi tarayıcıda aç. Kodu değiştirdikçe sayfa HMR ile anında güncellenir.
3. Yayın için `npm run build`; çıktı `dist/` klasörüne yazılır.

Bu üç komut `create vite` şablonlarının `package.json` betikleridir; ayrıntı ve öbür seçenekler belgelerin "Getting Started" sayfasında.

## Bağlantılar

- Repo: https://github.com/vitejs/vite
- Belgeler: https://vite.dev · Başlangıç: https://vite.dev/guide/
- Sürümler: https://github.com/vitejs/vite/releases (son sürüm v8.4.5, 21 Aralık 2026)
- Issues: https://github.com/vitejs/vite/issues
- Video: Haftanın Popüler Repoları, 21–23 Aralık 2026 bölümü (listenin 9. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-2 bölümü](../bolumler/2026-W52-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=LA3G4YNf04A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
