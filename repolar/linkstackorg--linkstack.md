---
repo: LinkStackOrg/LinkStack
url: https://github.com/LinkStackOrg/LinkStack
lisans: AGPL-3.0
surum: v4.8.8 (2026-10-22)
readme_tarihi: 2025-12-03
dogrulama: denenmedi
bolum: trend-short/t2026-12-29-2
ozet: Bütün bağlantılarını tek sayfada toplayan, kendi sunucuna kurabildiğin açık kaynak Linktree alternatifi.
---

# LinkStack — kurulum ve ilk örnek

> **Bu belge, README'nin 3 Aralık 2025 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Docker adımları projenin ayrı reposundan: LinkStackOrg/linkstack-docker README'si.

## Ne işe yarar

LinkStack, sosyal medya profilindeki tek bağlantı sınırını aşmak için bütün bağlantılarını tek bir kişisel sayfada toplar. Kendi sunucuna ya da web barındırma hesabına kurulur; bağlantıları ve kullanıcıları yönetim panelinden (Admin Panel) düzenlersin. Başka kullanıcılar da aynı kuruluma kaydolup kendi sayfasını açabilir. Görünüm hazır temalarla değişir. Lisansı AGPL-3.0: değiştirdiğin sürümü ağ üzerinden sunarsan kaynak kodunu da aynı lisansla paylaşman gerekir.

## Gereksinimler

- Kendi sunucuna kurmak için PHP çalıştıran bir web sunucusu ya da web barındırma hesabı. README tam bir gereksinim listesi vermiyor; güncelleme bölümünde PHP 8.2 ve onunla eşleşen SQLite eklentisi geçiyor.
- Docker yolu için Docker. Desteklenen mimariler: `linux/amd64`, `linux/arm/v6`, `linux/arm/v7`, `linux/arm64`.
- Sunucun yoksa: gönüllülerin barındırdığı topluluk sunucularından birinde hesap açabilirsin (https://linkstack.org/instances). README bunların ücretsiz kullanıldığını söylüyor. Verilerin o sunucuyu işleten kişide durur.

## Kurulum

**Yol 1, dosyaları kopyalayarak:** Son sürümü https://github.com/linkstackorg/linkstack/releases adresinden indir. `linkstack` klasörünü ya da içindekileri sitenin kök dizinine koy. README'ye göre komut satırı gerekmez.

**Yol 2, Docker ile:** Kalıcı veri alanını oluştur:

```bash
docker volume create linkstack
```

Sonra container'ı başlat (80 ve 443 portlarını değiştirebilirsin):

```bash
docker run --detach \
    --name linkstack \
    --publish 80:80 \
    --publish 443:443 \
    --restart unless-stopped \
    --mount source=linkstack,target=/htdocs \
    linkstackorg/linkstack
```

## İlk çalıştırma

1. Tarayıcıda sitenin adresini aç; ilk girişte kurulum sayfası karşılar. Adımları tamamla.
2. Yönetim panelinden bağlantılarını ekle.
3. Tema eklemek için https://linkstack.org/themes adresinden zip dosyasını indir. Panelde "Themes" sekmesinin en altında "Choose file" ile dosyayı seç, "Upload theme" ile yükle.
4. Sayfanın adresini sosyal medya profiline koy.

README bağlantı ekleme ekranını adım adım anlatmıyor; ayrıntı için projenin sitesine bak.

## Sık takılınan yerler

- Güncelleme: yeni sürüm çıkınca panelde bildirim görünür; "Update automatically" gerisini yapar.
- Güncelleyici önce yedek alır ve en çok iki yedek saklar (`backups\updater-backups`). Veritabanını MySQL'e taşıdıysan veritabanı bu yedeğe girmez; onu ayrıca yedekle.
- Güncelleyici hata vermeden eski sürümde kalırsa PHP eklentisinin sürümü uyuşmuyor olabilir (README örneği: LinkStack PHP 8.2 kullanırken `php-sqlite3` paketinin `php8.3-sqlite3` paketini göstermesi). Bu durumda elle güncelleyip çıkan hataya bak.
- Docker'da kalıcı veri alanı bağlamadan başlatma; proje kalıcı depolama kurmanı öneriyor.

## Bağlantılar

- Repo: https://github.com/LinkStackOrg/LinkStack
- Site: https://linkstack.org
- Docker sürümü: https://github.com/LinkStackOrg/linkstack-docker
- Topluluk sunucuları: https://linkstack.org/instances
- Temalar: https://linkstack.org/themes
- Sürümler: https://github.com/LinkStackOrg/LinkStack/releases (son sürüm v4.8.8, 22 Ekim 2026)
- Issues: https://github.com/LinkStackOrg/LinkStack/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-29-2 videosu için hazırlandı: https://www.youtube.com/shorts/JXBGDpGShx4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
