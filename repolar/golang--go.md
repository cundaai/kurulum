---
repo: golang/go
url: https://github.com/golang/go
lisans: BSD-3-Clause
surum: sürüm etiketi yok
readme_tarihi: 2024-07-22
dogrulama: denenmedi
bolum: 2026-W52-3
ozet: Google'da başlayan, basit, güvenilir ve verimli yazılım yazmayı hedefleyen açık kaynak programlama dili.
---

# Go — kurulum ve ilk örnek

> **Bu belge, README'nin 22 Temmuz 2024 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README kurulumu kendisi anlatmıyor, go.dev'e yönlendiriyor. Aşağıdaki adımlar go.dev/doc/install ve go.dev/doc/tutorial/getting-started sayfalarından (25 Aralık 2026'da okundu).

## Ne işe yarar

Go, basit, güvenilir ve verimli yazılım yazmayı kolaylaştırmayı hedefleyen açık kaynak bir programlama dili. Kodu derleyip tek bir çalıştırılabilir dosya üretiyor; sunucular, komut satırı araçları ve ağ servisleri için çok kullanılıyor. GitHub'daki repo bir ayna; projenin asıl Git deposu go.googlesource.com/go adresinde. Repoda GitHub sürümü yayımlanmıyor; indirme sayfasındaki kararlı sürüm 25 Aralık 2026'da go1.27.5'ti. Lisansı BSD-3-Clause.

## Gereksinimler

- Linux, macOS ya da Windows.
- Bir metin düzenleyici ve terminal.
- Hazır paketi olmayan işletim sistemi ve işlemciler için kaynaktan kurulum: https://go.dev/doc/install/source

## Kurulum

1. https://go.dev/dl/ adresinden sistemine uygun paketi indir.
2. macOS: paket dosyasını açıp adımları izle; Go `/usr/local/go` altına kurulur. Windows: MSI dosyasını açıp adımları izle.
3. Linux: belgedeki komut aşağıda. Dikkat: ilk bölümü `/usr/local/go` klasöründeki eski Go kurulumunu siler. Dosya adını indirdiğin sürüme göre değiştir (belge örnek olarak `go1.14.3` yazıyor):

```bash
rm -rf /usr/local/go && tar -C /usr/local -xzf go1.14.3.linux-amd64.tar.gz
```

4. Linux'ta `$HOME/.profile` dosyasına ekle:

```bash
export PATH=$PATH:/usr/local/go/bin
```

5. Yeni bir terminal aç ve denetle:

```bash
go version
```

## İlk çalıştırma

1. Klasör aç ve modülü başlat:

```bash
mkdir hello
cd hello
go mod init example/hello
```

2. `hello.go` dosyasına şunu yaz:

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

3. Çalıştır:

```bash
go run .
```

Ekranda `Hello, World!` görmelisin.

## Sık takılınan yerler

- Linux'ta arşivi var olan `/usr/local/go` klasörünün üstüne açma; belge bunun bozuk kurulum ürettiğini söylüyor.
- `go install` ile kurduğun araçlar bulunamıyorsa PATH'e Go'nun bin klasörünü ekle: `export PATH="$PATH:$(go env GOPATH)/bin"`.
- Projenin issues sayfası yalnız hata bildirimi ve öneri için; soru sorma yerleri https://go.dev/wiki/Questions sayfasında.

## Bağlantılar

- Repo: https://github.com/golang/go
- İndirme: https://go.dev/dl/ · Kurulum: https://go.dev/doc/install
- İlk ders: https://go.dev/doc/tutorial/getting-started
- Asıl Git deposu: https://go.googlesource.com/go
- Issues: https://github.com/golang/go/issues
- Video: Haftanın Popüler Repoları, 23–25 Aralık 2026 bölümü (listenin 5. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-3 bölümü](../bolumler/2026-W52-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=fX9iKjDZyYU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
