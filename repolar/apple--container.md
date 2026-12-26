---
repo: apple/container
url: https://github.com/apple/container
lisans: Apache-2.0
surum: 1.8.0 (2026-12-15)
readme_tarihi: 2026-11-13
dogrulama: denenmedi
bolum: trend-short/t2026-12-26-2
ozet: Mac'te Linux container'larını hafif sanal makineler içinde oluşturan ve çalıştıran, Apple'ın Swift ile yazdığı komut satırı aracı.
---

# container — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

container, Mac'inde Linux container'larını hafif sanal makineler olarak oluşturup çalıştırır. Swift ile yazılmış ve Apple silicon için iyileştirilmiş. OCI uyumlu image'larla çalışır: standart bir container registry'den image çekip çalıştırabilir, kendi oluşturduğun image'ı registry'ye gönderebilir ve OCI uyumlu başka uygulamalarda kullanabilirsin. Lisansı Apache-2.0.

## Gereksinimler

- Apple silicon işlemcili bir Mac.
- macOS 26 ya da üstü. README eski macOS sürümlerinin desteklenmediğini yazıyor.
- Kurulum sırasında yönetici parolası (dosyalar `/usr/local` altına yerleşir).

## Kurulum

1. İmzalı son kurulum paketini sürümler sayfasından indir: https://github.com/apple/container/releases
2. Paket dosyasına çift tıkla ve yönergeleri izle; istendiğinde yönetici parolanı gir.
3. Sistem servisini başlat:

```bash
container system start
```

Linux kernel'i henüz kurulu değilse komut, önerilen kernel'i kurmak isteyip istemediğini sorar (reponun başlangıç rehberi).

## İlk çalıştırma

```bash
container run --rm alpine echo hello
```

Bu komut `alpine` image'ını çeker, hafif bir Linux sanal makinesinde çalıştırır, `hello` yazar ve çıkınca container'ı siler.

Container'ları listelemek için (başlangıç rehberinden):

```bash
container list --all
```

Kendi image'ını oluşturup yayınlayan daha uzun örnek: https://github.com/apple/container/blob/main/docs/tutorials/start-here.md

## Sık takılınan yerler

- macOS 26'da yeniden üretilemeyen sorunlarla genellikle ilgilenilmiyor (README).
- Aracı kullanıcı verileriyle birlikte kaldırmak için:

```bash
/usr/local/bin/uninstall-container.sh -d
```

- Verileri koruyarak kaldırmak için:

```bash
/usr/local/bin/uninstall-container.sh -k
```

## Bağlantılar

- Repo: https://github.com/apple/container
- Belgeler: https://apple.github.io/container/documentation/
- Sürümler: https://github.com/apple/container/releases
- Kaynaktan derleme: https://github.com/apple/container/blob/main/BUILDING.md
- Issues: https://github.com/apple/container/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-26-2 videosu için hazırlandı: https://www.youtube.com/shorts/nTODSX5KttA. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
