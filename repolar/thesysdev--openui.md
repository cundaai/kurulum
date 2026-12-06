---
repo: thesysdev/openui
url: https://github.com/thesysdev/openui
lisans: MIT
surum: "@openuidev/devtools@0.3.2 (2026-12-04)"
readme_tarihi: 2026-10-14
dogrulama: denenmedi
bolum: trend-short/t2026-12-06-6
ozet: Model çıktısını akış hâlinde React, Vue, Svelte ve Angular arayüz bileşenlerine çeviren açık generative UI framework'ü ve dili.
---

# openui — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenUI, generative UI için full-stack ve framework'ten bağımsız bir yapı. Merkezinde OpenUI Lang var: modelin ürettiği arayüz için tasarlanmış, akışa (streaming) uygun kısa bir dil. Model çıktısını yalnız metin olarak almak yerine bileşenlerini tanımlıyorsun, bu bileşen kütüphanesinden modele verilecek prompt talimatlarını üretiyorsun ve model yazdıkça yapılandırılmış arayüzü ekranda çiziyorsun. React, Vue, Svelte ve Angular için runtime'lar var; React tarafında grafik, form, tablo ve yerleşim bileşenleri ile hazır sohbet arayüzleri de geliyor. README'ye göre OpenUI Lang, JSON'a göre yüzde 67'ye kadar daha az token kullanıyor. README ayrıca projenin resmî bir kripto parası ya da coin'i olmadığını, bu adı kullanan varlıkların projeyle ilgisiz olduğunu vurguluyor. Lisansı MIT.

## Gereksinimler

- Node.js ve `npx` (README'deki komutlar npx ile çalışıyor).
- Bir LLM sağlayıcısı (uygulamanın modele bağlanması için; ayrıntı README'nin değil belgelerin konusu).
- İsteğe bağlı: agent'ına OpenUI bilgisi vermek için skills CLI.

## Kurulum

En hızlı başlangıç, hazır bir uygulama iskeleti oluşturmak (README "Quick Start"):

```bash
npx @openuidev/cli@latest create --name genui-chat-app
```

Oluşan uygulamada streaming, yerleşik arayüz bileşenleri ve OpenUI Lang desteği hazır geliyor.

Coding agent'ına OpenUI skill'ini eklemek için (README "Install"):

```bash
# With the skills CLI (works across all agents)
npx skills add thesysdev/skills --skill openui
```

Bu skill bileşen kütüphanesi tasarımını, OpenUI Lang sözdizimini, system prompt üretimini, Renderer'ı, SDK paketlerini ve bozuk LLM çıktısını ayıklamayı kapsıyor.

## İlk çalıştırma

1. Yukarıdaki `create` komutuyla `genui-chat-app` klasörünü oluştur.
2. Klasöre girip uygulamayı belgelerdeki talimatla çalıştır; README bu adımın komutunu vermiyor, ayrıntı https://www.openui.com belgelerinde.
3. Kendi bileşenlerini ekleyip bunlardan prompt talimatı üretebilir, Playground'da OpenUI Lang'ı deneyebilirsin.

## Bağlantılar

- Repo: https://github.com/thesysdev/openui
- Site ve belgeler: https://www.openui.com
- Sürümler: https://github.com/thesysdev/openui/releases (son etiket @openuidev/devtools@0.3.2, 4 Aralık 2026)
- Issues: https://github.com/thesysdev/openui/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-06-6 videosu için hazırlandı: https://www.youtube.com/shorts/HrkmNzOBNwE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
