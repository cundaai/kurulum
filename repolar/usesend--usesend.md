---
repo: usesend/useSend
url: https://github.com/usesend/useSend
lisans: AGPL-3.0
surum: v1.11.0 (2026-12-11)
readme_tarihi: 2026-03-27
dogrulama: denenmedi
bolum: yerine/y2026-W50
ozet: E-postaları Amazon SES üzerinden gönderen; panel, REST API ve SMTP desteği sunan açık kaynak e-posta gönderim altyapısı.
---

# useSend — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Mart 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

useSend, uygulamanın e-postalarını göndermek için açık kaynak bir altyapıdır; geliştiricileri onu Resend, SendGrid ve Postmark'a alternatif olarak tanıtıyor. Arka planda e-postaları Amazon SES ile gönderir. Alan adı ekleme, işlem e-postaları, REST API, SMTP desteği, zamanlanmış gönderim ve webhook desteği var; panelde teslim edilen, açılan, tıklanan ve geri dönen postaları görürsün. Kişi listelerini yönetip bülten gibi toplu e-postalar da gönderebilirsin; abonelikten çıkma işini useSend üstlenir. README'ye göre proje beta aşamasında; gelen e-posta desteği henüz yok. Lisansı AGPL-3.0.

## Gereksinimler

- README'ye göre çalıştırırken veritabanı, Redis ve AWS bağlantı bilgilerini ortam değişkenleriyle vermen gerekir.
- Docker yolu için Docker ya da kullandığın bir container barındırma hizmeti.

## Kurulum

README kurulumu adım adım anlatmıyor; iki yol gösteriyor:

- **Docker:** useSend'in Docker imajı iki yerde yayımlanıyor: DockerHub'da `usesend/usesend`, GitHub Container Registry'de `ghcr.io/usesend/usesend`. İmajı birinden çekip istediğin container ortamında çalıştırabilirsin; veritabanı, Redis ve AWS bağlantıları için ortam değişkenlerini vermen gerekir. Ayrıntılı ayarlar reponun `docker/README.md` dosyasında.
- **Yerelde geliştirme:** README, yerel kurulum için ayrıntılı rehbere yönlendiriyor: https://docs.usesend.com/get-started/local

## İlk çalıştırma

README ilk açılıştan sonrasını anlatmıyor. Özellik listesine göre panelden alan adı ekleyip işlem e-postası ve bülten gönderebiliyorsun; adımlar için belgelere bak.

## Bağlantılar

- Repo: https://github.com/usesend/useSend
- Site: https://useSend.com
- Yerel kurulum rehberi: https://docs.usesend.com/get-started/local
- Docker ayarları: https://github.com/usesend/useSend/blob/main/docker/README.md
- DockerHub: https://hub.docker.com/r/usesend/usesend

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki ["Boşuna para ödeme" derlemesi y2026-W50](../bolumler/yerine-y2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=EszXvfE0qZk. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
