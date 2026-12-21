---
repo: HiveForensics-AI/knolo-core
url: https://github.com/HiveForensics-AI/knolo-core
lisans: Apache-2.0
surum: v5.5.1 (2026-10-10)
readme_tarihi: 2026-12-14
dogrulama: denenmedi
bolum: trend-short/t2026-12-20-10
ozet: AI agent'larının bilgiyi taşınabilir, doğrulanabilir bir dosyaya paketleyip birbirine aktarmasını ve yerelde MCP üzerinden bağlamasını sağlayan açık framework.
---

# Knolo — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Knolo, AI agent'larının birbirine bilgi aktarması için açık bir framework. Bir agent bilgiyi taşınabilir bir "Knowledge Image" dosyasına paketler; dosya özetiyle (digest) sabitlenir, öbür agent onu kendi makinesinde bağlar (MCP üzerinden de) ve sabitlenen özetle karşılaştırıp doğrular. Her sorgu bir makbuz kimliği ve durum kökü döndürür; README'ye göre bu bir bütünlük denetimidir, bir iddianın doğru olduğunu kanıtlamaz. Yerelde çalışır, deterministiktir, vektör veritabanı gerekmez. Knolo kendisi bir model çağırmaz ve agent'ı çalıştırmaz; model ev sahibi uygulamanın denetiminde kalır. Lisansı Apache 2.0.

## Gereksinimler

- Node.js ve npm (`npx`, `npm install -g`).
- MCP sunucusu için Claude Code, Claude Desktop, Cursor, VS Code ya da başka bir MCP istemcisi.
- `knolo ask` için çalışan bir model: varsayılan olarak `http://127.0.0.1:11434/v1` adresindeki Ollama ya da `KNOLO_MODEL_BASE_URL` ile verilen OpenAI uyumlu bir endpoint (anahtar `KNOLO_MODEL_API_KEY` içinde kalır, Hub'a gönderilmez).

## Kurulum

Yeni bir uygulama (README'nin Quickstart'ı):

```bash
npx create-knolo-app my-knowledge-app
cd my-knowledge-app
npm install
npm run dev
```

Hub'daki paketleri bulup kurmak için CLI:

```bash
npm install -g @knolo/cli
```

Kendi uygulamanda kütüphane olarak (Reflex paketiyle birlikte, README):

```bash
npm install @knolo/reflex @knolo/core
```

## İlk çalıştırma

1. Bir V5 Knowledge Image'ı incele ve doğrula (starter uygulamanın içinde):

```bash
npm run knolo -- v5 info ./dist/knowledge.v5
npm run knolo -- v5 health ./dist/knowledge.v5
npm run knolo -- v5 studio ./dist/knowledge.v5
```

2. Hub'dan bir paket bulup kur ve ona soru sor (README'nin örneği; CLI paketi kurmadan önce manifest'i, baytları, özeti ve boyutu doğrular):

```bash
knolo search "refund policy"
knolo info acme/refund-policy
knolo add acme/refund-policy@1.2.0
knolo ask "what is the refund window?" --model llama3.2
```

   `--evidence` alıntılanan parçaları yazdırır ve modeli atlar. Kurulumlar `knolo.lock.json` içine kaydedilir.

3. Sabitlenmiş bir image'ı MCP ile Claude Code'a bağla: image'ı sabitle ve `knolo-mcp.json` dosyasını packages/mcp/llms-install.md'deki gibi yaz, sonra:

```bash
claude mcp add knolo -- npx -y @knolo/mcp@0.2.5 --config /absolute/knolo-mcp.json
```

   `claude mcp list` sunucuyu göstermeli. Öbür istemciler MCP paket rehberinde (packages/mcp/README.md).

4. Repo klonundan KAR örneği:

```bash
npm run build --workspace @knolo/core
node examples/kar-v6/run.mjs
```

## Sık takılınan yerler

- Hub'a paket yayınlamak için `knolo login --token <KNOLO_TOKENI>` ile `kno_…` ile başlayan bir panel token'ı gerekir; token https://hub.knolo.dev/dashboard/tokens adresinden GitHub girişiyle üretilir. README'ye göre 401 hatası çoğu zaman `Authorization` başlığında `Bearer` sözcüğünün eksik olduğunu ya da token'ın iptal edildiğini gösterir.
- CLI'da `PACKS_READ_WRITE_TOKEN` ayarlama: README'ye göre o Hub'ın kendi gizli anahtarı.
- V5 API'ları eklemelidir; sıradan arama için V4 API'ları ve davranışı varsayılan olarak kalır.

## Bağlantılar

- Repo: https://github.com/HiveForensics-AI/knolo-core
- Site: https://knolo.org · Hub: https://hub.knolo.dev
- MCP paketi: https://github.com/HiveForensics-AI/knolo-core/blob/main/packages/mcp/README.md
- KAR quickstart: https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/kar/quickstart.md
- Sürümler: https://github.com/HiveForensics-AI/knolo-core/releases (son sürüm v5.5.1, 10 Ekim 2026)
- Issues: https://github.com/HiveForensics-AI/knolo-core/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-20-10 videosu için hazırlandı: https://www.youtube.com/shorts/0eP5uy6CcNE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
