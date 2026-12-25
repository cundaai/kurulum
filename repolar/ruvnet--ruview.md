---
repo: ruvnet/RuView
url: https://github.com/ruvnet/RuView
lisans: MIT
surum: ruview-harness-v0.9.2 (2026-10-12)
readme_tarihi: 2026-10-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-23-5
ozet: Sıradan WiFi sinyallerinden kamera olmadan odadaki varlığı, hareketi, nefes ve kalp atışını algılamayı hedefleyen açık kaynak algılama platformu.
---

# RuView — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

RuView, WiFi sinyallerini (CSI) mekânsal bilgiye çeviren bir algılama platformu. README'ye göre kamera ya da giyilebilir cihaz olmadan, duvar arkasından ve karanlıkta insanları algılar, nefes ve kalp atışını ölçer, hareketi izler ve odaları takip eder. Ucuz ESP32 kartlarıyla çalışır; Home Assistant'a MQTT ile, Apple Home, Google Home ve Alexa'ya köprü ya da Matter üzerinden bağlanır. Asansördeki kişi sayısı, toplantı odası doluluğu, su sızıntısı gibi işler için hazır modül kataloğu vardır. README'nin kendi dürüstlük tablosu, WiFi'dan poz (iskelet) tahmininin farklı olgunlukta olduğunu söyler: varlık ve MM-Fi poz modelleri ölçülmüş, cihaz üstündeki ilk poz modeli ise hedefin altında ve henüz bağlanmamış. Lisansı MIT.

## Gereksinimler

- Donanımsız deneme için Docker (benzetilmiş veri).
- Canlı algılama için ESP32-S3 ya da ESP32-C6 kartı, esptool ya da ESP-IDF (`idf.py`).
- Python kütüphanesi için Python (paket Linux, macOS ve Windows için derlenmiş geliyor).
- İsteğe bağlı: kalıcı depolama için Cognitum Seed cihazı ve Node.js betikleri.

## Kurulum

Seçenek 1, Docker (donanım gerekmez; `RUVIEW_API_TOKEN` zorunlu, yoksa container 64 koduyla çıkar):

```bash
docker pull ruvnet/wifi-densepose:latest
export RUVIEW_API_TOKEN=$(openssl rand -hex 32)   # required; the container exits 64 without it
docker run -p 127.0.0.1:3000:3000 -e RUVIEW_API_TOKEN ruvnet/wifi-densepose:latest
```

Seçenek 2a, ESP32-S3 ile canlı algılama: firmware'i yükle, WiFi'ı tanımla (`COM9`, `<WIFI_ADI>` ve `<WIFI_PAROLASI>` yerine kendi değerlerini yaz):

```bash
python -m esptool --chip esp32s3 --port COM9 --baud 460800 \
  write_flash 0x0 bootloader.bin 0x8000 partition-table.bin \
  0xf000 ota_data_initial.bin 0x20000 esp32-csi-node.bin
python firmware/esp32-csi-node/provision.py --port COM9 \
  --ssid "<WIFI_ADI>" --password "<WIFI_PAROLASI>" --target-ip 192.168.1.20
```

Seçenek 2b, ESP32-C6:

```bash
cd firmware/esp32-csi-node
idf.py set-target esp32c6 && idf.py build
idf.py -p COM6 flash
```

Seçenek 4, Python (PyPI):

```bash
pip install ruview                        # or: pip install wifi-densepose
pip install "ruview[client]"              # or: pip install "wifi-densepose[client]"
```

## İlk çalıştırma

Docker seçeneğinde container çalışınca http://localhost:3000 adresini aç; veriler benzetilmiş olarak gelir. ESP32 kartlarını Docker'a bağlamak için ayrıca UDP kaynak koruması (`RUVIEW_UDP_ALLOW`) gerekir; ayrıntısı docs/user-guide.md içindeki "Receiving ESP32 frames in Docker" bölümünde. Home Assistant için README tek bir `--mqtt` bayrağıyla bağlandığını söylüyor (docs/integrations/home-assistant.md).

## Sık takılınan yerler

- README açıkça uyarıyor: tek antenli tek bir ESP32 akışı ince poz bilgisini taşımıyor; canlı tek-ESP32 17 noktalı poz özelliği "ilk deneme, hedefin altında" etiketiyle anlaşılmalı (issue #509, #645).
- Eski `archive/v1` poz başlığının ağırlığı yok; ondan gerçek poz çıktısı bekleme (README).
- Duman ve yangın modülü README'ye göre yasal duman alarmının yerini tutmaz.

## Bağlantılar

- Repo: https://github.com/ruvnet/RuView
- Kullanıcı rehberi: https://github.com/ruvnet/RuView/blob/main/docs/user-guide.md
- Home Assistant: https://github.com/ruvnet/RuView/blob/main/docs/integrations/home-assistant.md
- Önceden eğitilmiş model: https://huggingface.co/ruvnet/wifi-densepose-pretrained
- Sürümler: https://github.com/ruvnet/RuView/releases
- Issues: https://github.com/ruvnet/RuView/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-23-5 videosu için hazırlandı: https://www.youtube.com/shorts/PkpV2qZNAGQ. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
