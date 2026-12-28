---
repo: Zen-Labs-Corp/hatamoto
url: https://github.com/Zen-Labs-Corp/hatamoto
lisans: Apache-2.0
surum: v1.5.10 (2026-12-23)
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: trend-short/t2026-12-27-9
ozet: Sayfa düzenleyici, SEO, form ve çoklu dili tek Go programında toplayan, kendi sunucunda çalışan CMS.
---

# Hatamoto — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Hatamoto, web siteni kendi sunucunda yönettiğin bir CMS'tir. Görsel sayfa düzenleyici, içerik türleri, çoklu dil, SEO, cache, form, yorum, yönlendirme, medya kütüphanesi, REST API ve MCP tek bir Go programında gelir; yanında yalnız Postgres ister. WordPress dışa aktarımından içerik alabilir. Lisansı Apache-2.0.

## Gereksinimler

- Tek komutluk kurulum için Ubuntu 22.04, 24.04 ya da 26.04 LTS veya Debian 12 / 13 kurulu yeni bir VPS, en az 1 GB RAM, root erişimi ve açık 80 ile 443 portları (install-vps belgesi). Alan adı önerilir, zorunlu değil.
- Ya da Docker (Postgres'i de başlatır).
- Ya da Linux / macOS için hazır program ve kendi Postgres'in.

## Kurulum

Sunucuda:

```sh
curl -fsSL https://hatamoto.dev/install.sh | sudo sh
```

Bu komut Postgres, Hatamoto ve otomatik HTTPS için Caddy'yi kurar; gecelik yedek ve imzalı otomatik güncellemeyi açar. Script'i çalıştırmadan önce nasıl doğrulayacağın install-vps belgesinde.

Docker ile:

```sh
git clone https://github.com/Zen-Labs-Corp/hatamoto.git && cd hatamoto
docker compose up
```

README'deki `docker-compose.yml` örneği v1.5.2 etiketini kullanıyor; README etiketi son sürümle değiştirmeni söylüyor.

## İlk çalıştırma

1. Sunucu ilk açılışta log'a bir kurulum adresi yazar. Docker'da görmek için:

```sh
docker compose logs hatamoto
```

2. Adresi açıp hesabını ve siteni oluştur.
3. Yönetim paneli kendine özel bir adreste durur; `hatamoto admin-url` komutu bu adresi istediğin zaman yazar.

Kurmadan bakmak için saat başı sıfırlanan herkese açık demo: https://demo.hatamoto.dev

## Sık takılınan yerler

- Kullanım istatistiği gönderimi açık gelir. Settings > Updates altındaki **Share usage stats with Hatamoto** anahtarıyla ya da `HATAMOTO_TELEMETRY=off` ile kapanır.
- Plugin SDK'si v0; küçük sürümler arasında değişebilir (README).
- Alan adı vermezsen kurulum sslip.io adresi kullanır; belge canlı site için kendi alan adını öneriyor.
- hatamoto.io, aynı ekibin ayrı barındırma hizmetidir; kendi sunucunda kurmak için gerekmez.

## Bağlantılar

- Repo: https://github.com/Zen-Labs-Corp/hatamoto
- Site ve belgeler: https://hatamoto.dev · https://hatamoto.dev/docs
- VPS kurulumu: https://github.com/Zen-Labs-Corp/hatamoto/blob/main/docs/site/getting-started/install-vps.md
- Sürümler: https://github.com/Zen-Labs-Corp/hatamoto/releases
- Issues: https://github.com/Zen-Labs-Corp/hatamoto/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-27-9 videosu için hazırlandı: https://www.youtube.com/shorts/JGJka59irI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
