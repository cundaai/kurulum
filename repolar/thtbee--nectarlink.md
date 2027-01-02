---
repo: thtbee/nectarlink
url: https://github.com/thtbee/nectarlink
lisans: GPL-3.0
surum: v0.1.8 (2026-12-31)
readme_tarihi: 2026-12-31
dogrulama: denenmedi
bolum: 2026-W53-3
ozet: Android telefonu bilgisayara bağlayıp bildirim, mesaj, arama, pano, dosya ve ekranı iki tarafta ortak kullandıran uygulama.
---

# NectarLink — kurulum ve ilk örnek

> **Bu belge, README'nin 31 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

NectarLink, Android telefonunla bilgisayarını birbirine bağlıyor. Bildirimleri bilgisayarda görüp yanıtlıyor, mesajlara ve aramalara oradan bakıyorsun. Pano ortak; dosyalar iki yöne de gidiyor. Telefonun ekranını pencerede kullanabiliyor ya da telefonu web kamerası yapabiliyorsun. Cihazlar kendi ağında doğrudan ve uçtan uca şifreli konuşuyor; hesap yok. Arayüzde Türkçe de var.

## Gereksinimler

- Telefon: Android 8.0 ya da üstü.
- Windows 10 (2004 ve sonrası) ya da Windows 11.
- Linux: Ubuntu 24.04 ya da üstü, Debian 13, Fedora 40 ya da üstü.
- macOS 14.4 ya da üstü; Mac sürümü henüz önizleme.

## Kurulum

Windows, Mac ve Android dosyaları: https://github.com/thtbee/nectarlink/releases/latest ya da https://nectarlink.org/download. Uygulamayı hem bilgisayara hem telefona kur.

Linux'ta tek komut:

```bash
curl -fsSL https://github.com/thtbee/nectarlink/releases/latest/download/install.sh | sh
```

Flatpak istersen topluluk deposu FlatPark:

```bash
flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak remote-add --if-not-exists --user flatpark https://dl.flatpark.org/flatpark.flatpakrepo
flatpak install --user flatpark org.nectarlink.desktop
```

## İlk çalıştırma

1. Bilgisayardaki kurulum ekranı bir QR kodu gösterir; telefonla tara. İstersen telefondaki listeden bilgisayarı seçip 6 haneli kodu karşılaştır.
2. Paylaşmak istediklerine izin ver. Her özelliğin cihaz başına ayrı düğmesi var; hassas olanlar sen açana kadar kapalı.
3. Telefon uygulamalarını pencerede açmak gibi özellikler için telefondaki uygulamada Wireless debugging'i bir kez ayarla. Root gerekmiyor.

## Sık takılınan yerler

- Windows dosyası henüz kod imzalı değil, SmartScreen uyarabilir. Mac uygulaması da Apple imzalı değil; ilk açılış adımları docs/guide/getting-started.md dosyasında.
- README'ye göre bazı ülkelerde Google Play Protect APK'yı engelliyor; çözüm yolları docs/guide/troubleshooting.md dosyasında. Dosyayı yalnız resmî sayfadan indir; korumayı duraklatırsan kurulumdan sonra yeniden aç.
- GitHub sürümlerinde günlük kullanım sayımı açık geliyor. Settings > Storage and privacy altındaki "Send a daily count" ile kapatılıyor.

## Bağlantılar

- Repo: https://github.com/thtbee/nectarlink
- Site: https://nectarlink.org
- Kullanım kılavuzu: https://github.com/thtbee/nectarlink/blob/main/docs/guide/README.md
- Gizlilik ve güvenlik: https://github.com/thtbee/nectarlink/blob/main/docs/guide/privacy-and-security.md
- Issues: https://github.com/thtbee/nectarlink/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-3 bölümü](../bolumler/2026-W53-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=CVk_HqmWe7o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
