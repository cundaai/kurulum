---
repo: archtechx/tenancy
url: https://github.com/archtechx/tenancy
lisans: MIT
surum: v3.10.1 (2026-08-05)
readme_tarihi: 2025-10-29
dogrulama: denenmedi
bolum: trend-short/t2026-12-13-10
ozet: Laravel uygulamasına, uygulama kodunu değiştirmeden otomatik multi-tenancy ekleyen paket.
---

# Tenancy for Laravel — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Ekim 2025 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Tenancy for Laravel (paket adı stancl/tenancy), Laravel uygulamana otomatik multi-tenancy ekler: tek uygulamayla birçok müşteriyi (tenant) ayrı ayrı yönetirsin. README'ye göre uygulama kodunda bir şey değiştirmen gerekmez: veritabanı bağlantısını değiştirmek için model trait'leri yok, Cache ve Storage gibi Laravel sınıflarını tenant'a duyarlı sınıflarla değiştirmek yok; tenant'ı alan adından (ikinci düzey alan adları dahil) kendisi tanır. Lisansı MIT.

## Gereksinimler

- Bir Laravel uygulaması ve PHP. README sürüm gereksinimlerini yazmıyor; belgelerde bak.

## Kurulum

README kurulum anlatmıyor; kurulum ve yapılandırma için belgelere yönlendiriyor: https://v4.tenancyforlaravel.com

## İlk çalıştırma

README bir ilk örnek vermiyor. Belgelerdeki kurulum ve hızlı başlangıç bölümlerini izle; tenant tanıma varsayılan olarak alan adına göre çalışır.

## Bağlantılar

- Repo: https://github.com/archtechx/tenancy
- Site: https://tenancyforlaravel.com
- Belgeler: https://v4.tenancyforlaravel.com
- Sürümler: https://github.com/archtechx/tenancy/releases (son sürüm v3.10.1, 5 Ağustos 2026)
- Issues: https://github.com/archtechx/tenancy/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-13-10 videosu için hazırlandı: https://www.youtube.com/shorts/E5CVVjv41rs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
