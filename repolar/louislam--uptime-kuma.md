---
repo: louislam/uptime-kuma
url: https://github.com/louislam/uptime-kuma
lisans: MIT
surum: 2.5.12 (2026-11-17)
readme_tarihi: 2026-11-24
dogrulama: denenmedi
bolum: 2026-W48
ozet: Sitelerini, sunucularını ve servislerini kendi sunucunda izleyip kesintide Telegram, Slack, e-posta gibi 90'dan fazla kanaldan haber veren, durum sayfası da sunan izleme aracı.
---

# uptime-kuma — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Uptime Kuma, kendi sunucunda çalıştırdığın (self-hosted), kullanımı kolay bir izleme aracı; "Uptime Robot" benzeri bir şeyi kendin barındırmak için yazılmış. README'ye göre HTTP(s), TCP, HTTP(s) anahtar kelime, HTTP(s) JSON sorgusu, WebSocket, Ping, DNS kaydı, Push, Steam oyun sunucusu ve Docker container'larını izler; 20 saniyelik aralıklarla kontrol edebilir.

Bir şey düştüğünde Telegram, Discord, Gotify, Slack, Pushover, e-posta (SMTP) ve toplam 90'dan fazla bildirim servisiyle haber verir. Birden çok durum sayfası açabilir, bunları kendi alan adlarına bağlayabilirsin; ping grafiği, sertifika bilgisi, proxy ve iki aşamalı doğrulama (2FA) desteği var. Arayüz birçok dilde. Lisansı MIT.

Kurmadan denemek için README'de geçici bir demo sunucusu var (Frankfurt): https://demo.kuma.pet/start-demo — bütün veriler 10 dakika sonra silinir.

## Gereksinimler

- Docker yolu için Docker (Compose yolu için `docker compose`).
- Docker'sız kurulum için (README'deki liste):
  - Debian, Ubuntu, Fedora, ArchLinux gibi yaygın Linux dağıtımları, ya da Windows 10 (x64), Windows Server 2012 R2 (x64) ve üstü. FreeBSD, OpenBSD, NetBSD, Replit ve Heroku desteklenmiyor.
  - [Node.js](https://nodejs.org/en/download/) 20.4 ya da üstü
  - [Git](https://git-scm.com/downloads)
  - Arka planda çalıştırmak için [pm2](https://pm2.keymetrics.io/)
- Veri klasörü yerel bir dizin ya da volume olmalı; NFS gibi ağ dosya sistemleri desteklenmiyor.

## Kurulum

**Docker Compose ile:**

```bash
mkdir uptime-kuma
cd uptime-kuma
curl -o compose.yaml https://raw.githubusercontent.com/louislam/uptime-kuma/master/compose.yaml
docker compose up -d
```

**Tek Docker komutuyla:**

```bash
docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:2
```

Yalnız bu bilgisayardan erişilsin istiyorsan port kısmını `-p 127.0.0.1:3001:3001` olarak ver (README: `docker run ... -p 127.0.0.1:3001:3001 ...`).

**Docker'sız:**

```bash
git clone https://github.com/louislam/uptime-kuma.git
cd uptime-kuma
npm run setup

# Option 1. Try it
node server/server.js

# (Recommended) Option 2. Run in the background using PM2
# Install PM2 if you don't have it:
npm install pm2 -g && pm2 install pm2-logrotate

# Start Server
pm2 start server/server.js --name uptime-kuma
```

PM2 ile çalışırken konsol çıktısını görmek ve bilgisayar açılınca kendiliğinden başlatmak için:

```bash
# If you want to see the current console output
pm2 monit

# If you want to add it to startup
pm2 startup && pm2 save
```

Daha fazla seçenek ya da reverse proxy arkasında çalıştırma için README wiki'deki ayrıntılı kurulum sayfasını gösteriyor: https://github.com/louislam/uptime-kuma/wiki/%F0%9F%94%A7-How-to-Install

## İlk çalıştırma

Üç yolun hepsinde Uptime Kuma bütün ağ arayüzlerinde 3001 portundan açılır: tarayıcıda `http://localhost:3001` ya da `http://<SUNUCU_IP>:3001`.

README bundan sonraki adımları (ilk açılışta yönetici hesabı oluşturma, ilk izleyiciyi ve bildirimi ekleme) anlatmıyor; bunlar arayüzün içinde yapılır. İlk denemeyi dışarıya açmadan yapmak istiyorsan Docker komutunu `127.0.0.1:3001` ile çalıştır.

Güncelleme için README wiki'deki sayfayı gösteriyor: https://github.com/louislam/uptime-kuma/wiki/%F0%9F%86%99-How-to-Update

## Sık takılınan yerler

- Veri klasörünü NFS gibi bir ağ dosya sistemine bağlama; desteklenmiyor. Yerel bir klasör ya da Docker volume kullan (README'deki uyarı).
- Google'da çıkan ilk sonuç `uptimekuma.co` resmî site değil, projeyle ilgisi yok; README kurulumu bu GitHub reposundaki rehberden yapmanı öneriyor.
- Docker komutu varsayılan olarak 3001 portunu bütün ağa açar; yalnız yerelden erişim için `-p 127.0.0.1:3001:3001` kullan.
- FreeBSD, OpenBSD, NetBSD, Replit ve Heroku desteklenmiyor.
- Geliştirici sorular için e-postaya yanıt vermediğini söylüyor; GitHub Issues ya da r/UptimeKuma subreddit'ini kullan.

## Bağlantılar

- Repo: https://github.com/louislam/uptime-kuma
- Site: https://uptime.kuma.pet
- Canlı demo: https://demo.kuma.pet/start-demo
- Ayrıntılı kurulum: https://github.com/louislam/uptime-kuma/wiki/%F0%9F%94%A7-How-to-Install · Güncelleme: https://github.com/louislam/uptime-kuma/wiki/%F0%9F%86%99-How-to-Update
- Docker Hub: https://hub.docker.com/r/louislam/uptime-kuma
- Bildirim servislerinin listesi: https://github.com/louislam/uptime-kuma/tree/master/src/components/notifications
- Sürümler: https://github.com/louislam/uptime-kuma/releases (son sürüm 2.5.12, 17 Kasım 2026)
- Issues: https://github.com/louislam/uptime-kuma/issues · Subreddit: https://www.reddit.com/r/UptimeKuma/
- Video: Haftanın Popüler Repoları, 23–29 Kasım 2026 bölümü (listenin 10. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W48 bölümü](../bolumler/2026-W48.md) videosu için hazırlandı: https://www.youtube.com/watch?v=qD5hwLwbUyM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
