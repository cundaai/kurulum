---
repo: syncthing/syncthing
url: https://github.com/syncthing/syncthing
lisans: MPL-2.0
surum: v2.2.0 (2026-12-08)
readme_tarihi: 2024-12-16
dogrulama: denenmedi
bolum: 2026-W50
ozet: Dosyaları iki ya da daha çok bilgisayar arasında bulut olmadan, sürekli ve şifreli eşitleyen açık kaynak program.
---

# Syncthing — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Aralık 2024 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README kurulumu kendisi anlatmıyor, "getting started guide" ve Docker README'sine yönlendiriyor. Aşağıdaki adımlar bu iki belgeden (https://docs.syncthing.net/intro/getting-started.html ve README-Docker.md, 14 Aralık 2026'da okundu) alındı.

## Ne işe yarar

Syncthing, dosyaları iki ya da daha çok bilgisayar arasında sürekli eşitleyen bir programdır. Bir klasöre dosya eklediğinde, o klasörü paylaştığın öbür cihazlarda da belirir. Arada bir bulut hizmeti yok; cihazlar birbirleriyle doğrudan konuşur. README'deki hedefler önem sırasıyla: veri kaybına karşı güvenli, saldırganlara karşı güvenli, kolay kullanım, kendiliğinden çalışma, her yaygın bilgisayarda çalışma ve bireysel kullanıcı odaklı olma. Lisansı MPLv2.

## Gereksinimler

- Windows, macOS, Linux ya da başka bir yaygın işletim sistemi; Releases sayfasında her biri için hazır dosya var.
- Eşitlenecek en az iki cihaz, ikisinde de Syncthing.
- Yönetim arayüzü için tarayıcı (çerezleri kabul etmeli).
- İsteğe bağlı: Docker; kaynaktan derlemek için Go.

## Kurulum

Getting started belgesine göre işletim sistemine uygun son sürümü Releases sayfasından indirip aç: https://github.com/syncthing/syncthing/releases/latest. Debian ve Ubuntu kullanıcıları APT deposunu kullanabilir: https://apt.syncthing.net/. Program dosyasının adı `syncthing` (Windows'ta `syncthing.exe`). Windows, Mac ve Linux için topluluğun yaptığı grafik arayüzlü sürümler de var (README'deki "GUI implementations" bağlantısı).

Docker ile (README-Docker.md'deki örnek; `/wherever/st-sync` yerine eşitlenecek klasörün yolunu yaz):

```
$ docker pull syncthing/syncthing
$ docker run --network=host  -e STGUIADDRESS= \
    -v /wherever/st-sync:/var/syncthing \
    syncthing/syncthing:latest
```

Kaynaktan derleme (README): kaynak kodu indirdikten ya da git ile aldıktan sonra şu komut `./bin` altında program dosyalarını üretir:

```
go run build.go
```

## İlk çalıştırma

1. Komut satırında `syncthing` çalıştır (grafik ortamda dosyaya çift tıklamak da çalışır). İlk açılışta Syncthing ayarlarını ve anahtarlarını oluşturur, yönetim arayüzünü açar ve ev klasöründe `Sync` adında bir `Default Folder` oluşturur.
2. Tarayıcıda http://localhost:8384/ adresini aç.
3. Sağ üstte **Actions › Show ID** ile cihaz kimliğini (Device ID) gör.
4. İki cihazda da sağ altta **Add Remote Device**'a tıkla ve öbür cihazın kimliğini gir. Kaydettikten sonra cihazlar yaklaşık bir dakikada bağlanır. İki cihaz da birbirinin kimliğini eklemeden bağlantı kurulmaz; kimliklerin gizli olması gerekmez.
5. Aynı pencerede paylaşılacak klasörleri seç. Paylaşılınca bir cihazda klasöre eklenen dosyalar öbürüne eşitlenir.

Arka planda sürekli çalıştırma örnekleri reponun `etc` klasöründe (README).

## Sık takılınan yerler

- Cihazlar bağlanmıyorsa güvenlik duvarı ayarlarına bak (getting started belgesi, Firewall Setup rehberi); örnek günlükte Syncthing 22000 numaralı portu (TCP ve QUIC) dinliyor.
- Ayar değişiklikleri hemen yansımayabilir, özellikle yeniden başlatmadan sonra; hata mesajları için arayüze ve konsola bak (getting started belgesi).
- Docker'da varsayılan ağ kipi yerel IP adreslerinin bulunmasını engeller ve aktarım yavaşlar; README-Docker.md host ağ kipini (`--network=host`) kesinlikle öneriyor.
- Docker imajında arayüz varsayılan olarak `0.0.0.0:8384` adresini dinler; örnekteki `STGUIADDRESS=` bunu ayar dosyasındaki adrese (varsayılan `127.0.0.1`) döndürür. Arayüzü dışarıdan erişilir yaparsan kimlik doğrulama ve TLS aç (README-Docker.md).
- Syncthing ile ilgili bir güvenlik açığı bulursan forumda ya da issues'da değil, security@syncthing.net adresine e-postayla bildir (README).

## Bağlantılar

- Repo: https://github.com/syncthing/syncthing
- Site: https://syncthing.net/
- Getting started: https://docs.syncthing.net/intro/getting-started.html · Belgeler: https://docs.syncthing.net/
- Docker: https://github.com/syncthing/syncthing/blob/main/README-Docker.md
- Sürümler: https://github.com/syncthing/syncthing/releases (son sürüm v2.2.0, 8 Aralık 2026)
- Forum: https://forum.syncthing.net/ · Issues: https://github.com/syncthing/syncthing/issues
- Video: Haftanın Popüler Repoları, 7–13 Aralık 2026 Pazartesi bölümü (listenin 10. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50 bölümü](../bolumler/2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=uBaBwABImDU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
