---
repo: HuskerMinion/techo5
url: https://github.com/HuskerMinion/techo5
lisans: MIT
surum: v1.6.84 (2026-12-19)
readme_tarihi: 2026-12-20
dogrulama: denenmedi
bolum: 2026-W51
ozet: Amazon Echo Show, Echo Dot ve benzeri akıllı ekranlarda Fire OS ile Alexa'yı kaldırıp yerine Alpine Linux koyan, cihazı Amazon bulutu olmadan Home Assistant'a bağlayan açık yazılım.
---

# TECHO5 — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

TECHO5 (Tech Echo 5), akıllı ekranları ve hoparlörleri hızlı ve gizli Home Assistant cihazlarına çeviren açık bir yazılımdır. Fire OS ile Alexa'yı (ya da cihazın kendi Android'ini) kaldırıp yerine küçük bir Alpine Linux ve tek bir Go servisi koyar. Echo Show'larda kendi dokunmatik ekranı, uyandırma sözcüğü cihazda algılanan bir sesli asistan uydusu, SSH ve iki bölmeli kablosuz güncelleme gelir; Amazon bulutu kullanılmaz. README'ye göre desteklenenler: Echo Show 5 ve Show 8 (iki nesil), Echo Spot, Echo Dot 2–5. nesil, Echo 2. nesil, Echo Input, Lenovo ThinkSmart View ve Skylight Calendar 15. Kilit açmadan kurulan bir Android uygulaması (TECHO5 Panel) da var: Meta Portal ve Android 7.1+ tabletler için. Lisansı MIT.

README bunu açıkça "hobi projesi, ürün değil" diye tanımlar: yedeklerini sakla, pürüz bekle.

## Gereksinimler

Echo Show 5 için README'nin listesi:

- Kilidi açılmış bir Echo Show 5; üzerinde LineageOS 18.1 çalışıyor ya da zip dosyası elinde olmalı (kurucu onu TWRP'den kendisi de koyabilir). 2. nesil için amonet-cronos kilit açma ve README'de bağlantısı verilen ROM'un 2026-09-04 derlemesi (v0.4; daha yeni v0.5 henüz desteklenmiyor); 1. nesil için amonet-checkers ve aynı LineageOS'un `checkers` derlemesi (v0.7).
- USB kablosu.
- Python 3, `adb` ve `fastboot` kurulu bir bilgisayar (Windows, Linux ya da macOS).
- Home Assistant.

Gerisi (önyükleme imajı ve kök dosya sistemi) her sürümle hazır gelir; README'ye göre hiçbir şey derlenmez. Kilit açma adımları cihaza göre değişir; README yeni başlayanları `docs/getting-started.md` belgesine yönlendirir.

## Kurulum

Echo Show 5 (README):

```
git clone https://github.com/HuskerMinion/techo5
cd techo5
python3 tools/install-show.py
```

Kurucu cihazı bulur, adını sorar, bir şey silmeden önce bir kez onay ister (betikten kullanmak için `--serial`, `--name` ve `--force` alır), sürümü indirip denetler, önyükleme imajını yazar, bölme deposunu kurar, USB seri konsolu üzerinden kurulumu yapar ve Home Assistant anahtarının nerede tutulduğunu yazdırır. Echo Show 5 1. nesil ve Echo Show 8 1. nesil aynı komutla kurulur; kurucu nesli kendisi tanır.

Farklı kurulan cihazlar (README):

- Echo Show 8 2. nesil: LineageOS yok; kilit açmadan sonra `tools/install-athena.py` TWRP'den TECHO5'in kendi çekirdeğini ve sistemini koyar, önce bütün bölümleri yedekler. Adımlar: `docs/install-athena.md`.
- Skylight Calendar 15: kilit açma gerekmez; `tools/install-skylight.py` önce bütün belleği yedekler. Yalnız D156.V1.3 donanım yazılımını tanır, başkasını reddeder. Adımlar: `docs/install-skylight.md`.

Her adımın elle yapılışı ve sorun giderme: `docs/install.md`.

## İlk çalıştırma

Kurulum bitince cihaz Home Assistant'a eklenir; sonraki güncellemeler Home Assistant'tan gelir (README). Fotoğraf, hava durumu, kamera, müzik ve gece ayarları sırasıyla `docs/setup.md` belgesinde anlatılır. README adım adım bir "ilk görev" örneği vermiyor.

## Sık takılınan yerler

- Echo Show 8'in iki neslini kutu ya da ilan değil, etiketteki model numarası ayırır: C7H6N3 1. nesil, A8H3N2 2. nesil. İkinci el alırken etikete bak (README).
- v1.0.1'den önce kurulmuş bir Show 8 1. nesil, hızlı bir dokunuşla sesi açınca kameranın kapalı kalmaması için yeni önyükleme imajı ister (`docs/install.md`, "updating the boot image").
- Echo Show 5 2. nesilde ROM'un v0.5 sürümü henüz desteklenmiyor; v0.4 kullan (README).
- Skylight için yükleyici moduyla geri dönüş henüz denenmemiş; yedeği sakla (README).
- Kilit açma ve yazılım yükleme cihazın garantisini ve Amazon hizmetlerini etkiler; adımlar geri dönüşü zor işlemler içerir.

## Bağlantılar

- Repo: https://github.com/HuskerMinion/techo5
- Başlangıç rehberi: repodaki `docs/getting-started.md`; kurulum ayrıntıları `docs/install.md`; ayarlar `docs/setup.md`
- Sürümler: https://github.com/HuskerMinion/techo5/releases (son sürüm v1.6.84, 19 Aralık 2026)
- Issues: https://github.com/HuskerMinion/techo5/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51 bölümü](../bolumler/2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=BwmwCLxhRsc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
