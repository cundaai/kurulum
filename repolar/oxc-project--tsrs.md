---
repo: oxc-project/tsrs
url: https://github.com/oxc-project/tsrs
lisans: Apache-2.0
surum: v7.1.0-beta.tsrs9 (2026-12-03)
readme_tarihi: 2026-11-16
dogrulama: denenmedi
bolum: 2026-W49-3
ozet: TypeScript 7 derleyicisinin ve language server'ının Rust'a taşınmış, daha az bellek kullanıp daha hızlı tip denetimi yapmayı hedefleyen beta sürümdeki yerine geçen hâli.
---

# tsrs — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

`tsrs`, TypeScript 7 derleyicisinin ve language server'ının Rust ile yazılmış, olduğu yere takılan (drop-in) karşılığı. Hedef TypeScript ile %100 uyum, çok daha az bellek ve daha hızlı tip denetimi. `--fast` kipi makineye ve projeye göre checker sayısını ayarlar, ek önbellekler açar. `tsrs-lint`, Oxlint'in tipe duyarlı kurallarında tsgolint'in yerine kullanılabilir. WebAssembly paketi (`@tsrs/wasm`) ve bir Node API'si de var. Lisansı Apache-2.0; TypeScript'ten türetilmiştir, Microsoft ile bağı yoktur.

**Beta uyarısı:** Proje henüz kararlı sürümde değil. Son sürüm `7.1.0-beta.tsrs9` ve README'ye göre bütün sürümler, kararlı TypeScript'i hedefleyenler dahil, tsrs ön sürümü (prerelease) sayılıyor ve npm'de `next` etiketiyle yayımlanıyor. Ekip, TypeScript 7.1'e karşı %100 uyumlu kararlı bir sürüm çıkarmayı hedefliyor; desteklenen özellikler ve bilinen eksikler uyumluluk belgesinde.

## Gereksinimler

- Bir TypeScript projesi ve README'nin komutlarında kullanılan `pnpm`. README Node.js sürümü belirtmiyor.
- Tipe duyarlı lint için Oxlint 1.92.0 ve üstü (README).
- Kurmadan denemek için tarayıcı playground'u yeter: https://tsrs-playground.void.app

## Kurulum

README'nin "Get started" bölümü projeye geliştirme bağımlılığı olarak ekleyip hemen tip denetimi yapıyor:

```sh
pnpm add -D tsrs
pnpm exec tsrs --noEmit --fast
```

README, sürümlerin npm'in `next` etiketine yayımlandığını yazıyor: `pnpm add -D tsrs@next`.

Oxlint ile tipe duyarlı lint için (README'nin "Type-aware lint" bölümü):

```sh
pnpm add -D oxlint tsrs
TSRS_FAST=1 pnpm exec oxlint --type-aware --type-check
```

Kaynaktan derleme README'de yok; katkı rehberine (CONTRIBUTING.md) yönlendiriyor.

## İlk çalıştırma

Proje klasöründe tip denetimini çıktı üretmeden çalıştır:

```sh
pnpm exec tsrs --noEmit --fast
# Or enable the same preset through the environment:
TSRS_FAST=1 pnpm exec tsrs --noEmit
```

`--fast` olmadan tsrs, sabitlenmiş TypeScript derleyicisinin ayarlarını izler (dört checker, dosya sayısıyla sınırlı). `--fast`, `strict`, `skipLibCheck`, `noCheck` gibi denetim seçeneklerini değiştirmez. Hangi TypeScript sürümüne denk geldiğini `tsrs --version` gösterir.

## Sık takılınan yerler

- Varsayılan kip, checker sayısı ya da dosya sırası değişince TypeScript'in kendisindeki bilinen tanı (diagnostic) farklarını aynen taşır; kalan farklar README'nin bağlantı verdiği DEFAULTS belgesinde.
- Sürüm sıralaması: SemVer `tsrsN` kısmını metin olarak karşılaştırdığı için `tsrs10`, `tsrs9`'dan önce sıralanır (README).
- `oxlint --type-check` yalnız Oxlint'in lint ettiği dosyaların tipini denetler; tsconfig programının tamamı için ayrıca `tsrs --noEmit` çalıştırmak gerekir (README).
- Hata bildirimleri issue olarak açılabilir (küçük bir yeniden üretme örneğiyle); pull request'ler şimdilik kapalı.

## Bağlantılar

- Repo: https://github.com/oxc-project/tsrs
- npm: https://www.npmjs.com/package/tsrs
- Duyuru yazısı: https://blog.cloudflare.com/typescript-rust-port/
- Playground: https://tsrs-playground.void.app
- Belgeler: komut satırı ve bellek ayarı (docs/USAGE.md), editör kurulumu (docs/LSP.md), Node API (docs/NODE_API.md), uyumluluk (docs/COMPATIBILITY.md), sürüm notları (docs/STATUS.md): https://github.com/oxc-project/tsrs/tree/main/docs
- Sürümler: https://github.com/oxc-project/tsrs/releases (son sürüm v7.1.0-beta.tsrs9, 3 Aralık 2026)
- Issues: https://github.com/oxc-project/tsrs/issues
- Video: Haftanın Popüler Repoları, 2–4 Aralık 2026 Cuma bölümü (listenin 6. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-3 bölümü](../bolumler/2026-W49-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=_J1YrJsOimE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
