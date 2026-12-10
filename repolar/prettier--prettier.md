---
repo: prettier/prettier
url: https://github.com/prettier/prettier
lisans: MIT
surum: 3.10.2 (2026-12-03)
readme_tarihi: 2026-11-19
dogrulama: denenmedi
bolum: trend-short/t2026-12-09-9
ozet: Kodu okuyup kendi kurallarıyla ve satır uzunluğunu hesaba katarak yeniden yazan, birçok dili destekleyen açık kaynak code formatter.
---

# Prettier — kurulum ve ilk örnek

> **Bu belge, README'nin 19 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Prettier, "opinionated" bir code formatter'dır: kodunu ayrıştırır ve en uzun satır sınırını hesaba katarak kendi kurallarıyla yeniden yazar, gerekince satırları böler. Böylece bütün kod tabanı tek tip görünür. README'nin saydığı diller: JavaScript, TypeScript, Flow, JSX, JSON, CSS, SCSS, Less, HTML, Vue, Angular, GraphQL, Markdown ve YAML. Editörde kaydederken, pre-commit hook'unda ya da CI'da çalıştırılabilir; README'ye göre böylece code review'da biçimle ilgili yorum yazmaya gerek kalmaz. Lisansı MIT.

## Gereksinimler

README gereksinim yazmıyor; kurulum ve seçenekler belgelerde (aşağıdaki bağlantılar). Prettier bir npm paketidir, bu yüzden Node.js ve bir paket yöneticisi gerekir.

## Kurulum

README kurulum anlatmıyor; "Install", "Options", "CLI" ve "API" başlıklı belgelere yönlendiriyor: https://prettier.io/docs/install

## İlk çalıştırma

README adım adım bir ilk çalıştırma vermiyor. Ne yaptığını README'deki örnek gösteriyor; şu tek satır:

```js
foo(reallyLongArg(), omgSoManyParameters(), IShouldRefactorThis(), isThereSeriouslyAnotherOne());
```

Prettier'dan sonra satır uzunluğuna sığacak biçimde şöyle olur:

```js
foo(
  reallyLongArg(),
  omgSoManyParameters(),
  IShouldRefactorThis(),
  isThereSeriouslyAnotherOne(),
);
```

Kurmadan denemek için tarayıcıdaki Playground: https://prettier.io/playground

## Bağlantılar

- Repo: https://github.com/prettier/prettier
- Site ve belgeler: https://prettier.io · kurulum: https://prettier.io/docs/install · seçenekler: https://prettier.io/docs/options · CLI: https://prettier.io/docs/cli
- Issues: https://github.com/prettier/prettier/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-09-9 videosu için hazırlandı: https://www.youtube.com/shorts/rV4KQTaym0I. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
