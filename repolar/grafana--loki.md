---
repo: grafana/loki
url: https://github.com/grafana/loki
lisans: AGPL-3.0
surum: v3.7.11 (2026-11-27)
readme_tarihi: 2026-11-06
dogrulama: denenmedi
bolum: 2026-W50-2
ozet: Log içeriğini değil yalnız etiketleri indeksleyen, Prometheus'tan esinlenmiş, ucuz ve kolay işletilen açık kaynak log toplama sistemi.
---

# Loki — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Loki, Grafana Labs'in yatayda ölçeklenen, yüksek erişilebilirlikli ve çok kiracılı (multi-tenant) log toplama sistemidir; kendini "Prometheus gibi, ama loglar için" diye tanıtır. Logların tam metnini indekslemez: sıkıştırılmış logları saklar, yalnız her log akışının etiketlerini (label) indeksler. Bu yüzden işletmesi daha basit ve daha ucuzdur. Prometheus'ta kullandığın etiketlerin aynısıyla metriklerden loglara geçebilirsin; Kubernetes Pod logları için özellikle uygundur, Pod etiketleri kendiliğinden alınır. README'ye göre tipik yığın üç parçadır: logları toplayıp gönderen Alloy, logları saklayıp sorguları işleyen Loki ve logları sorgulayıp gösteren Grafana. Prometheus'tan farkı metrik yerine log üzerine olması ve verinin çekme (pull) yerine itme (push) ile gelmesidir. Lisansı AGPL-3.0 (bazı parçalar için Apache-2.0 istisnaları LICENSING.md'de).

## Gereksinimler

- Hazır kurulum için resmî kurulum belgesindeki yollardan birinin gereksinimleri (README kurulumu adım adım anlatmıyor, belgeye yönlendiriyor).
- Kaynaktan derlemek için güncel bir Go sürümü; README, Makefile'daki sürümü öneriyor. Unix sistemlerde isteğe bağlı olarak `make`.
- Logları görmek için Grafana (README: Loki desteği Grafana v6.0 ve üstünde yerleşik), logları göndermek için Grafana Alloy.

## Kurulum

README kurulumu kendi içinde anlatmıyor; resmî belgelere yönlendiriyor:

- Loki kurulumu: https://grafana.com/docs/loki/latest/installation/
- Alloy kurulumu (log gönderen agent): https://grafana.com/docs/loki/latest/send-data/alloy/
- Başlangıç rehberi: https://grafana.com/docs/loki/latest/get-started/

Bu belge kendi makinende ücretsiz çalıştırma yolunu anlatır. Grafana Labs'in barındırılan ücretli hizmeti Grafana Cloud da Loki sunar; README bu seçeneği anlatmıyor.

README'nin verdiği tek komutlu yol, kaynaktan derleyip tek makinede, bağımlılıksız çalıştırmaktır:

```bash
# Checkout source code
$ git clone https://github.com/grafana/loki
$ cd loki

# Build binary
$ go build ./cmd/loki

# Run executable
$ ./loki -config.file=./cmd/loki/loki-local-config.yaml
```

Unix sistemlerde `make` ile de derlenebilir (`go build` komutuna ek parametreler katar):

```bash
# Build binary
$ make loki

# Run executable
$ ./cmd/loki/loki -config.file=./cmd/loki/loki-local-config.yaml
```

## İlk çalıştırma

1. Yukarıdaki komutlarla Loki'yi `loki-local-config.yaml` ayarıyla tek makinede başlat.
2. Logları Loki'ye göndermek için Alloy'u kur ve ayarla (Alloy belgesi). Docker kapsayıcılarının loglarını doğrudan göndermek için README Docker Driver Client'ı da anıyor: https://grafana.com/docs/loki/latest/clients/docker-driver/
3. Grafana'da Loki'yi veri kaynağı olarak ekle ve logları sorgula: https://grafana.com/docs/loki/latest/operations/grafana/ Komut satırından sorgulamak için LogCLI: https://grafana.com/docs/loki/latest/query/logcli/

Birden çok kiracıyı yerelde denemek için README şunu veriyor: ayarda `auth_enabled` true olmalı ve kiracıya özel ayarlar için bir runtime config verilmeli.

```bash
# Build binary
$ make loki

# Run executable
./loki -config.file=./cmd/loki/loki-local-multi-tenant-config.yaml -runtime-config.file=./cmd/loki/loki-overrides.yaml
```

README adım adım bir "ilk sorgu" örneği vermiyor; akış README'nin bağlantı verdiği belgelerden çıkarıldı.

## Sık takılınan yerler

- Promtail artık yığında değil: README'ye göre Promtail özellik olarak tamamlanmış sayılıyor, log toplamanın yeni geliştirmeleri Grafana Alloy'da. Eski rehberlerde Promtail görürsen Alloy'u kullan.
- Helm chart taşındı: 16 Mart 2026'dan itibaren Loki'nin Helm chart'ı grafana-community/helm-charts deposuna ayrıldı; Loki reposundaki chart yalnız GEL kullanıcıları için bakılıyor (README, issue #20705).
- Hata mesajlarıyla ilgili yardım için README'nin işaret ettiği Troubleshooting sayfası: https://grafana.com/docs/loki/latest/operations/troubleshooting/
- Arayüz (UI) sorunları Loki'ye değil Grafana reposuna bildirilmeli (README).

## Bağlantılar

- Repo: https://github.com/grafana/loki
- Belgeler: https://grafana.com/docs/loki/latest/ (geliştirme dalı için: https://grafana.com/docs/loki/next/)
- Sürüm yükseltme: https://grafana.com/docs/loki/latest/upgrading/
- Sürümler: https://github.com/grafana/loki/releases (son sürüm v3.7.11, 27 Kasım 2026)
- Issues: https://github.com/grafana/loki/issues · Topluluk forumu: https://community.grafana.com/c/grafana-loki/ · Slack: https://slack.grafana.com/ (#loki)
- Video: Haftanın Popüler Repoları, 7–9 Aralık 2026 bölümü

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-2 bölümü](../bolumler/2026-W50-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=67TdTcGYh8s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
