---
repo: gofiber/fiber
url: https://github.com/gofiber/fiber
lisans: MIT
surum: v3.8.0 (2026-12-14)
readme_tarihi: 2026-12-15
dogrulama: denenmedi
bolum: 2026-W51-3
ozet: Go için Express'ten esinlenen, Fasthttp üzerine kurulu, hızlı ve az bellek ayıran web framework'ü.
---

# fiber — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Fiber, Go ile web sunucusu ve REST API yazmak için bir web framework'ü. Node.js'teki Express'e benzer bir yazım sunar; altında Go'nun en hızlı HTTP motorlarından Fasthttp çalışır. README'ye göre hızlı geliştirme, sıfır bellek ayırma (zero allocation) ve performans düşünülerek tasarlanmış. Routing, middleware, statik dosya sunma, şablon motorları, WebSocket, Server-Sent Events ve CORS gibi konular için hazır örnekleri var; `net/http` handler'larını da doğrudan kabul eder. Lisansı MIT.

## Gereksinimler

- Go 1.26 ya da üstü (README). Go'yu kurmak ya da güncellemek için: https://go.dev/dl/
- Go modules ile açılmış bir proje klasörü.

## Kurulum

Yeni bir proje klasörü oluştur, içine gir ve Go modules ile başlat (README'den):

```bash
go mod init github.com/your/repo
```

Sonra Fiber'ı projenin bağımlılıklarına ekle:

```bash
go get -u github.com/gofiber/fiber/v3
```

Fiber v2'den geliyorsan README, projeyi v3'e Fiber CLI ile taşımayı öneriyor; proje klasöründe:

```bash
go install github.com/gofiber/cli/fiber@latest
fiber migrate --to v3
```

Ardından değişiklikleri gözden geçirip testlerini çalıştır; bütün seçenekler için `fiber migrate --help`.

## İlk çalıştırma

README'nin Quickstart örneği: kök adreste "Hello, World 👋!" yanıtı veren bir web sunucusu. Bir uygulama oluşturmayı, route tanımlamayı ve sunucuyu başlatmayı gösterir.

```go
package main

import (
    "log"

    "github.com/gofiber/fiber/v3"
)

func main() {
    // Initialize a new Fiber app
    app := fiber.New()

    // Define a route for the GET method on the root path '/'
    app.Get("/", func(c fiber.Ctx) error {
        // Send a string response to the client
        return c.SendString("Hello, World 👋!")
    })

    // Start the server on port 3000
    log.Fatal(app.Listen(":3000"))
}
```

Bu programı çalıştır ve tarayıcıda `http://localhost:3000` adresini aç; mesajı görürsün. Daha fazla örnek (routing, route adları, statik dosyalar, middleware, şablonlar, JSON, WebSocket) README'nin Examples bölümünde, Recipes reposunda ve belgelerde.

## Sık takılınan yerler

- Fiber `unsafe` kullandığı için her zaman Go'nun en son sürümüyle uyumlu olmayabilir; README v3'ün Go 1.26 ve üstüyle denendiğini söylüyor.
- Elindeki `net/http` handler'larını Fiber router'ına doğrudan kaydedebilirsin; bütün bir uygulamayı ya da `net/http` middleware'ini bağlamak için adaptor middleware'i var (README, Limitations).
- v2'den v3'e geçişte değişenler için geçiş rehberi: https://docs.gofiber.io/whats_new#-migration-guide

## Bağlantılar

- Repo: https://github.com/gofiber/fiber
- Site: https://gofiber.io · Belgeler: https://docs.gofiber.io
- Örnekler: https://github.com/gofiber/recipes
- Fiber CLI: https://github.com/gofiber/cli
- Sürümler: https://github.com/gofiber/fiber/releases (son sürüm v3.8.0, 14 Aralık 2026)
- Issues: https://github.com/gofiber/fiber/issues
- Video: Haftanın Popüler Repoları, 18 Aralık 2026 bölümü (listenin 2. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-3 bölümü](../bolumler/2026-W51-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=8n7nA_wZIxs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
