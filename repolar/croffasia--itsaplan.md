---
repo: croffasia/itsaplan
url: https://github.com/croffasia/itsaplan
lisans: AGPL-3.0
surum: v1.14.0 (2026-12-05)
readme_tarihi: 2026-12-05
dogrulama: denenmedi
bolum: trend-short/t2026-12-07-2
ozet: Ekiplerin ve AI agent'ların aynı panoda çalıştığı, kendi sunucunda barındırılan açık kaynak issue tracker ve proje yönetimi aracı.
---

# itsaplan — kurulum ve ilk örnek

> **Bu belge, README'nin 5 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

It's a Plan, README'de kendini "The open-source Linear alternative" diye tanıtıyor: ekiplerin ve AI agent'ların aynı panoda çalıştığı, kendi sunucunda barındırılan bir issue tracker. README üç kullanım biçimi sayıyor:

- **Tracker:** panolar, zaman çizelgeleri ve belgeler kendi sunucunda, kullanıcı başına ücret olmadan.
- **Tracker with AI:** kod yazmadan kurulan agent'lar insanlarla aynı panoda çalışır; issue'yu bir iş arkadaşına verir gibi agent'a verirsin, yorumlarda konuşursun, işini zamanlarsın, iş süreçlerini agent workflow'larına çevirirsin.
- **Autopilot:** tracker'ı Claude Code, Claude ya da ChatGPT gibi bir AI uygulamasından yönetirsin; ne istediğini düz cümleyle söylersin, issue'ları açar ve agent'ları işe koyar.

README'nin saydığı özelliklerden bazıları: proje başına özel alanlar, etiketler, durumlar ve issue türleri; kanban, tablo, zaman çizelgesi ve takvim görünümleri; cycle'lar; proje panoları; Markdown belgeler ve not panoları; Linear, Trello ve Plane'den içe aktarma; REST API, MCP server, webhook'lar; GitHub, GitLab, Gitea, Forgejo ve Bitbucket pull request bağlantısı; OIDC ile SSO ve SCIM. Arayüz Türkçe dahil 14 dilde.

Agent'lar iki türlü: sunucuda istediğin modelle çalışan iç agent'lar ve kendi makinende, kendi hesabınla çalışan dış agent'lar. Dış agent'larda `@itsaplan/runner` her görevi Claude Code, Codex, Antigravity CLI, GitHub Copilot CLI, opencode, Pi, Oh My Pi, Mastra Code ya da stdin okuyan herhangi bir komuta verir. Bir çalıştırma, yorumdaki @mention ile, atamayla ya da zamanlamayla başlar.

## Gereksinimler

- Kendi makinende denemek için (README): Docker ve Bun (https://bun.sh).
- Railway ile kurulum için kendi alan adın (README: Railway'e iki host adı verirsin; nedeni `docs/railway.md` belgesinde).
- Agent'lar için: iç agent'larda bir model sağlayıcısının API anahtarı; dış agent'larda makinende kurulu ve oturum açılmış bir coding CLI (her CLI'ın ayarı `docs/runner.md` belgesinde).

## Kurulum

README dört yol sayıyor.

**Kendi makinende denemek için** (README'deki komutlar):

```bash
git clone https://github.com/croffasia/itsaplan.git
cd itsaplan
bun install
bun run setup   # answer "Try it"
```

README'ye göre kurulum boş portları seçer, gizli anahtarları üretir, bütün parçaları Docker'da başlatır ve http://localhost:3001 adresini açar. Her şey localhost'ta çalıştığı için alan adı ve reverse proxy gerekmez. Sonradan yeniden çalıştırınca aynı kurulum yeniden başlar, veri kalır.

**Railway üzerinde tek tıkla** (README'nin önerdiği yol): README'deki "Deploy on Railway" düğmesi. Sunucu bakımı yok; Railway'e iki host adı verirsin, gizli anahtarların hepsini o üretir. Kurulum sonrası adımlar `docs/railway.md` belgesinde.

**Fast Deploy:** yalnız ücretli Team ve Pro lisanslarıyla; kendi Hetzner, Vultr ya da DigitalOcean hesabındaki yeni bir sunucuya kurar.

**Öbür yollar** (README'nin bağlantıları): kendi sunucunda tam üretim kurulumu, gizli anahtarlar ve güncellemeler `docs/self-hosting.md`; Coolify `docs/coolify.md`; Kubernetes için Helm chart `docs/helm.md`; uygulamaları doğrudan makinede çalıştırma ve testler `docs/development.md`.

## İlk çalıştırma

1. `bun run setup` sorusuna README'deki gibi "Try it" yanıtını ver; tarayıcıda http://localhost:3001 açılır.
2. Bir proje oluştur ve önce düz issue tracker olarak kullan: issue aç, görünümü kanban ya da tablo yap. Linear, Trello ya da Plane'den geliyorsan README'nin içe aktarma belgeleri: `docs/importing-from-linear.md`, `docs/importing-from-trello.md`, `docs/importing-from-plane.md`.
3. Agent denemek istediğinde README'nin yönlendirdiği belgeler: kendi makinendeki coding CLI'lar için `docs/runner.md`; dış agent görevlerini kendi çalıştırdığın bir adrese (örneğin AWS Lambda fonksiyonu) göndermek için `docs/agent-endpoint.md`.

README proje açma ve agent ekleme ekranlarını adım adım anlatmıyor; ayrıntı belgelerde.

## Sık takılınan yerler

- "Try it" kurulumu denemek içindir; üretim için README `docs/self-hosting.md` belgesine yönlendiriyor (gizli anahtarlar ve güncellemeler orada).
- Railway kurulumu kendi alan adını ister; README nedenini `docs/railway.md` belgesine bırakıyor.
- Ücretsiz Community sürümünde tek workspace var. Birden fazla workspace, agent workflow'ları, Jira ve Asana'dan içe aktarma, Fast Deploy gibi özellikler README'deki tabloya göre ücretli Team ve Pro planlarında. Railway'de ya da elle kurulumda lisans anahtarı god mode'da **License** altına girilir; geçerli anahtar yoksa kurulum Community olarak çalışır, plan değişince veri kalır.
- Lisans: proje AGPL-3.0, yalnız `packages/runner` Apache-2.0. AGPL-3.0'da kodu değiştirip ağ üzerinden hizmet olarak sunuyorsan değişikliklerini yayımlaman gerekir; README, AGPL uymayan şirketler için ayrı ticari lisans da olduğunu söylüyor.
- Güvenlik açığı bulursan herkese açık issue değil, GitHub Security Advisories üzerinden bildir (README, SECURITY.md).

## Bağlantılar

- Repo: https://github.com/croffasia/itsaplan
- Site: https://itsaplan.dev/
- Kendi sunucunda barındırma: https://github.com/croffasia/itsaplan/blob/main/docs/self-hosting.md
- Railway kurulumu: https://github.com/croffasia/itsaplan/blob/main/docs/railway.md
- Coding agent ayarı (runner): https://github.com/croffasia/itsaplan/blob/main/docs/runner.md
- Sürümler: https://github.com/croffasia/itsaplan/releases (son sürüm v1.14.0, 5 Aralık 2026)
- Issues: https://github.com/croffasia/itsaplan/issues
- Lisans: AGPL-3.0 (https://github.com/croffasia/itsaplan/blob/main/LICENSE), runner Apache-2.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-07-2 videosu için hazırlandı: https://www.youtube.com/shorts/Sf5J-z8LLLY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
