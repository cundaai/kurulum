---
repo: diggerhq/opencomputer
url: https://github.com/diggerhq/opencomputer
lisans: Apache-2.0
surum: v0.6.0.50 (2026-11-09)
readme_tarihi: 2026-11-27
dogrulama: denenmedi
bolum: yerine/y2026-W52
ozet: Ekibinin Slack'te görev verdiği, kendi makinesinde çalışıp sonucu pull request olarak getiren, kendi bulut hesabına kurulabilen açık kaynak coding agent.
---

# opencomputer — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenComputer, README'sinde kendini açık kaynak ve kendin barındırabileceğin bir Devin alternatifi olarak tanıtıyor: ekibinin Slack'te birlikte çalıştığı bir coding agent. Slack'te bir thread'de görevi yazıp `@Computer`'ı anıyorsun; agent kendine ait bir makinede çalışıyor, sen ve ekibin çalışırken izleyip yön verebiliyorsunuz, sonuç pull request olarak geliyor. README'ye göre oturumları ayarına göre Claude Code, Codex ya da OpenCode ile başlatıyor ve her oturumu rootless Podman ile ayrı tutuyor. Lisansı Apache-2.0.

## Gereksinimler

README'nin bağlantı verdiği self-hosting rehberine göre (reponun `docs/self-hosting/overview.mdx` dosyası), kendi hesaplarında kurmak için:

- Kontrol ettiğin bir alan adı (zone) olan Cloudflare hesabı (Workers, D1, KV, R2 ve Durable Objects için)
- Azure aboneliği, AWS hesabı ya da Google Cloud projesi (her organizasyon için bir VM)
- WorkOS hesabı (panele giriş için)
- Slack çalışma alanı (kendi oluşturacağın bir Slack uygulamasıyla)
- GitHub hesabı ya da kuruluşu (kendi oluşturacağın bir GitHub App ile)
- Anthropic API anahtarı (oturumların model çağrıları için)
- Derleme ve kurulum için Git, Node.js 22 ya da üstü, npm, Go, Wrangler 4 ve bulutunun CLI'ı (`az`, `aws` ya da `gcloud`)

## Kurulum

README kurulum komutu vermiyor; iki yol gösteriyor:

- Kendi hesaplarında kurmak: https://docs.opencomputer.dev/self-hosting/overview. Rehbere göre kurulum, barındırılan hizmetle aynı yapıyı senin hesaplarında çalıştırıyor: Cloudflare Workers ve organizasyon başına bir VM. Cloudflare, WorkOS, Slack ve GitHub adımları üç bulut için aynı ve Azure sayfasında eksiksiz yazılı; VM'i oluşturma adımları Azure, AWS ve Google Cloud için ayrı sayfalarda.
- Barındırılan sürüm: https://app.opencomputer.dev adresinde kaydol, repolarını bağla ve Slack uygulamasını kur.

Bu belge README'ye dayandığı için buraya komut yazılmadı; komutlar rehberin bulut sayfalarında.

## İlk çalıştırma

README'deki akış:

1. Slack'te bir thread açıp görevi yaz ve `@Computer`'ı an.
2. Agent kendi makinesinde işe koyulur; sen ve ekibin ilerlemesini izleyip yön verebilirsiniz.
3. Sonuç pull request olarak gelir.

## Sık takılınan yerler

- Self-hosting rehberine göre oturumlar `bypassPermissions` kipinde başlıyor: agent komutları sormadan çalıştırıyor. Onu ana makineden, öbür oturumlardan ve bulutun metadata servisinden ayıran şey container.
- Gateway Worker'ı kendi alan adında çalışmalı: rehbere göre `workers.dev` üzerinde Worker'lar arası istekler ulaşmıyor.
- VM durdurulmuşken gelen Slack mesajı, VM yeniden açılana kadar bekliyor; VM'i bulutunun kendi araçlarıyla durdurup başlatıyorsun.
- Repoda bir de `SELFHOSTING.md` var; o belge Postgres, Redis ve KVM'li bare-metal sunucular isteyen ayrı bir operatör kurulumunu anlatıyor. README'nin bağlantı verdiği rehber yukarıdaki Cloudflare + VM yolu.

## Bağlantılar

- Repo: https://github.com/diggerhq/opencomputer
- README: https://github.com/diggerhq/opencomputer#readme
- Self-hosting rehberi: https://docs.opencomputer.dev/self-hosting/overview
- Belgeler: https://docs.opencomputer.dev
- Site: https://opencomputer.dev
- Sürümler: https://github.com/diggerhq/opencomputer/releases
- Sorunlar: https://github.com/diggerhq/opencomputer/issues
- Lisans: Apache-2.0 (https://github.com/diggerhq/opencomputer/blob/main/LICENSE)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki ["Boşuna para ödeme" derlemesi y2026-W52](../bolumler/yerine-y2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=gIw7A1DY49U. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
