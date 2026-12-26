---
repo: electron/electron
url: https://github.com/electron/electron
lisans: MIT
surum: v45.8.2 (2026-12-18)
readme_tarihi: 2026-09-19
dogrulama: denenmedi
bolum: 2026-W52-3
ozet: JavaScript, HTML ve CSS ile Windows, macOS ve Linux'ta çalışan masaüstü uygulaması yazdıran framework.
---

# Electron — kurulum ve ilk örnek

> **Bu belge, README'nin 19 Eylül 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulum komutu README'den; ilk uygulama adımları reponun docs/tutorial/tutorial-2-first-app.md belgesinden (25 Aralık 2026'da okundu).

## Ne işe yarar

Electron, web teknolojileriyle masaüstü uygulaması yazmanı sağlayan bir framework. Arayüzü JavaScript, HTML ve CSS ile yazıyorsun; aynı kod macOS, Windows ve Linux'ta çalışıyor. İçinde Node.js ve Chromium var. Visual Studio Code ve başka birçok uygulama Electron kullanıyor. Lisansı MIT.

## Gereksinimler

- Node.js ve npm.
- macOS Ventura ya da üstü (Intel ve Apple Silicon), Windows 10 ya da üstü (x64, arm64), ya da hâlâ desteklenen bir Linux dağıtımı (x64, arm64).

## Kurulum

1. Proje klasörünü aç ve npm paketini başlat (`entry point` sorusuna `main.js` yaz):

```sh
mkdir my-electron-app && cd my-electron-app
npm init
```

2. Electron'u geliştirme bağımlılığı olarak kur:

```sh
npm install electron --save-dev
```

## İlk çalıştırma

1. `package.json` dosyasındaki `scripts` bölümüne `"start": "electron .",` satırını ekle.
2. `index.html` dosyası oluştur:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <!-- https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP -->
    <meta
      http-equiv="Content-Security-Policy"
      content="default-src 'self'; script-src 'self'"
    >
    <meta
      http-equiv="X-Content-Security-Policy"
      content="default-src 'self'; script-src 'self'"
    >
    <title>Hello from Electron renderer!</title>
  </head>
  <body>
    <h1>Hello from Electron renderer!</h1>
    <p>👋</p>
  </body>
</html>
```

3. `main.js` dosyası oluştur:

```js
const { app, BrowserWindow } = require('electron')

const createWindow = () => {
  const win = new BrowserWindow({
    width: 800,
    height: 600
  })

  win.loadFile('index.html')
}

app.whenReady().then(() => {
  createWindow()
})
```

4. Çalıştır; sayfan bir masaüstü penceresinde açılmalı:

```sh
npm run start
```

Kurmadan küçük denemeler yapmak için README, Electron Fiddle uygulamasını öneriyor.

## Sık takılınan yerler

- Electron'un asıl programı ilk çalıştırmada iniyor; önceden indirmek için `npx install-electron --no` (installation belgesi).
- Yarn Berry ve pnpm kullanıyorsan paketleme için `nodeLinker: node-modules` (Yarn) ya da `nodeLinker: hoisted` (pnpm) ayarı gerekiyor (öğretici).
- Kurulum hata verirse proxy ve ayna ayarları için installation belgesine bak.

## Bağlantılar

- Repo: https://github.com/electron/electron
- Belgeler: https://electronjs.org/docs · Kurulum ayrıntıları: https://github.com/electron/electron/blob/main/docs/tutorial/installation.md
- Electron Fiddle: https://github.com/electron/fiddle
- Sürümler: https://github.com/electron/electron/releases (son sürüm v45.8.2, 18 Aralık 2026)
- Issues: https://github.com/electron/electron/issues
- Video: Haftanın Popüler Repoları, 23–25 Aralık 2026 bölümü (listenin 9. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-3 bölümü](../bolumler/2026-W52-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=fX9iKjDZyYU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
