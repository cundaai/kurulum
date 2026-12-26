---
repo: apache/kafka
url: https://github.com/apache/kafka
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-08-03
dogrulama: denenmedi
bolum: 2026-W52-3
ozet: Uygulamalar arasında olay akışını taşıyan, saklayan ve işleyen dağıtık platform.
---

# Apache Kafka — kurulum ve ilk örnek

> **Bu belge, README'nin 3 Ağustos 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README çoğunlukla kaynaktan derlemeyi anlatıyor; hazır paketle kurulum ve ilk örnek reponun yönlendirdiği kafka.apache.org/quickstart sayfasından (25 Aralık 2026'da okundu).

## Ne işe yarar

Apache Kafka, dağıtık bir olay akışı platformu. Bir uygulama olayları (ödeme, konum, sipariş, sensör ölçümü) bir konuya (topic) yazıyor; başka uygulamalar aynı olayları istedikleri zaman, istedikleri kadar okuyor. Olaylar diskte saklandığı için okununca silinmiyor. README'ye göre binlerce şirket veri hatlarında, akış analizinde ve sistemleri birbirine bağlamada kullanıyor. Repoda GitHub sürümü yayımlanmıyor; quickstart sayfası 4.4.0 sürümünü kullanıyor. Lisansı Apache-2.0.

## Gereksinimler

- Hazır paketle çalıştırmak için Java 17 ya da üstü (quickstart sayfası).
- Ya da Docker.

## Kurulum

En kısa yol, README'deki Docker komutu:

```bash
docker run -p 9092:9092 apache/kafka:latest
```

Hazır paketle: quickstart sayfasındaki bağlantıdan son sürümü indir, sonra:

```bash
tar -xzf kafka_2.13-4.4.0.tgz
cd kafka_2.13-4.4.0
```

Kaynaktan derlemek için README'deki komut:

```bash
./gradlew jar
```

## İlk çalıştırma

Aşağıdaki adımlar indirilen paket klasöründe çalışır. Docker ile başlattıysan 1. adımı atla.

1. Küme kimliği üret, veri klasörünü hazırla ve sunucuyu başlat:

```bash
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
bin/kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c config/server.properties
bin/kafka-server-start.sh config/server.properties
```

2. Başka bir terminalde bir konu oluştur:

```bash
bin/kafka-topics.sh --create --topic quickstart-events --bootstrap-server localhost:9092
```

3. Olay yaz (her satır ayrı bir olay; Ctrl-C ile çık):

```bash
bin/kafka-console-producer.sh --topic quickstart-events --bootstrap-server localhost:9092
```

4. Olayları baştan oku:

```bash
bin/kafka-console-consumer.sh --topic quickstart-events --from-beginning --bootstrap-server localhost:9092
```

## Sık takılınan yerler

- Kaynaktan derlerken README JDK 17 kullanılmasını istiyor; proje Java 17 ve 25 ile deneniyor. Desteklenen tek Scala sürümü 2.13.
- Eski yazılarda geçen ZooKeeper adımı yukarıdaki kurulumda yok; sunucu tek başına (`--standalone`) hazırlanıyor.

## Bağlantılar

- Repo: https://github.com/apache/kafka
- Quickstart: https://kafka.apache.org/quickstart · Site: https://kafka.apache.org/
- Docker belgesi: https://github.com/apache/kafka/blob/trunk/docker/README.md
- Issues: https://github.com/apache/kafka/issues
- Video: Haftanın Popüler Repoları, 23–25 Aralık 2026 bölümü (listenin 8. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-3 bölümü](../bolumler/2026-W52-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=fX9iKjDZyYU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
