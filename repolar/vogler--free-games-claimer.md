---
repo: vogler/free-games-claimer
url: https://github.com/vogler/free-games-claimer
lisans: AGPL-3.0
surum: v1.8 (2025-05-13)
readme_tarihi: 2025-03-27
dogrulama: denenmedi
bolum: trend-short/t2026-12-25-4
ozet: Epic Games Store, Amazon Prime Gaming ve GOG'un dağıttığı ücretsiz oyunları hesabına ekleyen script'ler.
---

# free-games-claimer — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Mart 2025 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

free-games-claimer, Epic Games Store, Amazon Prime Gaming ve GOG'un dönem dönem dağıttığı ücretsiz oyunları otomatik bir Firefox ile hesabına ekler. Unreal Engine varlıkları için deneysel destek de var. Script'ler o an sunulan oyunları alır ve kapanır; düzenli çalışması için zamanlamayı sen kurarsın. Lisansı AGPL-3.0.

## Gereksinimler

- Windows, macOS ya da Linux; Raspberry Pi'de (3, 4, Zero 2) 64 bit işletim sistemi
- Docker (ya da podman) veya Node.js
- Oyun almak istediğin her mağazada hesap

## Kurulum

Docker ile tek komut:

```
docker run --rm -it -p 6080:6080 -v fgc:/fgc/data --pull=always ghcr.io/vogler/free-games-claimer
```

README, bu yolun şu an Epic Games'te captcha çıkardığını yazıyor (issue #183) ve düzelene kadar Epic için Docker'sız çalıştırmayı öneriyor.

Docker'sız kurulum:

1. Node.js kur.
2. Repoyu indir ya da klonla, terminalde klasörüne gir.
3. `npm install` çalıştır (Playwright kendi Firefox'unu indirir).
4. Bildirim istersen `pip install apprise` çalıştır.
5. Güncellemek için: `git pull; npm install`

## İlk çalıştırma

İstediğin mağazanın script'ini çalıştır:

```
node epic-games
node prime-gaming
node gog
```

İlk seferde her mağazaya giriş yapman gerekir; terminal e-posta, parola ve varsa tek kullanımlık kodu sorar. Girişi tarayıcıda kendin yapmak istersen terminalde Escape'e bas. Docker'da tarayıcıyı http://localhost:6080 adresinden görürsün; Docker'sız kullanımda tarayıcı gizlidir, `SHOW=1` ile görünür.

Düzenli çalıştırmak için Linux ve macOS'ta `crontab -e`, Windows'ta Görev Zamanlayıcı kullanılabilir. README script'leri her gün çalıştırmanın güvenli olduğunu yazıyor.

## Sık takılınan yerler

- Tarayıcı bağımlılıkları eksikse: `sudo npx playwright install firefox --with-deps`
- Ayarlar ortam değişkenleriyle ya da `data/config.env` dosyasıyla verilir (`EMAIL`, `PASSWORD`, `NOTIFY` gibi).
- README, parola ve OTP anahtarını düz metin saklamanın güvenlik riski olabileceği konusunda uyarıyor; her mağaza için ayrı, üretilmiş bir parola kullan.
- Docker'da VNC için varsayılan parola yoktur; gerekiyorsa `VNC_PASSWORD` ayarla.
- Prime Gaming'de başka mağazaların oyunları için hesap bağlamak ya da anahtarı elle kullanmak gerekir; anahtarlar `data/prime-gaming.json` dosyasına yazılır.

## Bağlantılar

- Repo: https://github.com/vogler/free-games-claimer
- Epic captcha kaydı: https://github.com/vogler/free-games-claimer/issues/183
- Zamanlama örneği: https://github.com/vogler/free-games-claimer/discussions/56
- Issues: https://github.com/vogler/free-games-claimer/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-25-4 videosu için hazırlandı: https://www.youtube.com/shorts/czANDD0UvQ0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
