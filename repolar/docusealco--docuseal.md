---
repo: docusealco/docuseal
url: https://github.com/docusealco/docuseal
lisans: AGPL-3.0
surum: 3.4.5 (2026-12-28)
readme_tarihi: 2026-11-08
dogrulama: denenmedi
bolum: trend-short/t2027-01-02-2
ozet: PDF formu hazırlayıp karşı tarafa telefondan ya da bilgisayardan doldurtan ve imzalatan, kendi sunucunda çalışan açık kaynak platform.
---

# docuseal — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

DocuSeal, kendini DocuSign'a açık kaynak alternatif olarak tanıtan bir belge doldurma ve imzalama platformu. PDF üzerine imza, tarih, dosya, onay kutusu gibi alanlar yerleştirir, belgeyi bir ya da birden çok kişiye doldurtup imzalatırsın. İmzalama ekranı telefona uygun; README'ye göre imzalama 14 dilde, arayüz 7 dilde. E-postaları SMTP ile gönderir, dosyaları diskte ya da AWS S3, Google Storage ve Azure Cloud'da saklar; API ve webhook desteği var. Lisansı AGPL-3.0 (README, Section 7(b) ek koşullarını da belirtiyor).

Bu kurulum kendi sunucunda çalışır: bakım, yedek ve güncelleme sende. README, Türkiye'deki güvenli (nitelikli) elektronik imzadan söz etmiyor; hukuken bu imzayı gerektiren belgelerde yerine geçtiğini varsayma.

## Gereksinimler

- Docker; kendi alan adınla HTTPS için ayrıca Docker Compose ve sunucuna yönlendirilmiş bir DNS kaydı.
- Varsayılan veritabanı SQLite. İstersen `DATABASE_URL` ortam değişkeniyle PostgreSQL ya da MySQL kullanılır.
- E-posta göndermek için bir SMTP hesabı.

## Kurulum

Docker ile:

```sh
docker run --name docuseal -p 3000:3000 -v.:/data docuseal/docuseal
```

Docker Compose ile, kendi alan adında HTTPS üzerinden. Önce dosyayı sunucuna indir:

```sh
curl https://raw.githubusercontent.com/docusealco/docuseal/master/docker-compose.yml > docker-compose.yml
```

Sonra alan adını kendi adınla değiştirip başlat (sertifikayı Caddy alır; DNS kaydı sunucuyu göstermeli):

```sh
sudo HOST=your-domain-name.com docker compose up
```

README'de Heroku, Railway, DigitalOcean ve Render için tek tıkla kurulum düğmeleri de var.

## İlk çalıştırma

README kurulumdan sonraki adımları anlatmıyor; aşağıdaki sıra özellik listesinden çıkarıldı.

1. Docker komutundaki port eşlemesine göre tarayıcıda `http://localhost:3000` adresini aç.
2. Bir PDF yükle, imza ve tarih alanlarını belgenin üzerine yerleştir.
3. Belgeyi imzalayacak kişiyi ekle ve gönder. E-postayla göndermek için önce SMTP ayarını yap.

Kurmadan bakmak için README'nin verdiği canlı deneme: https://demo.docuseal.tech

## Sık takılınan yerler

- Docker komutundaki `-v.:/data`, veriyi komutu çalıştırdığın klasöre yazar; komutu kalıcı bir klasörde çalıştır.
- README bazı özellikleri "Pro Features" altında sayıyor: şirket logosu, kullanıcı rolleri, otomatik hatırlatma, SMS ile kimlik doğrulama, koşullu alanlar, CSV/XLSX ile toplu gönderim, SSO / SAML.

## Bağlantılar

- Repo: https://github.com/docusealco/docuseal
- Site: https://www.docuseal.com
- Sürümler: https://github.com/docusealco/docuseal/releases
- Lisans ek koşulları: https://github.com/docusealco/docuseal/blob/master/LICENSE_ADDITIONAL_TERMS
- Issues: https://github.com/docusealco/docuseal/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-02-2 videosu için hazırlandı (video henüz yayında değil). Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
