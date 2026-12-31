---
repo: AprilNEA/OpenLogi
url: https://github.com/AprilNEA/OpenLogi
lisans: Apache-2.0
surum: v0.9.0 (2026-11-03)
readme_tarihi: 2026-12-02
dogrulama: denenmedi
bolum: 2026-W53-2
ozet: Logitech fare, klavye ve web kameralarını hesap açmadan ayarlayan, Options+ yerine kullanılabilen açık kaynak uygulama.
---

# OpenLogi — kurulum ve ilk örnek

> **Bu belge, README'nin 2 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Linux ayrıntıları reponun docs/INSTALL-linux.md, komut satırı örnekleri docs/USAGE.md belgesinden (30 Aralık 2026'da okundu).

## Ne işe yarar

OpenLogi, Logitech Options+ yerine kullanılabilen yerel bir uygulama. Fare düğmelerine ve klavye tuşlarına yeni görev veriyor; işaretçi hızını, kaydırma tekerini, klavye ışığını ve web kamerası ayarlarını değiştiriyor. Pil durumunu gösteriyor, uygulamaya göre ayrı profil tutuyor. Hesap istemiyor, kullanım verisi toplamıyor. Linux'ta da çalışıyor. Logitech ile bağlantısı yok. Lisansı Apache-2.0 (README rozeti MIT/Apache-2.0 diyor).

## Gereksinimler

- macOS 13 ya da üstü (Apple Silicon ya da Intel),
- ya da GLIBC 2.35 ve üstü olan bir Linux (Ubuntu 22.04 düzeyi),
- ya da Windows (Windows 11'de denenmiş).
- Bir Logitech cihazı: Bolt ya da Unifying alıcı, Bluetooth ya da kablolu bağlantı.

## Kurulum

Önce Logi Options+ uygulamasını (Linux'ta Solaar'ı da) kapat; alıcıyı aynı anda tek uygulama kullanabilir.

macOS:

```sh
brew install --cask openlogi
```

Linux: önce dağıtımının paket yöneticisiyle `minisign` kur, sonra (`sudo` olmadan) çalıştır:

```sh
curl -fsSL https://github.com/AprilNEA/OpenLogi/releases/latest/download/install.sh | sh
```

Arch Linux:

```sh
yay -S openlogi
```

Windows: https://openlogi.org/download/windows adresinden `.msi` kurulum dosyasını indir.

## İlk çalıştırma

1. OpenLogi'yi aç. macOS sorduğunda **Accessibility** ve **Input Monitoring** izinlerini ver.
2. Cihaz listesinden fareni ya da klavyeni seç.
3. Bir düğmeye tıkla ve yeni görevini seç: kısayol, metin, uygulama ya da birkaç adımlık iş akışı.
4. Komut satırından eşleşmiş cihazları ve pil durumunu görmek için:

```sh
openlogi list
```

## Sık takılınan yerler

- README uygulamanın henüz kararlı olmadığını, özelliklerin ve ayar dosyasının değişebileceğini söylüyor.
- macOS'ta Karabiner-Elements, değiştirdiği Bluetooth klavyeyi kilitliyor. O klavye için Settings → Devices altında **Modify events** seçeneğini kapat.
- OpenLogi ya da Options+ kapatıldıktan sonra bir düğme çalışmıyorsa (OpenLogi agent'ı kapalıyken):

```sh
openlogi diag controls --reset
```

## Bağlantılar

- Repo: https://github.com/AprilNEA/OpenLogi
- Site: https://openlogi.org
- Türkçe README: https://github.com/AprilNEA/OpenLogi/blob/master/docs/README.tr.md
- Linux kurulumu: https://github.com/AprilNEA/OpenLogi/blob/master/docs/INSTALL-linux.md
- Komut satırı: https://github.com/AprilNEA/OpenLogi/blob/master/docs/USAGE.md

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-2 bölümü](../bolumler/2026-W53-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Yn4V899kyTY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
