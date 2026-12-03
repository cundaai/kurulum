---
repo: egoist/mygo
url: https://github.com/egoist/mygo
lisans: MIT
surum: v0.11.0 (2026-12-01)
readme_tarihi: 2026-11-17
dogrulama: denenmedi
bolum: 2026-W49-2
ozet: Go ile, web arayüzlü ya da GPU'da çizilen yerel arayüzlü, birkaç megabaytlık tek dosya masaüstü (ve telefon) uygulamaları yazmayı sağlayan framework.
---

# mygo — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

MyGo, Go ile masaüstü uygulaması yazmak için bir framework. Her pencere iki tür arayüzden birini gösterir, bir uygulama ya da tek bir pencere ikisini karıştırabilir:

- **Web sayfası:** işletim sisteminin zaten sahip olduğu webview'de çalışır (macOS'ta WKWebView, Linux'ta WebKitGTK, Windows'ta WebView2). Ön yüzü istediğin web araçlarıyla yazarsın; Go kodunu, Go kodundan üretilen TypeScript istemcisiyle çağırırsın (tipli IPC, kanallardan değer akışı, tipli olaylar).
- **Yerel arayüz:** yalnız Go ile, `ui` paketiyle yazılır ve MyGo tarafından GPU'da çizilir; HTML, JavaScript ya da webview yok, bu yüzden pencere hemen açılır ve az bellek kullanır. Flexbox ve grid yerleşimi, widget'lar, giriş yöntemli metin düzenleme, sanal listeler, SVG ikonlar, animasyon ve ekran okuyucu desteği var.

Her iki durumda da uygulama birkaç megabaytlık tek bir Go dosyasıdır. README'ye göre saf Go, cgo yok: her masaüstü için herhangi bir makineden derlenir. Aynı uygulama iOS ve Android'de de çalışır, App Store ve Google Play için derlenebilir. Pencere, menü, tepsi, diyalog ve bildirim API'leri de içinde. Lisansı MIT.

## Gereksinimler

- Web ön yüzlü uygulama için: Go 1.27.3 ya da üstü ve Bun (README `npx` ile de gösteriyor).
- Yerel arayüzlü uygulama için: yalnız Go.
- README başka platform gereksinimi saymıyor; web sayfaları işletim sisteminin kendi webview'inde açılır (Linux'ta WebKitGTK, Windows'ta WebView2).

## Kurulum

Ayrı bir kurulum adımı yok; README doğrudan yeni bir proje açmayı anlatıyor (sonraki bölüm). Ayrıntılar reponun `docs/README.md` belgelerinde.

## İlk çalıştırma

Web ön yüzlü bir uygulama aç ve geliştirme kipinde çalıştır:

```sh
bunx mygo-cli init my-app      # or: npx mygo-cli init my-app
cd my-app
bun run dev
```

Yalnız Go ile, yerel arayüzlü bir uygulama:

```sh
go run github.com/egoist/mygo/cmd/mygo@latest init -template native my-app
cd my-app
go tool mygo dev
```

README bundan sonrası için (paketleme, telefon derlemeleri, API'ler) belgelere yönlendiriyor; adım adım bir "ilk özellik" örneği README'de yok.

## Bağlantılar

- Repo: https://github.com/egoist/mygo
- Site: https://mygo.run
- Belgeler: https://github.com/egoist/mygo/blob/main/docs/README.md
- Sürümler: https://github.com/egoist/mygo/releases (son sürüm v0.11.0, 1 Aralık 2026)
- Issues: https://github.com/egoist/mygo/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 2 Aralık 2026 Çarşamba bölümü (listenin 2. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-2 bölümü](../bolumler/2026-W49-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=tqC0qDgWUKs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
