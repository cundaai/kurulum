---
repo: ffmpegwasm/ffmpeg.wasm
url: https://github.com/ffmpegwasm/ffmpeg.wasm
lisans: MIT
surum: v0.13.0 (2026-12-21)
readme_tarihi: 2026-12-21
dogrulama: denenmedi
bolum: trend-short/t2026-12-27-3
ozet: FFmpeg'i WebAssembly ile tarayıcının içinde çalıştıran JavaScript kütüphanesi.
---

# ffmpeg.wasm — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README kurulum anlatmıyor, belge sitesine yönlendiriyor. Aşağıdaki komutlar reponun kendi belgelerinden (`apps/website/docs` klasörü: installation, usage ve faq; 27 Aralık 2026'da okundu).

## Ne işe yarar

ffmpeg.wasm, FFmpeg'in WebAssembly ve JavaScript sürümüdür. Video ve sesi doğrudan tarayıcıda dönüştürür; işlem kullanıcının bilgisayarında yapılır, dosyayı işlemek için sunucu gerekmez. Bir kütüphanedir: kendi web uygulamana eklersin. JavaScript paketleri MIT, `@ffmpeg/core` paketi GPL-2.0-or-later lisanslı (FAQ).

## Gereksinimler

- WebAssembly destekleyen bir tarayıcı ya da Node.js 22+.
- npm, pnpm ya da yarn kullanan bir JavaScript projesi.
- Çok thread'li `@ffmpeg/core-mt` için sayfanın cross-origin isolated olması.

## Kurulum

```bash
npm install @ffmpeg/ffmpeg @ffmpeg/util
```

Node.js'te çalıştıracaksan ya da WebAssembly dosyalarını kendi sunucunda barındıracaksan:

```bash
npm install @ffmpeg/core @ffmpeg/core-mt
```

## İlk çalıştırma

Kurmadan görmek için README'deki demo: https://ffmpegwasm.lucasgelfond.online/

Node.js örneği (FAQ); bulunduğun klasördeki `input.webm` dosyasını MP4'e çevirir:

```js
import { FFmpeg } from "@ffmpeg/ffmpeg";

const ffmpeg = new FFmpeg();
await ffmpeg.load();
await ffmpeg.createDir("/host");
await ffmpeg.mount("NODEFS", { root: process.cwd() }, "/host");
await ffmpeg.exec(["-i", "/host/input.webm", "/host/output.mp4"]);
```

Tarayıcı için tam React örneği Usage sayfasında.

## Sık takılınan yerler

- Encode işlemi normal FFmpeg'den birkaç kat yavaş (FAQ). Yeniden encode gerekmiyorsa `-c copy` kullan ya da `-preset ultrafast` gibi hızlı bir ayar seç.
- `@ffmpeg/ffmpeg` bir web worker başlattığı için CDN'den doğrudan import edilemez; npm ile kurup kendi adresinden sun.
- Vite kullanıyorsan core adresinde `umd` yerine `esm` yolunu yaz (Usage).
- RTSP, RTMP ve HTTP gibi ağ protokolleri desteklenmez.
- README projeyi "experimental" olarak işaretliyor.

## Bağlantılar

- Repo: https://github.com/ffmpegwasm/ffmpeg.wasm
- Kurulum: https://ffmpegwasm.netlify.app/docs/getting-started/installation
- Kullanım: https://ffmpegwasm.netlify.app/docs/getting-started/usage
- FAQ: https://ffmpegwasm.netlify.app/docs/faq
- Sürümler: https://github.com/ffmpegwasm/ffmpeg.wasm/releases
- Issues: https://github.com/ffmpegwasm/ffmpeg.wasm/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-27-3 videosu için hazırlandı: https://www.youtube.com/shorts/OMCm0PLZlT8. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
