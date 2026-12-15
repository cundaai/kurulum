---
repo: tashfeenahmed/freellmapi
url: https://github.com/tashfeenahmed/freellmapi
lisans: MIT
surum: v0.16.72 (2026-12-11)
readme_tarihi: 2026-12-11
dogrulama: denenmedi
bolum: trend-short/t2026-12-14-8
ozet: Onlarca sağlayıcının ücretsiz LLM kotalarını tek bir OpenAI uyumlu /v1 endpoint arkasında toplayan, sınıra takılan sağlayıcıdan sıradakine geçen kişisel deneme aracı.
---

# FreeLLMAPI — kurulum ve ilk örnek

> **Bu belge, README'nin 11 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

FreeLLMAPI, onlarca sağlayıcının ücretsiz kotalarını ve isteğe bağlı OpenAI uyumlu sohbet, embedding, görsel ve ses endpoint'lerini tek bir `/v1` API arkasında toplar. README'ye göre anahtarlar şifreli saklanır; bir router her istek için uygun modeli seçer, bir sağlayıcı sınıra takılınca sıradakine geçer ve her anahtarın kullanımını izleyerek ücretsiz kota sınırlarının altında kalmanı sağlar. Model kataloğu imzalı bir akıştan kendini günceller (ücretsiz kurulumlar aylık anlık görüntüyü alır). GitHub açıklamasına göre yalnız kişisel denemeler içindir. Lisansı MIT.

## Gereksinimler

- Tek satırlık kurulum için Docker.
- Kullanmak istediğin sağlayıcıların kendi API anahtarları (her sağlayıcının kendi kullanım koşulları geçerlidir).
- Windows'ta alternatif: Microsoft Store'daki masaüstü uygulaması. Android için deneysel Termux rehberi var.

## Kurulum

Tek satır (Docker gerekli; `~/freellmapi` klasörünü kurar, şifreleme anahtarı üretir, imajı çeker ve container'ı başlatır):

```bash
curl -fsSL https://freellmapi.co/install.sh | bash
```

Çalıştırmadan önce betiği okumak istersen: https://freellmapi.co/install.sh. README'ye göre yeniden çalıştırmak güvenli: `.env` dosyan ve şifreleme anahtarın korunur, container `:latest` sürümüne güncellenir.

Windows'ta en kolay yol Microsoft Store'daki imzalı masaüstü uygulaması: https://apps.microsoft.com/detail/9PBN6G8K2B7F. Releases sayfasındaki `.exe` aynı uygulamanın imzasız hâli.

Docker Compose, yerel geliştirme, canlı derleme, yerel ağ erişimi ve yedekler için reponun kurulum belgesi: docs/en/install/01-install.md

## İlk çalıştırma

1. http://localhost:3001 adresini aç. İlk ziyaret panel hesabını oluşturur.
2. **Keys** sayfasında sağlayıcı anahtarlarını ekle.
3. **Fallback Chain** sırasını isteğine göre düzenle.
4. Birleşik API anahtarını **Keys** sayfasının başlığından al. OpenAI SDK'ını bu anahtarla (`<API_ANAHTARI>`) bu sunucuya yönlendirirsin.

## Sık takılınan yerler

- Varsayılan kurulum portu yalnız bu makinede (`127.0.0.1`) açar; bu yüzden aynı makinedeki tarayıcı hesabı kodsuz oluşturur. Port yerel ağa açıksa (`HOST_BIND=0.0.0.0`), düz `docker run` kullanıyorsan ya da önünde bir reverse proxy varsa form tek seferlik bir kurulum kodu ister. Kod açılışta günlüğe yazılır:

```bash
docker compose logs freellmapi
```

- Eski bir kurulum, `docker-compose.yml` dosyası güncellenene kadar kodu istemeye devam eder.

## Bağlantılar

- Repo: https://github.com/tashfeenahmed/freellmapi
- Site ve model kataloğu: https://freellmapi.co
- Kurulum belgesi: https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/install/01-install.md
- Sürümler: https://github.com/tashfeenahmed/freellmapi/releases (son sürüm v0.16.72, 11 Aralık 2026)
- Issues: https://github.com/tashfeenahmed/freellmapi/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-14-8 videosu için hazırlandı: https://www.youtube.com/shorts/K18oq8HMCdE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
