---
repo: nano-muse/nanoMuse
url: https://github.com/nano-muse/nanoMuse
lisans: GPL-3.0
surum: v1.0.12 (2026-12-23)
readme_tarihi: 2026-12-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-27-10
ozet: Telefonda, bilgisayarda ve tarayıcıda aynı hesapla çalışan açık kaynak kişisel agent.
---

# nanoMuse — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

nanoMuse, bütün cihazlarında çalışan kişisel bir agent'tır. Android'de ve bilgisayarda ekranı kendisi kullanarak iş yapar; uygulama kapalıyken çalışmayı sürdürür, seni hatırlar ve geri alınamayacak bir işten önce sorar. Telefon, masaüstü ve web aynı konuşmayı gösterir. iPhone ve iPad'de sistem izin vermediği için ekranı kullanamaz. Lisansı GPL-3.0-or-later.

## Gereksinimler

- Android 8.0+ (arm64), iPhone / iPad (TestFlight beta), macOS 12+, Windows 10+ ya da Linux.
- Oturum açmak için e-posta adresi ya da Çin anakarası telefon numarası.
- Model: topluluk sunucusunda hesap başına sınırlı ücretsiz kullanım var; bitince kendi API anahtarın ya da desteklenen bir aboneliğin gerekir (docs/own-key.md).

## Kurulum

README uygulamalar için komut vermiyor; hazır dosyalar son sürüm sayfasında: https://github.com/nano-muse/nanoMuse/releases/latest

- Android: `nanoMuse-1.0.12-arm64.apk`.
- iPhone / iPad: README'deki TestFlight bağlantısı.
- macOS: Apple Silicon ya da Intel `.dmg` dosyası. Uygulama notarize edilmemiş; ilk açılışta sağ tıklayıp *Open* seç.
- Windows: `.exe` dosyası; uyarıda bir kez *Run anyway*.
- Linux: AppImage, `.deb` ya da `tar.gz`.

Kendi relay sunucunu Docker ile kurmak için, klonladığın repoda:

```bash
bash scripts/self-host.sh --local
```

## İlk çalıştırma

1. Kurmadan görmek istersen tarayıcı demosu: https://demo.nanomuse.dev/ (oturum açmak gerekir).
2. Uygulamayı aç ve oturum aç; başlangıç kullanım hakkıyla model hazır gelir.
3. Ona bir iş yaz. Onay istediğinde ne yapacağını okuyup karar ver.
4. Aynı hesapla ikinci cihazında oturum aç; konuşma orada da görünür.

README hazır bir ilk görev örneği vermiyor.

## Sık takılınan yerler

- Oturum açıkken konuşma metni relay üzerinden geçer; dosyalar ve ekran görüntüleri üretildiği cihazda kalır. nanoMuse Cloud istek ve cevap kaydı alabilir; ayrıntı docs/privacy.md içinde.
- Her şeyi kendi elinde tutmak için iki yol var: kendi anahtarınla sunucusuz kullanım ya da kendi relay'in (docs/self-hosting.md).
- Ekranı kullanan bir agent'a banka ya da parola ekranı açık bırakma; oturum açma adımlarını kendin yap.

## Bağlantılar

- Repo: https://github.com/nano-muse/nanoMuse
- Site ve belgeler: https://nanomuse.cn/ · https://nanomuse.cn/docs/
- Kendi anahtarın: https://github.com/nano-muse/nanoMuse/blob/main/docs/own-key.md
- Kendi sunucun: https://github.com/nano-muse/nanoMuse/blob/main/docs/self-hosting.md
- Sürümler: https://github.com/nano-muse/nanoMuse/releases
- Issues: https://github.com/nano-muse/nanoMuse/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-27-10 videosu için hazırlandı: https://www.youtube.com/shorts/XBi4LPjbU3o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
