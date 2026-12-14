---
repo: duongductrong/Snapzy
url: https://github.com/duongductrong/Snapzy
lisans: BSD-3-Clause
surum: v2.3.0 (2026-12-12)
readme_tarihi: 2026-12-12
dogrulama: denenmedi
bolum: yerine/y2026-W50
ozet: macOS menü çubuğundan ekran görüntüsü alan, ekran kaydı yapan, not ekleyip düzenlemeyi sağlayan açık kaynak uygulama.
---

# Snapzy — kurulum ve ilk örnek

> **Bu belge, README'nin 12 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Snapzy, macOS için menü çubuğunda çalışan yerel bir ekran görüntüsü ve ekran kaydı uygulamasıdır; geliştiricisi onu açık kaynak bir CleanShot X alternatifi olarak tanıtıyor. Tam ekranı, seçtiğin bir alanı ya da bir uygulama penceresini yakalayabilir; kaydırılan içeriği canlı önizlemeyle tek görüntüde birleştirebilir; görüntüdeki yazıyı Apple Vision ile çıkarabilir. Çektiklerine not ekleyip düzenleyebilir, son ekran görüntülerini, videoları ve GIF'leri geçmiş listesinden yeniden kullanabilirsin. Lisansı BSD-3-Clause.

## Gereksinimler

- macOS 13.0 ya da üstü.
- Kurulum için Homebrew ya da terminal.
- İlk açılışta Ekran Kaydı izni; mikrofon ve kamera izni yalnız o kayıt girişlerini kullanacaksan gerekir.

## Kurulum

Homebrew ile:

```bash
brew install --cask snapzy
```

Belirli bir sürümü kurmak için:

```bash
curl -fsSL https://raw.githubusercontent.com/duongductrong/Snapzy/v2.3.0/install.sh | bash
```

Ya da Releases sayfasından bir sürüm indirip Snapzy.app'i Applications klasörüne taşıyabilirsin. README'ye göre uygulama Apple tarafından imzalanmış ve onaylanmış (notarized).

## İlk çalıştırma

Uygulamayı aç, sorulduğunda Ekran Kaydı iznini ver; macOS isterse uygulamayı yeniden başlat. Sonra README'nin hızlı başlangıcı:

1. Bir alanı yakalamak için ⇧⌘4'e, tam ekran görüntüsü için ⇧⌘3'e bas.
2. Çıkan Quick Access kartından sonucu kopyala, üzerine not ekle, düzenle, sürükle ya da yükle.
3. Son ekran görüntülerini, videoları ve GIF'leri bulmak için History'yi aç.

Kaldırmak istersen README'deki komut (uygulama destek klasörünü silip silmeyeceğini sorar; klasörü tutmak için `n` yanıtla):

```bash
curl -fsSL https://raw.githubusercontent.com/duongductrong/Snapzy/master/uninstall.sh | bash
```

## Bağlantılar

- Repo: https://github.com/duongductrong/Snapzy
- Site: https://snapzy.app
- İndirme: https://github.com/duongductrong/Snapzy/releases

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki ["Boşuna para ödeme" derlemesi y2026-W50](../bolumler/yerine-y2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=EszXvfE0qZk. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
