---
repo: schlagmichdoch/PairDrop
url: https://github.com/schlagmichdoch/PairDrop
lisans: GPL-3.0
surum: v1.11.5 (2026-12-21)
readme_tarihi: 2025-02-11
dogrulama: denenmedi
bolum: trend-short/t2027-01-01-3
ozet: Telefon, tablet ve bilgisayar arasında tarayıcıdan dosya ve metin gönderen açık kaynak araç.
---

# PairDrop — kurulum ve ilk örnek

> **Bu belge, README'nin 11 Şubat 2025 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

PairDrop, aynı ağdaki cihazlar arasında tarayıcı üzerinden fotoğraf, belge ve metin gönderir. Dosyalar cihazdan cihaza (peer-to-peer) gider. Farklı ağlardaki cihazlar için geçici ortak oda açabilir ya da iki cihazı 6 haneli kod veya QR koduyla kalıcı eşleyebilirsin. AirDrop'tan esinlenmiş, Snapdrop'un devamı. Lisansı GPL-3.0.

## Gereksinimler

- Yalnız kullanmak için: güncel bir tarayıcı.
- Kendi sunucunda çalıştırmak için: Docker ya da Node.js ve npm.
- Kendi sunucunda farklı ağlar arasında aktarım için ayrıca bir TURN sunucusu gerekir.

## Kurulum

Kullanmak için kurulum gerekmez: iki cihazda da https://pairdrop.net adresini aç.

README kurulum komutu içermiyor; kendi sunucunda çalıştırma adımları reponun `docs/host-your-own.md` belgesinden (17 Ağustos 2024). Docker ile:

```bash
docker run -d --restart=unless-stopped --name=pairdrop -p 127.0.0.1:3000:3000 ghcr.io/schlagmichdoch/pairdrop
```

Node.js ile:

```bash
git clone https://github.com/schlagmichdoch/PairDrop.git && cd PairDrop
```

```bash
npm install
```

```bash
npm start
```

Sunucu varsayılan olarak 3000 numaralı portu dinler.

## İlk çalıştırma

1. İki cihazı aynı ağa bağla ve ikisinde de PairDrop'u aç.
2. Ekranda öbür cihaz görünür; üzerine dokunup dosyayı seç.
3. Karşı taraf isteği kabul edince aktarım başlar. Birden çok dosya ZIP olarak iner.
4. Cihazlar farklı ağdaysa geçici bir ortak oda aç ya da cihazları eşle.

Telefonda ana ekrana eklemek için Android'de Chrome ya da Samsung Browser, iOS'ta Safari gerekir (SSS belgesi).

## Sık takılınan yerler

- Kendi sunucunda `X-Forwarded-For` başlığını ayarlayan bir proxy kullan; yoksa bütün istemciler ağları farklı olsa da birbirini görür.
- Bazı tarayıcılarda kalıcı eşleme, bildirim, kopyalama düğmesi ve uygulama olarak kurma yalnız HTTPS ile çalışır.
- Kendi sunucunda ağlar arası aktarım çalışmıyorsa TURN sunucusu tanımlı değildir.

## Bağlantılar

- Repo: https://github.com/schlagmichdoch/PairDrop
- Site: https://pairdrop.net
- Kendi sunucunda çalıştırma: https://github.com/schlagmichdoch/PairDrop/blob/master/docs/host-your-own.md
- Sağ tık ve paylaş menüsü: https://github.com/schlagmichdoch/PairDrop/blob/master/docs/how-to.md
- SSS: https://github.com/schlagmichdoch/PairDrop/blob/master/docs/faq.md
- Issues: https://github.com/schlagmichdoch/PairDrop/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-01-3 videosu için hazırlandı: https://www.youtube.com/shorts/gFkUdp7slD0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
