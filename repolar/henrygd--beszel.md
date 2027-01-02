---
repo: henrygd/beszel
url: https://github.com/henrygd/beszel
lisans: MIT
surum: v0.22.0 (2026-12-29)
readme_tarihi: 2026-09-19
dogrulama: denenmedi
bolum: 2026-W53-3
ozet: Sunucularının işlemci, bellek, disk ve Docker durumunu tek panelde gösteren, sorun olunca haber veren hafif izleme aracı.
---

# Beszel — kurulum ve ilk örnek

> **Bu belge, README'nin 19 Eylül 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README kurulumu anlatmıyor, kendi sitesine yönlendiriyor; adımlar beszel.dev/guide/getting-started sayfasından (1 Ocak 2027'de okundu).

## Ne işe yarar

Beszel, sunucularını tek web panelinden izlemeni sağlıyor: işlemci, bellek, disk, ağ, sıcaklık, ekran kartı ve container'lar. Geçmişi saklıyor, belirlediğin sınır aşılınca uyarı gönderiyor. İki parçası var: paneli sunan hub ve izlenen her makinede çalışan agent. Buradaki agent bir yapay zekâ değil, ölçüm toplayan küçük program.

## Gereksinimler

- Hub için Docker ya da Podman; istersen tek dosyalık program.
- İzlenecek her makinede Beszel agent'ı. Belgedeki kurulum betiği yalnız Linux için; öbür sistemlerde dosya elle indirilir.

## Kurulum

Bir klasör aç:

```bash
mkdir beszel
cd beszel
```

İçine `docker-compose.yml` dosyasını koy. Belgedeki örneğin hub bölümü:

```yaml
services:
  beszel:
    image: henrygd/beszel:latest
    container_name: beszel
    restart: unless-stopped
    environment:
      APP_URL: http://localhost:8090
    ports:
      - 8090:8090
    volumes:
      - ./beszel_data:/beszel_data
      - ./beszel_socket:/beszel_socket
```

`APP_URL` değerini panele gireceğin adresle değiştir ve başlat:

```bash
docker compose up -d
```

## İlk çalıştırma

1. http://localhost:8090 adresini aç ve yönetici hesabını oluştur.
2. Sağ üstteki "Add System" düğmesine bas.
3. Açılan pencere agent için hazır `docker-compose.yml` içeriğini ya da kurulum komutunu verir. Bunu izlenecek makinede çalıştır.
4. Pencereye dönüp eklemeyi tamamla. Satır yeşile dönerse bağlantı kuruldu.

## Sık takılınan yerler

- Satır kırmızı kalırsa belgelerdeki "Common Issues" sayfasına bak.
- Hub ile aynı makinedeki agent için adres olarak `/beszel_socket/beszel.sock` yazılır; anahtar ve token değişince agent yeniden başlatılır.

## Bağlantılar

- Repo: https://github.com/henrygd/beszel
- Başlangıç kılavuzu: https://beszel.dev/guide/getting-started
- Issues: https://github.com/henrygd/beszel/issues
- Tartışmalar: https://github.com/henrygd/beszel/discussions

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-3 bölümü](../bolumler/2026-W53-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=CVk_HqmWe7o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
