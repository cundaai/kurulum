---
repo: future-agi/omega
url: https://github.com/future-agi/omega
lisans: Apache-2.0
surum: v1.7.0 (2026-12-19)
readme_tarihi: 2026-12-19
dogrulama: denenmedi
bolum: trend-short/t2026-12-20-2
ozet: Saatler ya da günler süren, çökse de kaldığı yerden süren, zamanlanmış işlerde kendiliğinden harekete geçen agent ve agent ekipleri kurmak için açık kaynak TypeScript framework'ü.
---

# Omega — kurulum ve ilk örnek

> **Bu belge, README'nin 19 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Omega, uzun süren, proaktif ve sürekli çalışan agent ekipleri için açık kaynak bir TypeScript framework'ü. README'ye göre birçok agent framework'ü tek bir istek ve cevap üzerine kurulu; Omega ise saatler ya da günler süren, çökmeye dayanan, oturumlar arasında hatırlayan ya da uzmanlardan oluşan bir ekip gerektiren işler için. Bir agent'a ya da bütün bir otonom ekibe hedef verirsin, araçlarını ve hafızasını bağlarsın; plan yaparlar, zamanlamalara ve canlı olaylara göre kendiliğinden harekete geçerler, çökseler de sürerler, ekip olarak çalışırlar ve doğrulanmış sonuçlara göre kendilerini geliştirirler. Agent'lar, araçlar ve ekipler TypeScript'te tanımlanır; çalışan bir Omega agent'ı Python'dan `omega-client` ile çağrılabilir. Yanında bir web arayüzü (Studio) ve terminal sohbeti (TUI) var. Lisansı Apache 2.0.

## Gereksinimler

- macOS ya da Linux. README'ye göre CI Linux x64'te test ediyor, macOS için henüz CI yok; Windows desteği kısmi.
- Node.js 22.18.0 veya üstü (npm kurulumu için). Node yoksa Homebrew yolu Node'u da kurar.
- Linux'ta sohbet shell sandbox'ı yetkisiz user namespace'leri ister; Ubuntu 23.10 ve üstü bunu varsayılanda kısıtlar (Installation belgesi).
- Bir model sağlayıcısının API anahtarı (README: 33 sağlayıcı, ayrıca Vertex AI ve Ollama). Kurulumu denemek için anahtar gerekmez.
- İsteğe bağlı: Docker Engine ve Compose (sunucu + Studio için), Python 3.10+ (Python istemcisi için).

## Kurulum

**npm ile (önerilen):**

```bash
npm i -g @future-agi/omega
omega --version
```

**Homebrew ile** (Node'u da kurar; Linux'ta formül kaynaktan derlenir, önce `sudo apt-get install -y build-essential`):

```bash
brew install future-agi/tap/omega
```

Kurmadan denemek için: `npx @future-agi/omega --version`.

**Docker ile sunucu ve Studio:**

```bash
git clone https://github.com/future-agi/omega.git && cd omega
cp .env.example .env                                   # add your vendor key
docker compose up -d --wait                            # pulls the prebuilt release images (:4100 & Studio :4110)
docker compose exec omega-studio cat /data/serve-token # Studio bearer token for :4110 (created on startup)
docker compose exec omega-server cat /data/serve-token # Server bearer token for API calls on :4100 (distinct from Studio token)
```

Sonra `http://localhost:4110` adresini aç ve Studio token'ını yapıştır; `http://localhost:4100` API çağrıları için ayrı `omega-server` token'ını kullan.

**Kodda kullanmak için TypeScript kütüphaneleri:**

```bash
npm install @future-agi/omega-core @future-agi/omega-sdk @future-agi/omega-memory
```

**Python istemcisi** (bir sanal ortamda; Debian/Ubuntu'da önce `python3-venv`):

```bash
pip install omega-client
```

Kaynaktan derleme (Node 22.18+, pnpm 10.12.1, Git; README'ye göre ilk `pnpm build` 4–5 dakika) için Installation belgesine bak.

## İlk çalıştırma

1. Anahtarsız deneme: `echo` arka ucu çevrimdışı cevap verir.

```bash
omega chat --backend echo "hello there"
```

   `Echo: hello there` yazıp çıkmalı.

2. Bir proje iskeleti kur ve Studio'da aç (yine anahtarsız):

```bash
omega init app
cd app && npm install
omega dev
```

   `omega init app` echo modeliyle çalışan bir destek agent'ı şablonu yazar; `omega dev` Studio'yu `127.0.0.1` üzerinde başlatıp açılacak bağlantıyı yazdırır.

3. Bir model bağla:

```bash
omega setup
omega chat
```

   `omega setup` hangi sağlayıcıyı kullandığını sorar, anahtarını saklar ve varsayılan modeli seçer (etkileşimli terminal ister). Sihirbazsız yol: anahtarı ortam değişkeniyle ver ve modeli de adlandır, örneğin `export OPENAI_API_KEY=<API_ANAHTARI>` sonra `omega chat --model openai:gpt-6.3-astra`.

4. TypeScript'te ilk agent: `npm install @future-agi/omega-core`, `OPENAI_API_KEY` ayarla ve README'deki örneği `hello.mts` olarak kaydet:

```ts
import { runAgent } from "@future-agi/omega-core";

const model = process.env.OMEGA_MODEL ?? "openai:gpt-6.3-astra";
const result = await runAgent(
  { name: "Greeter", instructions: "Answer in one short sentence.", model },
  "Say hello to someone who just installed Omega.",
);
console.log(result.content);
```

   `node hello.mts` modelin selamını yazdırır. Başka sağlayıcı için `OMEGA_MODEL` değişkenine başka bir `vendor:model` ver.

## Sık takılınan yerler

- Google Cloud kullananlar: `--backend`, `--model` ya da kayıtlı bir arka uç yoksa ve `GOOGLE_APPLICATION_CREDENTIALS` okunabilir bir servis hesabı anahtarını gösteriyorsa `omega chat` Vertex AI'ı kullanır ve o Google Cloud projesine faturalar (README).
- Ubuntu 23.10 ve üstünde sohbet sandbox'ı user namespace kısıtına takılabilir; Installation belgesinin "Before you start" bölümüne bak.
- Kendini güncelleme yalnız sürüm kaynağı kaydedilmiş kurulumlarda çalışır (GitHub Releases kurucusu ya da `OMEGA_RELEASE_BASE_URL`); npm ile kurduysan `npm i -g @future-agi/omega@latest`. Güncelleme denetimlerini kapatmak için `OMEGA_NO_UPDATE_CHECK=1`.
- Docker'da Studio ve sunucu token'ları farklı; `GET /health` dışındaki her çağrı `Authorization: Bearer <token>` ister.

## Bağlantılar

- Repo: https://github.com/future-agi/omega
- Kurulum belgesi: https://github.com/future-agi/omega/blob/main/docs/public-docs/get-started/installation.md
- Docker rehberi: https://github.com/future-agi/omega/blob/main/docs/public-docs/deploy/docker.md
- Python'dan bağlanma: https://github.com/future-agi/omega/blob/main/docs/public-docs/deploy/connect-from-python.md
- Site: https://futureagi.com
- Sürümler: https://github.com/future-agi/omega/releases (son sürüm v1.7.0, 19 Aralık 2026)
- Issues: https://github.com/future-agi/omega/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-20-2 videosu için hazırlandı: https://www.youtube.com/shorts/GLLgwZmuWuM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
