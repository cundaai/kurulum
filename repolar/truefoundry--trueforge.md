---
repo: truefoundry/trueforge
url: https://github.com/truefoundry/trueforge
lisans: MIT
surum: "@truefoundry/trueforge-ui@0.190.0 (2026-12-17)"
readme_tarihi: 2026-12-16
dogrulama: denenmedi
bolum: 2026-W51-3
ozet: Bir dil modelini model çağrıları, MCP araçları, skill'ler, sandbox ve onay adımlarıyla çalışan bir agent'a çeviren, sohbet arayüzü ve SDK'sı olan açık kaynak agent harness.
---

# trueforge — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulumun ve ilk agent'ın ayrıntıları reponun kendi belgesinden: docs/quickstart.mdx (16 Aralık 2026; sitede https://trueforge.dev/quickstart).

## Ne işe yarar

TrueForge, agent'ın çalışma döngüsünü senin yerine yürüten bir "agent harness": model çağrıları, MCP araçları, skill'ler, sandbox, insan onayı, bağlam yönetimi ve oturum durumu hazır gelir. Bunu üç yoldan sunar: bir sohbet arayüzü, TypeScript SDK'sı olan bir HTTP API ve kendi uygulamana gömebileceğin bir arayüz paketi. OpenAI, Anthropic, Google Gemini ve OpenAI uyumlu her uç noktayla çalışır; MCP sunucularını başlık anahtarıyla ya da OAuth ile bağlar; git'teki `SKILL.md` paketlerini gerektiğinde yükler; kod ve dosya işlerini yalıtılmış bir sandbox'ta (bugün Daytona) yaptırır. Alt agent'lar, araçları gerektiğinde yükleme, Code Mode ve bağlam sıkıştırma da var. İki kipte çalışır: yerel kip (tek süreç, SQLite) ve barındırılan kip (Postgres + Redis; Docker Compose, Helm ya da Railway). Lisansı MIT.

## Gereksinimler

- Yerel kip: macOS, Linux ya da Windows'ta Node.js 24 ya da daha yenisi (quickstart belgesi). Başka altyapı gerekmez.
- Barındırılan kip: Docker Compose (Postgres ve Redis'i kendisi kurar), Kubernetes için Helm, ya da Railway hesabı ve `railway` komutu.
- İlk agent için: bir model sağlayıcısının API anahtarı (OpenAI, Anthropic, Google…). Quickstart'taki örnek ayrıca bir Daytona API anahtarı ister (sandbox için; anahtar snapshot yazma/silme ve sandbox yazma iznine sahip olmalı).

## Kurulum

Yerel kip, README'deki tek komut:

```
npx @truefoundry/trueforge@latest
```

Sonra http://localhost:8790 adresini aç (quickstart belgesi). Varsayılanlar olduğu gibi çalışır.

Barındırılan kip, Docker Compose ile (quickstart belgesi; sunucu, Postgres ve Redis'i senin makinende çalıştırır):

```bash
git clone https://github.com/truefoundry/trueforge && cd trueforge
cp packages/trueforge/.env.example packages/trueforge/.env
echo "TRUEFORGE_API_KEY=$(openssl rand -hex 32)" >> packages/trueforge/.env
docker compose up --build
```

Sonra http://localhost:8791 adresini aç. Postgres kullanıcı bilgileri `packages/trueforge/.env` dosyasından okunur; makinede kullanılan kapılar 8791 (uygulama), 5433 (Postgres) ve 6380 (Redis).

Kubernetes (Helm) ve Railway kurulumları quickstart belgesinin ilgili sekmelerinde adım adım anlatılıyor; Helm için önce `TRUEFORGE_API_KEY` için bir Secret oluşturman isteniyor, çünkü chart herkesin bildiği bir yer tutucu anahtarla gelir. Repodan geliştirme yapmak için CONTRIBUTING.md'ye bak.

## İlk çalıştırma

Quickstart belgesi tarayıcıda açık TrueForge ile bir "web araştırma özeti" agent'ı kurduruyor:

1. **Model ekle:** Settings → Models, katalogdan bir sağlayıcı seç, Configure'a bas, API anahtarını yapıştır, Create.
2. **Web arama aracı bağla:** Settings → Connectors, katalogda kimlik doğrulama istemeyen **Exa** MCP sunucusunu bul ve Connect'e bas.
3. **Skill ekle:** Settings → Skills, yerleşik listeden **web-artifacts-builder** skill'ini Enable et (bulguları etkileşimli bir web sayfasına çevirir).
4. **Sandbox ekle:** Settings → Sandbox providers, Daytona'yı seç, Configure, Daytona API anahtarını yapıştır, Save. Skill'ler sandbox'ta çalıştığı için bu adım 3. adımdaki skill için gerekli.
5. **Agent'ı kur:** kenar çubuğundan Build Agent. Solda model ve düşünme düzeyini seç, MCP Servers'tan Exa'yı ve araçlarını, Skills'ten web-artifacts-builder'ı aç; Runtime Config'te Dynamic sub-agents açık kalsın. Instructions alanına belgedeki örnek (olduğu gibi):

```text
You are a web research assistant. Given a topic or question, use Exa to search the web and pull content from the most relevant, recent sources. When the request compares several items, research each one in parallel, then synthesize the findings into a clear one-page brief.
```

   Türkçesi: Exa ile webde arama yapan, birden çok şeyi karşılaştırırken her birini paralel araştıran ve bulguları tek sayfalık bir özete çeviren bir araştırma asistanı ol.
6. Sağdaki sohbette dene; belgedeki örnek istek:

```text
Research the current state of open-source vector databases. Compare Qdrant, Weaviate, and Milvus on performance, features, and licensing, then write a one-page brief with sources.
```

   Türkçesi: açık kaynak vektör veritabanlarından Qdrant, Weaviate ve Milvus'u performans, özellik ve lisans açısından karşılaştırıp kaynaklı tek sayfalık özet yaz. Agent Exa ile arar, her veritabanını ayrı bir alt agent'a verir ve özeti sandbox'ta etkileşimli bir sayfa olarak üretir.
7. Sağ üstteki **Save Agent** ile ad (örnekte `web-research-brief`) ve açıklama verip kaydet; agent kenar çubuğundaki **Agents** listesinde görünür, **Try** ile aynı ayarlarla yeni sohbet açılır.

## Sık takılınan yerler

- Yerel kip yalnız kendi makinen için: varsayılan olarak giriş yok ve veriler yerel bir SQLite dosyasında. README "Please keep it on localhost" diyor; paylaşılan ya da internete açık kurulum için barındırılan kipi kullan.
- Railway ya da Helm kurulumunda OIDC girişi açılmazsa adrese ulaşabilen herkes yönetici olur (quickstart belgesi).
- Başka bir kapı için `npx @truefoundry/trueforge --port 3000` ya da `PORT=3000 npx @truefoundry/trueforge`; veri dosyasının yeri için `SQLITE_PATH` değişkeni (quickstart SSS).
- TrueForge'a başka bir adresten (alan adı, ters vekil, başka makine) erişiyorsan MCP OAuth dönüşleri için `PUBLIC_BASE_URL` ayarlanmalı; varsayılanı `http://localhost:<port>` (quickstart SSS).
- Güvenlik açıkları herkese açık issue yerine firmanın açık bildirim programından bildirilir (README, SECURITY.md).

## Bağlantılar

- Repo: https://github.com/truefoundry/trueforge
- Site ve belgeler: https://trueforge.dev · Quickstart: https://trueforge.dev/quickstart · SDK: https://trueforge.dev/api/overview
- npm paketleri: `@truefoundry/trueforge`, `@truefoundry/trueforge-sdk`, `@truefoundry/trueforge-ui`
- Sürümler: https://github.com/truefoundry/trueforge/releases (son etiket @truefoundry/trueforge-ui@0.190.0, 17 Aralık 2026)
- Issues: https://github.com/truefoundry/trueforge/issues · Discord: https://discord.com/invite/fHeGRvakb

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-3 bölümü](../bolumler/2026-W51-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=8n7nA_wZIxs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
