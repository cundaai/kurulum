---
repo: l0ng-ai/openidea
url: https://github.com/l0ng-ai/openidea
lisans: Apache-2.0
surum: v0.1.62 (2026-12-21)
readme_tarihi: 2026-12-23
dogrulama: denenmedi
bolum: trend-short/t2026-12-23-7
ozet: IntelliJ IDEA'nın kısayollarını, araç pencerelerini ve her yerde arama alışkanlığını Rust çekirdekli hızlı bir yerel uygulamaya taşıyan açık kaynak IDE.
---

# OpenIDEA — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenIDEA, IntelliJ IDEA'nın çalışma biçimini (keymap, tool window'lar, search everywhere) Rust çekirdekli yerel bir uygulamaya taşır. README'ye göre editör, code insight, debugger, Git, terminal, veritabanı ve HTTP istemcileriyle 60'tan fazla dili destekler; macOS, Windows ve Linux için derlenir. README'deki ölçümde freqtrade projesi (Python, yaklaşık 770 dosya) OpenIDEA'da 1,1 saniyede, IntelliJ IDEA 2026.2.3'te 13,2 saniyede hazır oluyor; README, IDEA'nın Python'u daha derin analiz ettiğini, yani "hazır"ın iki tarafta aynı iş anlamına gelmediğini de not ediyor. Eklentiler eylem, tamamlama, hızlı düzeltme ve tool window ekleyebilir. Lisansı Apache-2.0.

## Gereksinimler

- macOS, Windows ya da Linux.
- macOS'ta Homebrew ile kurmak istersen Homebrew.

## Kurulum

README ayrı bir kurulum bölümü yazmıyor: indirme bağlantısı Releases sayfasını gösteriyor (https://github.com/l0ng-ai/openidea/releases/latest) ve macOS için Homebrew komutu veriyor:

```bash
brew install --cask l0ng-ai/tap/openidea
```

Windows ve Linux için Releases sayfasından sistemine uyan dosyayı indir. Ayrıntılar belgelerde: https://openidea.sh/en/introduction

## İlk çalıştırma

README ilk açılış adımlarını anlatmıyor. Uygulamayı açıp bir proje klasörü aç; IntelliJ IDEA kısayollarını biliyorsan aynılarını kullanabilirsin. Ölçümü kendi makinende ve projelerinde yinelemek için repo içindeki `perf/compare` klasörüne bak.

## Bağlantılar

- Repo: https://github.com/l0ng-ai/openidea
- Site: https://openidea.sh
- Belgeler: https://openidea.sh/en/introduction
- Türkçe README: https://github.com/l0ng-ai/openidea/blob/main/README.tr.md
- Sürümler: https://github.com/l0ng-ai/openidea/releases (son sürüm v0.1.62, 21 Aralık 2026)
- Issues: https://github.com/l0ng-ai/openidea/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-23-7 videosu için hazırlandı: https://www.youtube.com/shorts/AVkc3h3RrWA. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
