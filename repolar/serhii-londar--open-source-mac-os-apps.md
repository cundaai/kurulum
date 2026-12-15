---
repo: serhii-londar/open-source-mac-os-apps
url: https://github.com/serhii-londar/open-source-mac-os-apps
lisans: CC0-1.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-13
dogrulama: denenmedi
bolum: 2026-W50
ozet: macOS için açık kaynak uygulamaları kategorilere ayırarak toplayan, 1.400'den fazla uygulamalık "awesome" liste.
---

# Awesome macOS Open Source Applications — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bu repo bir program değil, macOS için açık kaynak uygulamaların derlenmiş bir listesi ("awesome list"). README'nin 13 Aralık 2026 hâlinde 53 kategoride 1.418 uygulama var: yapay zekâ, ses, yedekleme, tarayıcı, sohbet, veritabanı, geliştirme, editörler, grafik, verimlilik, yardımcı araçlar ve daha fazlası. Her satırda uygulamanın reposu, kısa açıklaması, varsa sitesi ve yazıldığı diller (Swift, TypeScript, Rust…) yazar. Amaç ücretsiz açık kaynak uygulamaları bulmak ve onlara katkı vermeye başlamak. Listenin lisansı CC0-1.0 (kamu malı); listedeki her uygulamanın lisansı kendine aittir.

## Gereksinimler

- Listeyi okumak için yalnız tarayıcı.
- Listedeki bir uygulamayı kurmak için o uygulamanın kendi README'sindeki gereksinimler (macOS sürümü, Apple Silicon ya da Intel vb.). Bazı satırlarda en düşük macOS sürümü ad yanında yazar, örneğin `(macOS 15.0++)`.
- Listeye katkı için GitHub hesabı.

## Kurulum

Kurulacak bir yazılım yok; README de kurulum anlatmıyor. Listeyi kullanmak için:

- GitHub'da README'yi aç (https://github.com/serhii-londar/open-source-mac-os-apps) ya da reponun sitesini kullan (https://serhii-londar.github.io/open-source-mac-os-apps/).
- README'nin başındaki **Contents** bölümünden ya da en üstteki kısa kategori bağlantılarından (Audio, Backup, Browser, Dev, Utilities…) istediğin kategoriye atla.
- Beğendiğin uygulamanın satırındaki bağlantıdan reposuna git; kurulumu ve lisansı o reponun README'sinden öğren. Listedeki uygulamalar bu repo tarafından denetlenmiş ya da imzalanmış değildir; kurmadan önce kaynağına bak.
- Yeni ya da popüler uygulamaları takip etmek için README Telegram kanalını öneriyor: https://t.me/opensourcemacosapps

## İlk çalıştırma

Çalıştırılacak bir şey yok; ilk kullanım bir kategoriye göz atıp bir uygulama seçmek. Listeye uygulama eklemek istersen CONTRIBUTING.md'ye göre pull request açılır:

1. Önce aynı öneri daha önce yapılmış mı diye ara.
2. Her öneri için ayrı bir pull request aç.
3. README.md'yi değil, `applications.json` dosyasını düzenle; uygulamayı `title` alanına göre alfabetik sıraya ekle. Kategoriler `categories` alanından kendiliğinden üretilir (alt kategori için `parent/child`, örneğin `"development/git"`).
4. Açıklama kısa olsun ve nokta ile bitsin; satır sonu boşluklarını temizle.

CONTRIBUTING.md'deki kayıt biçimi:

```json
        {
            "categories": [
                "development",
                "development/git"
            ],
            "icon_url": "URL to application icon",
            "languages": [
                "Language name"
            ],
            "official_site": "Official site link",
            "app_store_url": "Optional Mac App Store link (apps.apple.com)",
            "repo_url": "Link to repository",
            "screenshots": [
                "Screenshot url 1",
                "Screenshot url 2"
            ],
            "short_description": "Description of repository.",
            "title": "Name of application"
        }
```

`app_store_url` isteğe bağlıdır.

## Sık takılınan yerler

- Son commit'i olmayan ya da README'si açık veya İngilizce olmayan projeler listeye alınmaz (CONTRIBUTING.md).
- Güncel Xcode'da derlenmeyen, güncellenmeyen, kullanımdan kalkmış ya da lisansı olmayan projeler listeden çıkarılabilir (CONTRIBUTING.md).

## Bağlantılar

- Repo: https://github.com/serhii-londar/open-source-mac-os-apps
- Site: https://serhii-londar.github.io/open-source-mac-os-apps/
- Katkı kuralları: https://github.com/serhii-londar/open-source-mac-os-apps/blob/master/CONTRIBUTING.md
- Telegram kanalı: https://t.me/opensourcemacosapps
- Issues: https://github.com/serhii-londar/open-source-mac-os-apps/issues
- Video: Haftanın Popüler Repoları, 7–13 Aralık 2026 Pazartesi bölümü (listenin 7. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50 bölümü](../bolumler/2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=uBaBwABImDU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
