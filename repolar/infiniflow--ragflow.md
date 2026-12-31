---
repo: infiniflow/ragflow
url: https://github.com/infiniflow/ragflow
lisans: Apache-2.0
surum: v1.1.0 (2026-12-07)
readme_tarihi: 2026-12-24
dogrulama: denenmedi
bolum: trend-short/t2026-12-30-8
ozet: Kendi belgelerine soru sorup cevabı kaynağıyla almanı sağlayan açık kaynak RAG motoru.
---

# RAGFlow — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

RAGFlow, belgelerini okuyup dil modellerine bağlam sağlayan bir RAG (Retrieval-Augmented Generation) motorudur. Word, PowerPoint, Excel, PDF, taranmış sayfa, resim ve web sayfalarını işler. Karmaşık soruları parçalara bölüp birkaç turda arar ve cevapta kaynağı gösterir. Belgelerden wiki, zihin haritası ve zaman çizelgesi de üretebilir. Lisansı Apache-2.0.

## Gereksinimler

- Önerilen başlangıç: 4 CPU çekirdeği, 16 GB RAM, 50 GB boş disk.
- Docker 24.0.0 ve Docker Compose v2.26.1 ya da üstü.
- Bir dil modeli, embedding ve reranker için servis adresi ve API anahtarı.
- README Docker kurulumunda macOS'un şu an desteklenmediğini söylüyor.

## Kurulum

1. Elasticsearch kullanıyorsan değere bak; 262144'ten küçükse yükselt:

```bash
sysctl vm.max_map_count
```

```bash
sudo sysctl -w vm.max_map_count=262144
```

2. Repoyu indir:

```bash
git clone https://github.com/infiniflow/ragflow.git
```

3. Docker klasörüne geç, sürümü seç ve başlat:

```bash
cd ragflow/docker
```

```bash
git checkout v1.1.0
```

```bash
docker compose -f docker-compose.yml up -d
```

## İlk çalıştırma

1. Hazır olduğunu denetle (HTTP 200 dönmeli):

```bash
curl -f http://localhost/api/v1/system/healthz
```

2. Tarayıcıda `http://IP_OF_YOUR_MACHINE` adresini aç (varsayılan port 80) ve oturum aç.
3. Model sağlayıcı sayfasında dil modeli, embedding ve reranker'ı ekle: model adı, servis adresi, API anahtarı.
4. Sonraki adımlar için README quickstart kılavuzuna yönlendiriyor.

## Sık takılınan yerler

- Başlamıyorsa günlüğe bak:

```bash
docker logs --tail 50 ragflow-cpu
```

- `vm.max_map_count` ayarı yeniden başlatınca sıfırlanır; kalıcı olması için `/etc/sysctl.conf` dosyasına yaz.
- Port, parola ve belge motoru ayarları `docker/.env` ve `docker/docker-compose.yml` içinde. İnternete açmadan önce varsayılan parolaları değiştir.
- 1.0 açık kaynak sürümünde DeepDoc yerleşim, OCR ve tablo tanımayı CPU ile yapar.

## Bağlantılar

- Repo: https://github.com/infiniflow/ragflow
- Site ve belgeler: https://ragflow.io
- API anahtarı ayarı: https://ragflow.io/docs/dev/llm_api_key_setup
- Quickstart: https://github.com/infiniflow/ragflow/blob/main/docs/quickstart.mdx
- Issues: https://github.com/infiniflow/ragflow/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-30-8 videosu için hazırlandı: https://www.youtube.com/shorts/4nrW-7L26bg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
