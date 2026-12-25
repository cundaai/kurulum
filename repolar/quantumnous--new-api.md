---
repo: QuantumNous/new-api
url: https://github.com/QuantumNous/new-api
lisans: AGPL-3.0
surum: v1.0.0-rc.53 (2026-12-17)
readme_tarihi: 2026-11-27
dogrulama: denenmedi
bolum: trend-short/t2026-12-23-8
ozet: OpenAI, Claude ve Gemini gibi sağlayıcıları kendi sunucunda tek bir API arkasında toplayan, yönlendirme, erişim, kullanım ve maliyeti tek konsoldan yöneten açık kaynak yapay zekâ gateway'i.
---

# New API — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

New API, uygulamalar, agent'lar ve ekipler için kendi sunucunda çalışan bir yapay zekâ gateway'i. Üstteki model hizmetlerini (OpenAI, Anthropic, Google Gemini, Azure OpenAI, AWS Bedrock, Vertex AI, DeepSeek, Qwen ve uyumlu öbürleri) bağlar, istemcilere OpenAI, Claude ve Gemini uyumlu tek bir API sunar; model yönlendirme, erişim kontrolü, kullanım takibi ve maliyet hesabını bir web konsolunda toplar. README'ye göre ekipte yetkili model erişimini paylaşmak, her istemciyi yeniden ayarlamadan sağlayıcı değiştirmek ya da özel çok modelli bir hizmet işletmek için kullanılır. README, yalnız yasal ve yetkili kullanım için olduğunu, API anahtarlarının yasal yoldan alınması ve sağlayıcı koşullarına uyulması gerektiğini vurguluyor. Lisansı AGPL-3.0.

## Gereksinimler

- Docker (tek container, SQLite) ya da Docker Compose (New API + PostgreSQL + Redis).
- Ana veritabanı: SQLite, MySQL 5.7.8 ve üstü ya da PostgreSQL 9.6 ve üstü; isteğe bağlı Redis.
- Container platformu: Linux amd64 / arm64.
- En az bir üst sağlayıcının API anahtarı (`<API_ANAHTARI>`).

## Kurulum

Yerelde Docker ile tek kopya (SQLite, yalnız localhost'a bağlı):

```bash
mkdir -p data
docker run --name new-api -d --restart unless-stopped \
  -p 127.0.0.1:3000:3000 \
  -e TZ=Asia/Shanghai \
  -v "$(pwd)/data:/data" \
  calciumion/new-api:latest
```

Docker Compose ile (PostgreSQL + Redis):

```bash
git clone https://github.com/QuantumNous/new-api.git
cd new-api
```

Başlatmadan önce `docker-compose.yml` içindeki örnek veritabanı ve Redis parolalarını değiştir, kalıcı ve rastgele bir `SESSION_SECRET` ver (`openssl rand -hex 32`). Sonra:

```bash
docker compose up -d
docker compose logs -f new-api
```

## İlk çalıştırma

1. http://localhost:3000 adresini aç ve kurulum sihirbazında yönetici hesabını oluştur.
2. Üst sağlayıcının API anahtarıyla bir channel ekle, modelleri ve grubu seç, channel testini çalıştır.
3. Model fiyatlandırmasını ayarla, kullanıcının kotası ya da aboneliği olsun.
4. Konsolda aynı grup ve modellere erişen bir API anahtarı oluştur; OpenAI uyumlu istemcide base URL'yi `http://localhost:3000/v1` yap ve New API'nin verdiği anahtarı kullan.
5. Anahtarı `NEW_API_KEY` olarak ayarlayıp erişilebilir modelleri listele:

```bash
curl --fail-with-body http://localhost:3000/v1/models \
  -H "Authorization: Bearer ${NEW_API_KEY}"
```

## Sık takılınan yerler

- `.env.example`'ı kopyalamak değişkenleri container'a aktarmaz; değişkenleri Compose'un `environment` ya da `env_file` alanına yaz (README).
- HTTPS konsolu için `SESSION_COOKIE_SECURE=true` ve tam HTTPS kökeniyle `SESSION_COOKIE_TRUSTED_URL` gerekir.
- Üretimde `latest` yerine Releases'tan bir sürüm sabitle, yükseltmeden önce yedek al.

## Bağlantılar

- Repo: https://github.com/QuantumNous/new-api
- Site: https://www.newapi.ai
- Ortam değişkenleri: https://docs.newapi.ai/en/docs/installation/config-maintenance/environment-variables
- Sürümler: https://github.com/QuantumNous/new-api/releases (son sürüm v1.0.0-rc.53, 17 Aralık 2026)
- Issues: https://github.com/QuantumNous/new-api/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-23-8 videosu için hazırlandı: https://www.youtube.com/shorts/JEqpo22Dnf4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
