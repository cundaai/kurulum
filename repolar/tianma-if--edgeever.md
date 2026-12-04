---
repo: tianma-if/edgeever
url: https://github.com/tianma-if/edgeever
lisans: AGPL-3.0
surum: v2.39.0 (2026-12-03)
readme_tarihi: 2026-12-03
dogrulama: denenmedi
bolum: 2026-W49-3
ozet: Cloudflare'in ücretsiz kotasında ya da Docker ile kendi sunucunda çalışan, anında eşitlenen, MCP destekli açık kaynak not uygulaması; Evernote ve Obsidian'a alternatif.
---

# edgeever — kurulum ve ilk örnek

> **Bu belge, README'nin 3 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

EdgeEver, Evernote'un klasik üç bölmeli düzenini (klasör ağacı, not listesi, editör) koruyan, kendin barındırdığın açık kaynak bir not ve bilgi tabanı uygulaması. Sunucu satın almadan Cloudflare'in ücretsiz kotası içinde çalışabilir; istersen aynı uygulamayı VPS, NAS ya da ev sunucusunda Docker ile kurarsın. Web, macOS, Windows, Linux, iOS ve Android uygulamaları ve Chrome, Edge, Firefox için web clipper eklentisi var. Zengin not türleri (tablolar, zihin haritaları, diyagramlar, posterler), Evernote, Obsidian, Notion, Joplin gibi uygulamalardan içe aktarma, plugin ve tema desteği sunuyor. Yerleşik Remote MCP ile Claude Code, Codex gibi agent'lar verdiğin izinler içinde notlarını okuyup yazabilir. Lisansı AGPL-3.0.

## Gereksinimler

README üç kurulum yolu veriyor; her biri farklı şey istiyor:

- **Cloudflare (önerilen, sunucusuz):** bir GitHub hesabı (repoyu fork'lamak için) ve bir Cloudflare hesabı (Workers, D1 veritabanı, R2 depolama). README'nin notu: R2'nin ücretsiz alanı not kullanımına yetse de R2'yi açmak için önce bir ödeme yöntemi eklemek gerekiyor.
- **Docker:** VPS, NAS ya da ev sunucusunda Docker ve Docker Compose; `amd64` ve `arm64` destekleniyor. Veriler SQLite ve yerel dosyalarda ya da S3 uyumlu depolamada tutulur.
- **Yerel geliştirme:** `bun` (repo bir Bun workspace monorepo'su).

Hazır istemci uygulamaları Releases sayfasından, Google Play'den ve App Store'dan indirilir; README'ye göre iOS uygulaması Çin anakarası dışından bir Apple ID istiyor.

## Kurulum

**A yolu, AI agent ile Cloudflare'e kurulum (README'nin önerisi):** README'deki İngilizce prompt'u olduğu gibi Claude Code, Codex gibi bir agent'a yapıştırırsın; agent repoyu fork'lar, Cloudflare'de D1 `edgeever` ve R2 `edgeever-resources` kaynaklarını ve `edgeever` adlı Worker'ı açar, yönetici parolasını `EDGE_EVER_AUTH_PASSWORD` Secret'ı olarak ekler, fork'u bağlar ve GitHub Actions'taki "Update deployed EdgeEver" iş akışını çalıştırır. GitHub ya da Cloudflare izni istediğinde istenen yetkileri kendin incele. Prompt'un tam metni README'nin "Option A" bölümünde, ayrıntılar `docs/agent-deploy-cloudflare.md` belgesinde.

**B yolu, Cloudflare'e elle kurulum (7 web adımı, bu sırayla):**

1. GitHub'da repoyu kendi hesabına fork'la.
2. Cloudflare'de D1 `edgeever` ve R2 `edgeever-resources` oluştur.
3. Workers & Pages'te Create application → Start with Hello World! ile `edgeever` adlı yer tutucu bir Worker oluşturup yayımla; henüz Git reposu bağlama.
4. Worker'ın Settings → Variables and Secrets bölümünde `EDGE_EVER_AUTH_PASSWORD` adında Secret türünde bir değişken ekle ve Deploy'a bas. Değeri kendi seçtiğin giriş parolası (`<YONETICI_PAROLASI>`); README en az 32 karakter öneriyor. Bunu fork'u bağlamadan önce yap.
5. Aynı Worker'ın Settings → Builds → Connect bölümünde fork'u ve üretim dalı `main`'i seç.
6. Settings → Builds → API token'da, hedef hesapta D1 okuma/düzenleme izni olan Cloudflare API token'ını seç ya da oluştur.
7. Fork'un GitHub sayfasında Actions → Update deployed EdgeEver'ı aç, istenirse iş akışını etkinleştir ve `main` üzerinde Run workflow de. Cloudflare'de derleme ve yayın bitince `/api/health` adresinin `200` döndüğünü ve girişin çalıştığını doğrula. Bu iş akışı sonraki kararlı sürümleri ve düzeltmeleri kendiliğinden eşitler.

Adım adım ayrıntılar: `docs/deploy-cloudflare-button.md`. Kurulumdan sonra Cloudflare'in verdiği `*.workers.dev` adresini kullanabilir ya da Worker'da Settings → Domains & Routes altından kendi alan adını bağlayabilirsin.

**C yolu, VPS ya da NAS'ta Docker:** README'nin verdiği kurulum betiği resmî GHCR imajını çeker, bir yönetici parolası üretir ve EdgeEver'ı Docker Compose ile başlatır:

```sh
curl -fsSL https://edgeever.org/install.sh | bash
```

Elle Docker kurulumu ve ayarlar için `docs/deploy-docker.md`. Güncellemeler varsayılan olarak her gün kendiliğinden yapılır; elle güncellemek için sunucuda `~/edgeever/update.sh` çalıştırılır.

**Yerel geliştirme (README'nin "Quick Start" bölümü):**

```sh
bun install
bun run dev
```

## İlk çalıştırma

1. Cloudflare kurulumunda Worker adresini aç (`*.workers.dev` ya da kendi alan adın). Kullanıcı adı varsayılan olarak `admin`, parola 4. adımda `EDGE_EVER_AUTH_PASSWORD` olarak girdiğin değer. Docker kurulumunda betiğin ürettiği yönetici parolasıyla giriş yaparsın.
2. Not defteri oluşturup ilk notunu yaz; başka bir uygulamadan geliyorsan Profile → Import and export ve içe aktarma ekranından Evernote, Obsidian, Notion ya da Markdown klasörlerini aktarabilirsin (`docs/note-migration-guide.en-US.md`).
3. Bir agent bağlamak için Profile → API / MCP bölümünde bir API token'ı oluştur (bütün çalışma alanı ya da not defteri bazında okuma/yazma izni) ve Remote MCP ayarını tek tıkla kopyalayıp agent'ına ekle. İstemci kurulumu ve sorun giderme: `docs/mcp-guide.md`.
4. Öbür cihazlar için masaüstü ve telefon uygulamalarını kurup aynı adrese bağlan.

Yerel geliştirmede giriş kendiliğinden yapılır; yeni veritabanı için README'de verilen varsayılan geliştirme hesabı yalnız yerel geliştirme içindir, gerçek kurulumda kullanma. Kurmadan önce bakmak istersen herkese açık demo var: https://demo.edgeever.org (her gün sıfırlanır, özel içerik koyma).

## Sık takılınan yerler

- Cloudflare'de sıra önemli: yönetici parolası Secret'ı, fork Worker'a bağlanmadan önce yayımlanmalı (README, 4. ve 5. adım).
- R2'yi açmak için ücretsiz alan içinde kalsan bile Cloudflare'e bir ödeme yöntemi eklemen gerekiyor (README'nin Cloudflare notları).
- Fork'unu kurulum için de kullanıyorsan `main` dalını yalnız yayına ayır; geliştirme ve pull request'ler için `upstream/main`'den ayrı dal aç, kurulum `main`'inde "Sync fork" çalıştırma (README, katkı bölümü).

## Bağlantılar

- Repo: https://github.com/tianma-if/edgeever
- Site: https://edgeever.org · Demo: https://demo.edgeever.org
- Kurulum belgeleri: agent ile Cloudflare (docs/agent-deploy-cloudflare.md), elle Cloudflare (docs/deploy-cloudflare-button.md), Docker (docs/deploy-docker.md), kendi sunucunda mimari (docs/self-hosting-architecture.md), MCP (docs/mcp-guide.md): https://github.com/tianma-if/edgeever/tree/main/docs
- Sürümler ve masaüstü uygulamaları: https://github.com/tianma-if/edgeever/releases (son sürüm v2.39.0, 3 Aralık 2026)
- Issues: https://github.com/tianma-if/edgeever/issues
- Video: Haftanın Popüler Repoları, 2–4 Aralık 2026 Cuma bölümü (listenin 7. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-3 bölümü](../bolumler/2026-W49-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=_J1YrJsOimE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
