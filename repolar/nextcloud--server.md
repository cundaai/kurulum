---
repo: nextcloud/server
url: https://github.com/nextcloud/server
lisans: AGPL-3.0
surum: v35.0.4 (2026-12-10)
readme_tarihi: 2026-06-10
dogrulama: denenmedi
bolum: trend-short/t2026-12-14-1
ozet: Dosyalarını, rehberini ve takvimini kendi seçtiğin sunucuda tutup cihazlar arasında eşitleyen ve paylaşan açık kaynak bulut sunucusu.
---

# Nextcloud Server — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Haziran 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Nextcloud Server, dosyalarını, rehberini, takvimini ve daha fazlasını kendi seçtiğin bir sunucuda tutar. README'ye göre verilerini cihazların arasında eşitler, istediğin kişilere erişim vererek paylaşmanı ve birlikte çalışmanı sağlar. Takvim, Rehber, Posta ve Görüntülü Görüşme gibi uygulama mağazasındaki yüzlerce uygulamayla genişler. Güvenlik için şifreleme, HackerOne ödül programı ve iki adımlı doğrulama var. Lisansı AGPL-3.0. Kendi sunucunda çalıştırdığında kurulum, yedek ve güncelleme senin sorumluluğunda.

## Gereksinimler

- README sunucu gereksinimlerini yazmıyor; Nextcloud'u kendi donanımına kurmak için yönetici belgelerine bakılır: https://docs.nextcloud.com
- Repo PHP ile yazılmış. Geliştirme ortamı için README geliştirici belgesine yönlendiriyor (aşağıda).

## Kurulum

README, son kullanıcı için adım adım kurulum komutu vermiyor; dört yol sayıyor:

- Nextcloud'un web sitesinden ya da uygulamalardan bir sağlayıcıda hesap açmak.
- Sunucuyu kendi donanımına kurmak ya da hazır kurulum paketlerinden (appliance) birini kullanmak.
- Nextcloud önceden kurulu gelen bir cihaz almak.
- Nextcloud'u senin ya da şirketin için barındıran bir hizmet sağlayıcı bulmak.

Bu repoyu kaynak koddan çalıştırmak (geliştirme) için README'nin adımları:

1. Yerel geliştirme ortamını kur: https://docs.nextcloud.com/server/latest/developer_manual/getting_started/devenv.html
2. Üçüncü taraf bileşenler git submodule olarak durur; klonladıktan sonra önce bunları başlat:

```bash
git submodule update --init
```

3. Normal sürümlerde gelen First run wizard ya da Activity gibi bazı uygulamalar `master` dalında yoktur; bunlar `apps` klasörüne klonlanarak elle kurulur.

README'ye göre git checkout'ları, `stable*` dallarıyla sürüm arşivleri gibi kullanılabilir; ancak bunlar canlı (production) sistemlerde asla kullanılmamalı.

## İlk çalıştırma

README ilk çalıştırma adımı vermiyor. Kendi sunucunu kurduysan yönetici belgelerindeki kurulum sihirbazını izle; bir sağlayıcıda hesap açtıysan masaüstü ve telefon uygulamalarıyla oturum açıp dosya eşitlemeye başlayabilirsin.

Katkı vermek isteyenler için README'nin akışı: iyi bir ilk issue seç, bir branch açıp değişikliğini yap, commit'lerini imzala:

```bash
git commit -sm "Your commit message"
```

Sonra pull request aç ve inceleme sırasında çıkan noktaları düzelt. Testler için PHPUnit, Behat, Vitest ve Playwright kullanılıyor.

## Bağlantılar

- Repo: https://github.com/nextcloud/server
- Site: https://nextcloud.com
- Belgeler: https://docs.nextcloud.com
- Geliştirme ortamı: https://docs.nextcloud.com/server/latest/developer_manual/getting_started/devenv.html
- Sürümler: https://github.com/nextcloud/server/releases (son sürüm v35.0.4, 10 Aralık 2026)
- Issues: https://github.com/nextcloud/server/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-14-1 videosu için hazırlandı: https://www.youtube.com/shorts/2_doaNYnkLw. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
