---
repo: koala73/worldmonitor
url: https://github.com/koala73/worldmonitor
lisans: AGPL-3.0
surum: v2.11.11 (2026-12-07)
readme_tarihi: 2026-12-01
dogrulama: denenmedi
bolum: 2026-W50-3
ozet: Dünyadaki haberleri, çatışmaları, deniz ve hava trafiğini, piyasaları tek haritada canlı gösteren açık kaynak izleme panosu.
---

# World Monitor — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

World Monitor, dünyada olup biteni tek ekranda toplar: haber akışları, çatışmalar, askerî uçuşlar, deniz yollarındaki darboğazlar, piyasalar, siber olaylar ve iklim. Üç boyutlu küre ve düz harita görünümü var; haberleri yapay zekâ kısa özetlere çevirir, 31 ülke için canlı bir istikrarsızlık puanı hesaplar. Tarayıcıda, masaüstü uygulamasında ve terminalde çalışır; agent'lar için MCP sunucusu da var. README'ye göre yapay zekâ kısmı Ollama ile yerelde, API anahtarı olmadan çalışabilir. Kaynak kodu AGPL-3.0 lisanslı.

## Gereksinimler

- Yalnız bakmak için: bir tarayıcı (https://www.worldmonitor.app) ya da masaüstü uygulaması (Windows, macOS, Linux).
- Terminal panosu için Node.js (`npx`).
- Kendi sunucunda çalıştırmak için Docker.
- Geliştirmek için Node.js 24 (`.nvmrc` dosyasında yazan sürüm). Bazı veri kaynakları ayrıca anahtar ister; liste `.env.example` dosyasında.

## Kurulum

Kendi sunucunda, Docker ile tek komut (pano, Redis, gemi verisi aktarıcısı ve başlangıç verisi):

```bash
curl -fsSL https://www.worldmonitor.app/install.sh | bash
```

Bu komut internetten inen bir script'i doğrudan çalıştırır; önce script'i okumak iyi olur. `./worldmonitor` klasörüne kurar, gerekli gizli değerleri üretir ve servisleri başlatır. `--dir`, `--port`, `--no-seed`, `--no-build` seçenekleri `bash -s --` sonrasına yazılır.

Geliştirme için:

```bash
git clone https://github.com/koala73/worldmonitor.git
cd worldmonitor
npm install
npm run dev
```

## İlk çalıştırma

Kurmadan denemenin en kısa yolu terminal panosu (API anahtarı istemez):

```bash
npx worldmonitor
```

Sunucuya kurduysan ya da geliştirme sürümünü başlattıysan tarayıcıda http://localhost:3000 adresini aç. Uygulama hiçbir ortam değişkeni olmadan çalışır. Konuya özel sürümler:

```bash
npm run dev:tech       # tech.worldmonitor.app
npm run dev:finance    # finance.worldmonitor.app
npm run dev:commodity  # commodity.worldmonitor.app
npm run dev:happy      # happy.worldmonitor.app
npm run dev:energy     # energy.worldmonitor.app
```

Agent'ını bağlamak istersen MCP sunucusunun adresi: `https://worldmonitor.app/mcp`

## Sık takılınan yerler

- `npm install` "Invalid comparator: file:vendor/braces" hatasıyla durursa Node.js sürümün eskidir (Debian 12 ve Raspberry Pi OS'ta 18 gelir). nvm ile Node.js 24 kur; klasörün içinde `nvm install` doğru sürümü seçer.
- Port doluysa `.env.local` dosyasındaki `DEV_PORT` ile değiştir.

## Bağlantılar

- Repo: https://github.com/koala73/worldmonitor
- Site: https://www.worldmonitor.app
- Kendi sunucunda kurulum: https://github.com/koala73/worldmonitor/blob/main/SELF_HOSTING.md
- Belgeler: https://www.worldmonitor.app/docs/documentation
- Sürümler: https://github.com/koala73/worldmonitor/releases
- Issues: https://github.com/koala73/worldmonitor/issues
- Video: Haftanın Popüler Repoları, 9–11 Aralık 2026 Cuma bölümü (listenin 2. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-3 bölümü](../bolumler/2026-W50-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=m2JY2KerDI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
