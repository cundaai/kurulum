---
repo: a2ui-project/a2ui
url: https://github.com/a2ui-project/a2ui
lisans: Apache-2.0
surum: cli-v0.5.0 (2026-11-23)
readme_tarihi: 2026-11-25
dogrulama: denenmedi
bolum: 2026-W48
ozet: Agent'ların metin yerine arayüz verisi gönderdiği, uygulamanın bunu React, Angular, Lit, Flutter, SwiftUI ve Jetpack Compose'da kendi bileşenleriyle çizdiği açık kaynak generative UI framework'ü.
---

# a2ui — kurulum ve ilk örnek

> **Bu belge, README'nin 25 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

A2UI (Agent-to-User Interface), agent'ların kullanıcıyla yalnız metinle değil, uygulamanın kendi bileşenleriyle çizilen widget'larla konuşmasını sağlayan açık kaynak generative UI framework'ü. İçinde düşük gecikmeyle arayüz akıtmak (streaming) için bir protokol, web ve mobil için native renderer'lar ve birkaç dilde agent SDK'ları var.

Temel fikir: arayüz kod olarak değil veri olarak gönderilir. Agent ile renderer arasındaki veri bir şemaya uyar; agent yalnız uygulama geliştiricisinin izin verdiği bileşenleri (catalog) kullanabilir, çalıştırılabilir kod gönderemez. README bunu özellikle agent uzaktaysa, üçüncü tarafsa ya da kart numarası, kişisel veri gibi verilere dokunmaması gerekiyorsa öneriyor. Aynı agent Flutter, React, SwiftUI ve Jetpack Compose'a aynı arayüzü akıtabilir; WebView ya da HTML gerekmez.

Paketler: Python (`a2ui-core`, `a2ui-agent-sdk`, `a2ui-a2a`, `a2ui-adk`), TypeScript (`@a2ui/web_core`, `@a2ui/lit`, `@a2ui/angular`, `@a2ui/react`, `@a2ui/agent`, `@a2ui/catalog-mcp` …), Dart/Flutter (`a2ui_core`, `a2ui_agent`, `a2ui_flutter`, `a2ui_cli`) ve Swift Package Manager ile SwiftUI renderer'ı. Lisansı Apache-2.0.

## Gereksinimler

- README genel bir gereksinim listesi vermiyor; seçtiğin yola göre değişir.
- Composer ve Theater yolları tarayıcıda çalışır, kurulum istemez.
- Quickstart örneği (Travel A2UI) belgeye göre bir Python agent sunucusu, React web istemcisi ve Flutter mobil istemcisinden oluşur; bunları çalıştıracak araçlar ve bir coding agent (Claude Code, Codex, Cursor, Antigravity vb.) gerekir.
- Kendi uygulamanda kullanmak için uygulamanın diline uygun renderer paketi (npm, PyPI, pub.dev ya da Swift Package Manager) ve agent tarafında bir model.

## Kurulum

README kurulum komutu vermiyor; "Getting started" bölümünde üç yol gösteriyor:

- **Quickstart** (~5 dk): backend ve frontend'i olan tam bir A2UI uygulaması. https://a2ui.org/quickstart/
- **A2UI Composer** (~1 dk, kurulum yok): görsel editörde A2UI JSON üretip herhangi bir agent prompt'una yapıştırırsın. https://a2ui-project.github.io/composer/
- **A2UI Theater** (~1 dk, kurulum yok): Lit, React ve Angular renderer'larında hazır streaming senaryolarını adım adım izlersin. https://a2ui-composer.ag-ui.com/theater

Quickstart sayfası kopyalanacak tek satırlık bir prompt veriyor: bunu coding agent'ına yapıştırırsın, agent üç komut çalıştırıp uygulamayı açar ve A2UI'ın nasıl çalıştığını anlatır. Aynı sayfa elle gitmek isteyenler için adım adım bir anlatım da sunuyor. Hiçbir şey klonlamadan coding agent'ına A2UI'ın protokol kurallarını ve SDK rehberlerini öğretmek için Quickstart sayfasındaki komut (README'de değil, belgede):

```bash
npx skills add a2ui-project/a2ui
```

Paketlerin her birinin kurulumu kendi klasöründeki README'de (örneğin `typescript/renderers/react/`, `python/a2ui_agent/`, `dart/a2ui_flutter/`).

## İlk çalıştırma

En hızlı deneme kurulum gerektirmeyen Composer: https://a2ui-project.github.io/composer/ adresinde bir arayüz tarif et, üretilen A2UI JSON'u incele ve kendi agent prompt'una yapıştır. Akışın nasıl göründüğünü görmek için Theater'da hazır senaryoları React, Lit ve Angular arasında karşılaştır.

Uçtan uca bir uygulama için Quickstart sayfasındaki prompt'u kopyalayıp coding agent'ına ver; Travel A2UI örneği açıldığında agent ekranda neyin A2UI olduğunu, catalog'u, agent skill'lerini ve renderer'ları uygulama açıkken anlatır. README bir kod örneği vermiyor; bu akış README'deki "Getting started" tablosundan ve Quickstart belgesinden alındı.

## Bağlantılar

- Repo: https://github.com/a2ui-project/a2ui
- Site: https://a2ui.org · Quickstart: https://a2ui.org/quickstart/ · Yol haritası: https://a2ui.org/roadmap/
- Protokol belirtimi: https://a2ui.org/specification/v1.0-a2ui/
- Desteklenen renderer'lar: https://a2ui.org/concepts/sdks/#renderer-sdk · agent SDK'ları: https://a2ui.org/concepts/sdks/#agent-sdk
- MCP Apps içinde A2UI: https://a2ui.org/guides/a2ui-in-mcp-apps/
- Coding agent skill'i: skills/a2ui/SKILL.md · CLI (`a2ui codegen`, `a2ui lint`): dart/a2ui_cli/
- Sürümler: https://github.com/a2ui-project/a2ui/releases (son sürüm cli-v0.5.0, 23 Kasım 2026)
- Issues: https://github.com/a2ui-project/a2ui/issues · Tartışmalar: https://github.com/a2ui-project/a2ui/discussions
- Video: Haftanın Popüler Repoları, 23–29 Kasım 2026 bölümü (listenin 3. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W48 bölümü](../bolumler/2026-W48.md) videosu için hazırlandı: https://www.youtube.com/watch?v=qD5hwLwbUyM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
