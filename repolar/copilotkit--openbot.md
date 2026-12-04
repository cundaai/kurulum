---
repo: CopilotKit/OpenBot
url: https://github.com/CopilotKit/OpenBot
lisans: MIT
surum: v1.2.11 (2026-12-04)
readme_tarihi: 2026-12-04
dogrulama: denenmedi
bolum: 2026-W46
ozet: Her birine kendi tarayıcısı, dosyaları ve araçları verilen, her adımı onaya bağlanıp kaydedilen AI çalışma arkadaşları için kendi bilgisayarında ya da sunucunda çalışan açık kaynak çalışma alanı.
---

# OpenBot — kurulum ve ilk örnek

> **Bu belge, README'nin 4 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Masaüstü kurulumunun adımları ve kişisel sürümün ayrıntıları reponun kendi belgelerinden: docs/desktop-install.md (2 Aralık 2026) ve docs/personal-edition.md.

## Ne işe yarar

OpenBot, AG-UI'nin yapımcısı CopilotKit'in açık kaynak "AI coworker" çalışma alanı. Her Bot'un kendi bilgisayarı var: bir tarayıcı, dosyalar ve araçlar. Bot bir işi tarayıcıda yapar, sonucu etkileşimli olarak gösterir ve göndermeden önce senin onayını bekler; bir giriş ekranına ya da doğrulama koduna takılınca işi sana devreder. Her eylem önce kurallara (boundaries) göre değerlendirilir, sonra denetim kaydına (audit) yazılır. Modelini sen seçersin (OpenAI, Claude, Gemini ya da OpenAI uyumlu bir uç noktadan açık modeller), zaten çalıştırdığın AG-UI agent'larını bağlarsın, altyapı senin olur.

Lisans iki parçalı (README'nin lisans tablosu): uygulama şablonu MIT lisanslı; kullandığı CopilotKit Intelligence ayrı lisanslı. Kendi bilgisayarında kişisel kullanım ve deneme için ücretsiz yerel lisans gerekir (masaüstü kurulumu bunu kendisi halleder); Kubernetes'te deneme için ücretsiz deneme lisansı, üretim için üretim lisansı istenir.

## Gereksinimler

Masaüstü uygulaması (en kolay yol; README'ye göre terminal ya da geliştirici aracı gerekmez):

- Apple silicon ya da Intel işlemcili Mac, ya da Windows x64.
- Bir CopilotKit hesabı: kurulum sırasında tarayıcıda oturum açılır ve yerel deneme sözleşmesi kabul edilir.
- Bir model sağlayıcısı: kurulumun AI adımında sağlayıcıyı seçip anahtarını girersin ya da o sağlayıcıyla oturum açarsın.
- Konteyner motorunu uygulama kendisi hazırlar: çalışan bir Docker varsa onu kullanır, yoksa Podman kurar (docs/desktop-install.md). Intel Mac'te Podman'ı kendisi kuramaz; önce Docker Desktop ya da Podman Desktop kurulu olmalı. Windows'ta WSL yoksa kurulum onu açmayı başlatır ve yeniden başlatma için senin tıklamanı bekler; motorun sanal diski yaklaşık 40 GB'tır.

Kaynaktan çalıştırmak için README'nin listesi:

- Docker (PostgreSQL, API sunucusu ve Bot'ların bilgisayarları için; imajlar hazır çekilir, bir şey derlenmez).
- Bun 1.4 ya da üstü (bazı testler 1.3'te düşer).
- Bir CopilotKit hesabı (CopilotKit Intelligence için; ücretsiz plan yerel kurulumu ve yönetilen projeyi karşılıyor).
- Bir model anahtarı: örnek ayar OpenAI kullanır; Anthropic ve Google da `BOT_PROVIDER` ile çalışır.
- Windows'ta bütün adımlar WSL 2 içindeki Ubuntu'da yapılır.

Kubernetes yolu için varsayılan StorageClass'ı olan bir cluster, `kubectl`, Helm, deneme ya da üretim lisansı ve model anahtarı gerekir.

## Kurulum

Masaüstü uygulaması (önyüzü ve Docker tabanlı arka ucu tek uygulamada birleştirir): README'deki bağlantılardan indir.

- Mac / Apple silicon: https://downloads.copilotkit.ai/latest/OpenBot-mac-arm64.dmg
- Mac / Intel: https://downloads.copilotkit.ai/latest/OpenBot-mac-x64.dmg
- Windows: https://downloads.copilotkit.ai/latest/OpenBot-windows-x64-setup.exe

Kurulum penceresi dört bölümden geçer (docs/desktop-install.md): Account, Install, AI ve Start.

1. Account: tarayıcıda CopilotKit hesabınla oturum aç, sonra yerel deneme sözleşmesini kabul et.
2. Install: uygulama konteyner motorunu hazırlar ve imajları indirir; ekranda her imajın boyutu ve indirme hızı görünür. Varsayılan kurulum klasörü `~/OpenBot`. Mac'te Podman kurulacaksa pencere önce yönetici parolasının isteneceğini söyler; parola istemi ancak Continue'ya basınca gelir.
3. AI: model sağlayıcını seç; anahtarını gir ya da o sağlayıcıyla oturum aç.
4. Start: Continue her şeyi sırayla başlatır. Son ekranda kullanım verisi paylaşımı kutusu işaretli gelir; istemiyorsan işareti kaldır. Hazır olunca Open OpenBot düğmesine bas.

Kurulumda "On this computer" yerine "Connect to an OpenBot" seçilirse uygulama bilgisayara bir şey kurmaz; adresini verdiğin, başka yerde çalışan bir OpenBot'u gösterir.

Kaynaktan çalıştırma (workspace'i, markayı, Bot'ları ve skill'leri özelleştirmek için):

```sh
git clone https://github.com/CopilotKit/OpenBot.git
cd OpenBot
```

1. `.env` dosyasını oluştur ve bağımlılıkları kur:

```sh
cp .env.example .env
bun install
```

2. Intelligence'ı bağla. Varsayılan yol bu makinede (README'ye göre Docker Desktop'lı macOS için bir önizleme):

```sh
npx --yes copilotkit@latest login
npx --yes copilotkit@latest local setup
npx --yes copilotkit@latest local connect --approve-connection
```

   `local setup` Intelligence'ı kendi yerel cluster'ına kurar; `local connect` iki adresi ve proje anahtarını `.env` dosyasına kendisi yazar. Yerel Intelligence çalışmıyorsa yönetilen proje yolu var: önce `.env` içine iki adresi yaz,

```sh
INTELLIGENCE_API_URL=https://api.intelligence.copilotkit.ai
INTELLIGENCE_GATEWAY_WS_URL=wss://realtime.intelligence.copilotkit.ai
```

   sonra:

```sh
npx --yes copilotkit@latest login
npx --yes copilotkit@latest project select
bun scripts/setup-learning.ts
```

3. `.env` içinde kalan zorunlu değeri doldur: `OPENAI_API_KEY=<API_ANAHTARI>`, ya da Anthropic için `ANTHROPIC_API_KEY` ve `BOT_PROVIDER=anthropic`. Örnekteki `KEY_ENCRYPTION_KEY` herkese açıktır, yalnız yerel deneme için uygundur; kendininkini üretmek için:

```sh
openssl rand -base64 32
```

Kurulumu bir AI yardımcısıyla yapıyorsan README önce repodaki `prompt.txt` dosyasını ona yapıştırmanı öneriyor.

Tek kişilik kişisel sürümü kaynaktan çalıştırmak için (docs/personal-edition.md): `bash scripts/use-personal-edition.sh`, sonra model anahtarı ve Intelligence ayarları, sonra `bash scripts/start.sh`.

Tek konteyner yolu (klonlama ve derleme yok, aynı `.env` ile; uygulama 3001 portunda):

```sh
# The published image. Nothing to clone and nothing to build.
docker run -p 3001:3001 --env-file .env \
  -e EMBEDDED_POSTGRES=on -v openbot-data:/var/lib/postgresql \
  ghcr.io/copilotkit/openbot:latest
```

Kubernetes (EKS, AKS, GKE ya da kendi cluster'ın): her sürümle iki Helm chart'ı yayımlanıyor. `openbot-bundle` OpenBot'u ve CopilotKit Intelligence'ı birlikte kurar (cluster'da denemenin en kısa yolu); `openbot` zaten çalışan bir Intelligence'a bağlanan OpenBot'u kurar. Komutlar ve `openbot-values.yaml` örneği README'nin "Deploy on Kubernetes" bölümünde; ayrıntılar chart'ın kendi rehberinde (`helm show readme`).

## İlk çalıştırma

1. Masaüstü uygulamasında Open OpenBot'a bastığında pencere OpenBot'a dönüşür. Kaynaktan kurulumda başlat:

```sh
bash scripts/start.sh
```

   Betik imajları çeker, Docker servislerini, 3001 portunda API sunucusunu ve 3010 portunda uygulamayı başlatır. Durdurmak için `scripts/stop.sh` (veritabanı, Bot'ların dosyaları ve tarayıcı profilleri silinmez).
2. Kaynaktan kurulumda tarayıcıda http://localhost:3010 adresini aç (tek konteyner yolunda 3001).
3. README'nin "Try it" bölümündeki ilk denemeler:
   - `/bot` sayfasını aç ve şunu sor: `Open news.ycombinator.com and tell me the top story.`
   - Bot'tan https://httpbin.org/forms/post formunu doldurmasını iste, sonra `/admin/audit` sayfasında kaydı incele.
   - `/admin/boundaries` sayfasında bir yasak kuralı ekle ve aynı tarayıcı işlemini tekrar dene.
   - `/bots` sayfasından bir Bot oluştur, ona kalıcı bir rol ver ve onunla bir kanal başlat.

README'nin önerisi: sonucunu denetleyebilecek kadar iyi bildiğin bir işle başla; tekrar eden bir işin adımlarını Teach a Bot ile kaydedebilirsin.

## Sık takılınan yerler

- Örnek ayar `OPENBOT_SINGLE_USER=true` ile gelir: erişebilen herkes yönetici olur. Başkasına açmadan önce sign-in ayarla; Kubernetes denemesinde port-forward'u yerel tut (README).
- API sunucusu `DATABASE_URL`, `KEY_ENCRYPTION_KEY`, `INTELLIGENCE_API_URL`, `INTELLIGENCE_GATEWAY_WS_URL` ve `CPK_INTELLIGENCE_API_KEY` olmadan başlamaz (README'nin Configuration bölümü).
- Yerel Intelligence lisansı 30 gün sürer; kaynaktan kurulumda `npx copilotkit@latest local renew` ile yenilenir. `local connect` komutunu `.env` dosyasının olduğu OpenBot kök klasöründe çalıştır (README).
- "Kendi bilgisayarında" her şeyin yerelde kaldığı anlamına gelmez: bulut modeli ya da bağlı bir çevrimiçi uygulama kullanırsan istekler o servise gider; ilk indirmeler, hesap girişi ve yerel lisans yenilemesi internet ister (README).
- Kişisel sürümde web araması (Parallel Search) baştan açık gelir: Bot'un arama sorguları ve okuduğu sayfa adresleri Parallel'e gider. Connections altındaki kendi sayfasından kapatılır ve kapalı kalır (docs/personal-edition.md).
- Masaüstü kurulumunun son ekranındaki kullanım verisi paylaşımı işaretli gelir; sonradan Settings > General > Privacy > Share usage data ile kapatılır (docs/desktop-install.md).
- Tarayıcısı olmayan makinede (ör. SSH) giriş için `npx --yes copilotkit@latest login --device` (README).
- Composio hazırlığı tamamlanamazsa OpenBot yine açılır ama uygulamalar (apps) kullanılamaz; `bun run setup:composio` ile yeniden dene (README).
- Kaynaktan kurulumda Windows'ta uygulamayı Windows tarayıcısından http://127.0.0.1:3010 ile aç ve kullanırken Ubuntu terminalini açık tut (README).
- Kubernetes'te arm64 node'larda kuruluma `--set intelligence.embeddings.enabled=false` ekle: Intelligence'ın Memory için çalıştırdığı embeddings sunucusu yalnız amd64 (README).
- Kubernetes chart'ları v1.1.2'den sonraki sürümden itibaren `openbot-system` ad alanına bir yönetim agent'ı kurar; takım lisanslı kurulum kendiliğinden CopilotKit'in yönetim servisine bağlanır ve dakikada bir sürüm ve sağlık bilgisi gönderir (README'ye göre konuşma, dosya, sır ve log göndermez). Kapatmak için `management.enabled=false` (`openbot-bundle` chart'ında `openbot.management.enabled=false`). Masaüstü uygulamasında ve kişisel sürümde bağlanmaz (README).

## Bağlantılar

- Repo: https://github.com/CopilotKit/OpenBot
- Site: https://open.bot
- Sürümler: https://github.com/CopilotKit/OpenBot/releases (son sürüm v1.2.11, 4 Aralık 2026)
- Belgeler (repoda): docs/desktop-install.md, docs/personal-edition.md, docs/configuration.md, docs/deployment.md, docs/development.md (Windows WSL 2), docs/automatic-learning.md, docs/TELEMETRY.md
- Issues: https://github.com/CopilotKit/OpenBot/issues
- Video: Haftanın Popüler Repoları, 9–15 Kasım 2026 bölümü (listenin 10. sırası)
- Kurulum videosu (15 Aralık 2026 12:30'dan itibaren yayında): https://www.youtube.com/watch?v=cTWRWXuX2Ck

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W46 bölümü](../bolumler/2026-W46.md) videosu için hazırlandı: https://www.youtube.com/watch?v=UADSMY2Z4eY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
