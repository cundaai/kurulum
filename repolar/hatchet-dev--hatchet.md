---
repo: hatchet-dev/hatchet
url: https://github.com/hatchet-dev/hatchet
lisans: MIT
surum: v0.123.4 (2026-12-07)
readme_tarihi: 2026-08-17
dogrulama: denenmedi
bolum: 2026-W53-3
ozet: Arka plan işlerini, agent'ları ve uzun süren iş akışlarını sıraya koyan, hata olursa yeniden deneyen platform.
---

# Hatchet — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Ağustos 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

İlk iş akışı komutları Hatchet'ın kendi belgelerinden: docs.hatchet.run/v1/quickstart (1 Ocak 2027'de okundu).

## Ne işe yarar

Hatchet, uygulamanın arkasında çalışan uzun işleri yönetiyor: sıraya koyuyor, hata olursa yeniden deniyor, yarıda kalan işi kaldığı yerden sürdürüyor ve hepsini bir web arayüzünde gösteriyor. Python, TypeScript, Go ve Ruby destekli. Durumu Postgres'te tuttuğu için kendi sunucuna kurması görece kolay. Barındırılan hizmeti Hatchet Cloud ayrı.

## Gereksinimler

- macOS, Linux ya da WSL.
- README'deki yerel kurulum için Docker.
- İşlerini yazacağın dil: Python, TypeScript, Go ya da Ruby.

## Kurulum

README'deki komutlar:

```sh
curl -fsSL https://install.hatchet.run/install.sh | bash
hatchet --version
hatchet server start
```

Kalıcı sunucu kurulumu için: https://docs.hatchet.run/self-hosting

## İlk çalıştırma

Belgelerdeki başlangıç akışı Hatchet Cloud için yazılmış. Önce profil eklenir, sonra örnek proje oluşturulur:

```sh
hatchet profile add
hatchet quickstart
```

Örnek projenin worker'ını başlat:

```sh
hatchet worker dev
```

Başka bir terminalde örnek iş akışını tetikle:

```sh
hatchet trigger simple
```

Yerel sunucuda profil adımı farklı olabilir; README bunu anlatmıyor, belgelerdeki "Running Hatchet Locally" sayfasına bak.

## Sık takılınan yerler

- `hatchet server start` Docker ister; Docker kapalıysa başlamaz.
- README'ye göre her çalıştırmanın geçmişi saklandığından Redis ya da RabbitMQ üzerine kurulu sistemlerden daha çok kaynak tüketir.

## Bağlantılar

- Repo: https://github.com/hatchet-dev/hatchet
- Belgeler: https://docs.hatchet.run
- Örnekler: https://docs.hatchet.run/cookbooks
- Issues: https://github.com/hatchet-dev/hatchet/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-3 bölümü](../bolumler/2026-W53-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=CVk_HqmWe7o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
