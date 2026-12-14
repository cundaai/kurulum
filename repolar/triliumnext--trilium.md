---
repo: TriliumNext/Trilium
url: https://github.com/TriliumNext/Trilium
lisans: AGPL-3.0
surum: v0.108.1 (2026-12-11)
readme_tarihi: 2026-12-05
dogrulama: denenmedi
bolum: trend-short/t2026-12-13-1
ozet: Büyük kişisel bilgi tabanları kurmak için açık kaynak, hiyerarşik, masaüstünde ve kendi sunucunda çalışan not uygulaması.
---

# Trilium Notes — kurulum ve ilk örnek

> **Bu belge, README'nin 5 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Trilium Notes, büyük kişisel bilgi tabanları kurmaya odaklanan, açık kaynak ve farklı işletim sistemlerinde çalışan hiyerarşik bir not uygulaması. Notlar ağaç yapısında düzenlenir. Masaüstü uygulaması olarak tek başına ya da kendi sunucuna kurup tarayıcıdan ve telefondan erişerek kullanılabilir. Arayüzü Türkçe dahil birçok dile çevrilmiş. Lisansı AGPL-3.0.

## Gereksinimler

- Masaüstü: Windows, macOS ya da Linux.
- Tarayıcıdan kullanım için bir sunucu kurulumu; README'ye göre şimdilik yalnız Chrome ve Firefox'un son sürümleri destekleniyor ve deneniyor.
- Android: resmî uygulama Google Play'de; aynı sürümdeki bir sunucuyla eşitlenir.
- Kaynaktan derlemek için Git ve `pnpm`.

## Kurulum

Windows ve macOS: [son sürüm sayfasından](https://github.com/TriliumNext/Trilium/releases/latest) Windows için `.exe`, macOS için `.dmg` dosyasını indir. Kurmadan çalışan `.zip` de var. Paket yöneticileriyle:

```bash
winget install TriliumNext.Notes
```

```bash
brew install --cask trilium-notes
```

Linux: dağıtımının paketi varsa onu kullan (Flathub'da `org.triliumnotes.Trilium`). Son sürüm sayfasında `.deb`, `.rpm`, AppImage ve kurmadan çalışan `.zip` de var.

Sunucu (Docker dahil): Docker Hub'daki `triliumnext/trilium` imajı ve [sunucu kurulum belgesi](https://docs.triliumnotes.org/user-guide/setup/server). README sunucu komutlarını kendisi yazmıyor, bu belgeye yönlendiriyor.

Kaynaktan Windows masaüstü uygulaması derlemek (README'deki örnek):

```shell
git clone https://github.com/TriliumNext/Trilium.git
cd Trilium
pnpm install
pnpm run --filter desktop electron-forge:make --arch=x64 --platform=win32
```

## İlk çalıştırma

1. Masaüstü uygulamasını aç; notlarını ağaç yapısında oluşturmaya başla.
2. Uygulama içinde F1 tuşu belgeleri açar (README: aynı belgeler docs.triliumnotes.org adresinde).
3. Birden çok cihazda kullanacaksan bir sunucu kur ve masaüstü ya da Android uygulamasını o sunucuyla eşitle; sunucunun web arayüzü masaüstü uygulamasıyla neredeyse aynı.

README adım adım bir ilk örnek vermiyor; ayrıntılar "Getting Started Guide" belgesinde.

## Sık takılınan yerler

- zadam/trilium'dan geliyorsan: Trilium mevcut verini açar ve ilk açılışta veritabanını yükseltir. v0.90.4'e kadar olan sürümler eski zadam/trilium v0.63.7 ile eşitlenebilir, sonrakiler eşitlenemez; masaüstü uygulamasını ve sunucuyu birlikte yükselt (README).
- Flathub sürümü verisini kendi kum havuzunda tutar ve boş açılır; eski notları taşımak için Desktop Installation belgesine bak (README).
- Üçüncü taraf TriliumDroid'in eşitleme sürümü sunucununkiyle aynı olmalı; README, onu kullanırken sunucuda otomatik güncellemeyi kapatmayı öneriyor.

## Bağlantılar

- Repo: https://github.com/TriliumNext/Trilium
- Site: https://triliumnotes.org
- Belgeler: https://docs.triliumnotes.org
- Sunucu kurulumu: https://docs.triliumnotes.org/user-guide/setup/server
- Sürümler: https://github.com/TriliumNext/Trilium/releases (son sürüm v0.108.1, 11 Aralık 2026)
- Issues: https://github.com/TriliumNext/Trilium/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-13-1 videosu için hazırlandı: https://www.youtube.com/shorts/sdv8Ohr4vuA. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
