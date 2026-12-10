---
repo: prometheus/prometheus
url: https://github.com/prometheus/prometheus
lisans: Apache-2.0
surum: v3.16.0 (2026-11-05)
readme_tarihi: 2026-10-21
dogrulama: denenmedi
bolum: trend-short/t2026-12-09-7
ozet: Hedeflerden düzenli aralıklarla metrik toplayan, PromQL ile sorgulatan ve koşul gerçekleşince alarm veren açık kaynak monitoring sistemi ve zaman serisi veritabanı.
---

# Prometheus — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Prometheus, sistemleri ve servisleri izleyen bir Cloud Native Computing Foundation projesidir. Ayarladığın hedeflerden belirli aralıklarla metrik toplar, kural ifadelerini değerlendirir, sonuçları gösterir ve bir koşul gerçekleşince alarm tetikler. README'nin saydığı ayırt edici özellikler: metrik adı ve anahtar/değer boyutlarıyla çok boyutlu veri modeli, PromQL sorgu dili, dağıtık depolamaya bağımlı olmayan tek sunucu düğümleri ve HTTP ile çekme (pull) modeli. Lisansı Apache-2.0.

## Gereksinimler

- Hazır ikili için yalnız işletim sistemine uygun indirme; Docker ile denemek için Docker.
- Kaynaktan derlemek için Go (go.mod'daki sürüm ya da üstü), Node.js (.nvmrc'deki sürüm ya da üstü) ve npm 10 ve üstü.

## Kurulum

README'nin önerdiği yol, prometheus.io'nun indirme bölümündeki son production sürümünün hazır ikilisidir: https://prometheus.io/download/

Docker ile denemek için:

```bash
docker run --name prometheus -d -p 127.0.0.1:9090:9090 prom/prometheus
```

Kaynaktan:

```bash
git clone https://github.com/prometheus/prometheus.git
cd prometheus
```

```bash
make build
./prometheus --config.file=your_config.yml
```

## İlk çalıştırma

Docker komutundan sonra Prometheus http://localhost:9090/ adresinde açılır. Kaynaktan derlediysen `your_config.yml` yerine kendi ayar dosyanı ver; README örnek ayar dosyasını gösteriyor: https://github.com/prometheus/prometheus/blob/main/documentation/examples/prometheus.yml

## Sık takılınan yerler

- `go install` ile derlersen Prometheus web dosyalarını `web/ui/static` altından okur; bu yüzden klonlanan reponun kökünden çalıştırılmalı ve React arayüzü `make assets` ya da `make build` ile ayrıca derlenmeli. `make build` dosyaları ikilinin içine gömer.
- `make docker` hedefi yalnız projenin CI'ı içindir; yerelde tam çalışan imaj üretmez (README).

## Bağlantılar

- Repo: https://github.com/prometheus/prometheus
- Belgeler: https://prometheus.io/docs/introduction/install/
- İndirme: https://prometheus.io/download/
- Issues: https://github.com/prometheus/prometheus/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-09-7 videosu için hazırlandı: https://www.youtube.com/shorts/9D_gSlY4KOs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
