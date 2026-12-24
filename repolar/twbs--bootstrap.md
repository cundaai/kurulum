---
repo: twbs/bootstrap
url: https://github.com/twbs/bootstrap
lisans: MIT
surum: v5.3.9 (2026-11-11)
readme_tarihi: 2026-11-23
dogrulama: denenmedi
bolum: 2026-W52-2
ozet: Telefona uyumlu web sayfaları için hazır HTML, CSS ve JavaScript bileşenleri sunan, dünyanın en çok kullanılan frontend framework'lerinden biri.
---

# Bootstrap — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bootstrap, telefona ve masaüstüne uyumlu web sayfaları yapmak için hazır HTML, CSS ve JavaScript bileşenleri sunan bir frontend framework'ü: ızgara düzeni, düğmeler, formlar, menüler, pencereler. 2011'den beri geliştiriliyor. README'ye göre reponun ana dalı Bootstrap 6 üzerinde çalışıyor; README'nin hızlı başlangıç komutları 6.0.0-alpha.2 ön sürümünü kuruyor. Bootstrap 5'in kaynak kodu ve belgeleri `v5-dev` dalında; GitHub'daki son kararlı sürüm v5.3.9 (11 Kasım 2026). Lisansı MIT.

## Gereksinimler

- Bir web projesi ve tarayıcı. Paketle kurmak için npm, Yarn, Bun, Composer ya da NuGet'ten biri.
- Belgeleri yerelde çalıştırmak için Node.js.

## Kurulum

README'nin hızlı başlangıç seçenekleri (hepsi 6.0.0-alpha.2 ön sürümü):

```bash
npm install bootstrap@6.0.0-alpha.2
```

- Yarn: `yarn add bootstrap@6.0.0-alpha.2`
- Bun: `bun add bootstrap@6.0.0-alpha.2`
- Composer: `composer require twbs/bootstrap:6.0.0-alpha.2`
- NuGet: CSS için `Install-Package bootstrap`, Sass için `Install-Package bootstrap.sass`
- Repoyu klonlamak: `git clone https://github.com/twbs/bootstrap.git`
- Ya da son sürümün ZIP dosyasını README'deki "Download the latest release" bağlantısından indir.

Kararlı Bootstrap 5 kullanmak istiyorsan `v5-dev` dalındaki README'ye ve getbootstrap.com'daki 5.3 belgelerine bak.

## İlk çalıştırma

README ilk sayfa için getbootstrap.com/docs/6.0/getting-started/ sayfasını gösteriyor: framework'ün içeriği, şablonlar ve örnekler orada.

Belgeleri kendi bilgisayarında çalıştırmak için (README, "Running documentation locally"):

1. `npm install` ile Node.js bağımlılıklarını (Astro dahil) kur.
2. `npm run test` ile dağıtılan CSS, JavaScript ve belge dosyalarını yeniden üret.
3. `/bootstrap` kök klasöründe `npm run docs-serve` çalıştır.
4. Tarayıcıda `http://localhost:9001` adresini aç.

## Sık takılınan yerler

- 6.0.0-alpha.2 bir ön sürüm; yayındaki bir siteye koymadan önce kararlı 5.3 sürümünü düşün (README ana dalın Bootstrap 6 geliştirmesi olduğunu söylüyor).

## Bağlantılar

- Repo: https://github.com/twbs/bootstrap
- Belgeler: https://getbootstrap.com · Bootstrap 6 başlangıç: https://getbootstrap.com/docs/6.0/getting-started/
- Bootstrap 5 dalı: https://github.com/twbs/bootstrap/tree/v5-dev
- Sürümler: https://github.com/twbs/bootstrap/releases (son sürüm v5.3.9, 11 Kasım 2026)
- Issues: https://github.com/twbs/bootstrap/issues
- Video: Haftanın Popüler Repoları, 21–23 Aralık 2026 bölümü (listenin 10. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-2 bölümü](../bolumler/2026-W52-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=LA3G4YNf04A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
