---
repo: westpoint-io/mimik
url: https://github.com/westpoint-io/mimik
lisans: MIT
surum: desktop-v1.4.0 (2026-12-15)
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: trend-short/t2026-12-21-8
ozet: Tıklamalarını, işaretlenmiş ekran görüntüleriyle adım adım kılavuza çeviren, hesap ve bulut istemeyen tarayıcı eklentisi ve masaüstü uygulaması.
---

# Mimik — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Mimik, yaptığın bir işi kaydederek adım adım kılavuza çevirir. Kaydı başlatırsın, işi yaparsın; her anlamlı hareket (düğme ve bağlantı tıklamaları, form girişleri, klavye kısayolları, pano işlemleri, sürükleme, sayfa geçişleri) bir adım olur ve tıklanan yer vurgulanıp yakınlaştırılmış bir ekran görüntüsü alır. Kayıt sırasında sesle anlatabilir, sonra düzenleyip tekrar oynatabilir ya da dışa aktarabilirsin. Tarayıcı eklentisi bir sekmeyi, masaüstü uygulaması ekrandaki herhangi bir uygulamayı kaydeder. README'ye göre ikisi de tamamen bilgisayarında çalışır: sunucu, hesap ve telemetri yok. Yapay zekâ açıklamaları ve seslendirme isteğe bağlı. Lisansı MIT.

## Gereksinimler

- Tarayıcı eklentisi: Chrome, Firefox ya da Edge.
- Masaüstü uygulaması: Windows (`.exe`) ya da Linux x86_64 (`.deb`, `.AppImage`, `.rpm`). macOS sürümü README'de "yakında" diye geçiyor.
- Linux'ta kayıt için X11 oturumu gerekir.

## Kurulum

README kurulumu komutla değil, mağaza ve indirme bağlantılarıyla anlatıyor:

- **Chrome:** Chrome Web Store'daki Mimik sayfasından ekle.
- **Firefox:** Firefox Add-ons sayfasından ekle.
- **Edge:** Microsoft Edge Add-ons sayfasından ekle.
- **Windows ve Linux masaüstü:** reponun Releases sayfasından kendi dosyanı indir. Ubuntu 24.04 ve sonrasında `.deb` dosyasını kur; README'ye göre AppImage orada açılışta kapanıyor.

Mağaza bağlantıları README'deki tablodadır.

## İlk çalıştırma

1. Eklentiyi ya da masaüstü uygulamasını aç ve kaydı başlat.
2. Belgelemek istediğin işi her zamanki gibi yap. Kısa bir ara için **Pause**, devam için **Resume** kullan.
3. Kaydı bitir; her adım işaretlenmiş ekran görüntüsüyle kılavuza düşer.
4. Kılavuzu düzenle, sonra tekrar oynat ya da dışa aktar.

Smart blur (hassas alanları bulanıklaştırma) ve Guide Me (kılavuzu sayfa üzerinde tekrar oynatma) canlı bir web sayfası istediği için yalnız eklentide var; öbür özellikler iki tarafta da çalışır.

## Bağlantılar

- Repo: https://github.com/westpoint-io/mimik
- Site: https://mimik.westpoint.io
- Sürümler: https://github.com/westpoint-io/mimik/releases (son masaüstü sürümü desktop-v1.4.0, 15 Aralık 2026)
- Issues: https://github.com/westpoint-io/mimik/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-21-8 videosu için hazırlandı: https://www.youtube.com/shorts/vl5IjLUAo5U. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
