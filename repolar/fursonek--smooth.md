---
repo: fursonek/smooth
url: https://github.com/fursonek/smooth
lisans: GPL-3.0
surum: v0.7.1 (2026-12-29)
readme_tarihi: 2026-12-29
dogrulama: denenmedi
bolum: trend-short/t2026-12-31-3
ozet: Windows 11'in görev çubuğu, Başlat menüsü, Alt+Tab ve hızlı ayarlarının yerine geçen, Rust ile yazılmış açık kaynak arayüz.
---

# Smooth — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Smooth, Windows 11'de görev çubuğunun, Başlat menüsünün, Alt+Tab'ın ve hızlı ayarların yerine geçen tek dosyalık bir programdır. Çubukta uygulamalar, tarih, hava durumu, bellek ve işlemci gibi parçalar ayrı ayrı durur; ortadaki parça tıklanınca müzik, sayaç, takvim, yapılacaklar ve bildirimlerin olduğu bir panele dönüşür. Kopyaladıklarını listeler, ekran görüntüsünü istediğin uygulamaya sürüklemene izin verir. Arayüz dilleri arasında Türkçe de var. Lisansı GPL-3.0.

README projeyi "0.7, early" diye tanımlıyor: çalışıyor ama genç, pürüzler beklenmeli.

## Gereksinimler

- Windows 11 (x64 ya da ARM64)
- Yönetici izni gerekmez
- Kaynaktan derlemek için [Rust](https://rustup.rs) ve Visual Studio C++ derleme araçları

## Kurulum

[Son sürüm](https://github.com/fursonek/smooth/releases/latest) sayfasından `smooth.exe` dosyasını indir; ARM işlemcili bilgisayar için `smooth-arm64.exe`. Program tek dosyadır:

```
smooth.exe --try        beside the Windows taskbar, no keys taken
smooth.exe              the real thing
smooth.exe --install    copies it to your programs, with a shortcut
```

Sırasıyla: Windows görev çubuğunun yanında deneme, asıl kullanım, programlara kopyalayıp kısayol oluşturma.

Dosya imzalı değil, bu yüzden Windows ilk açılışta uyarı verebilir. Çalıştırmadan önce dosyanın yayımlanan dosya olduğunu PowerShell'de denetle; çıkan değer sürüm sayfasında dosyanın yanında yazan değerle aynı olmalı:

```
(Get-FileHash .\smooth.exe -Algorithm SHA256).Hash
```

Değer farklıysa dosyayı çalıştırma.

Kaynaktan derlemek için `cargo build --release`; program `target\release` klasöründe oluşur.

## İlk çalıştırma

1. Önce `smooth.exe --try` ile dene: normal görev çubuğunun yanında açılır, hiçbir şeyi değiştirmez.
2. Beğenirsen `smooth.exe` ile başlat. Windows tuşu Başlat ve aramayı, Win+V kopyaladıklarını, Win+A hızlı ayarları, Alt+Tab pencereleri açar.
3. Hangi parçaların görüneceğini **Settings → Islands**, çubuğun yerini ve davranışını **Settings → Bar** altından ayarla.
4. Kapatmak için `--quit`, kaldırmak için `--uninstall` (ya da Windows'un yüklü uygulamalar listesi).

## Sık takılınan yerler

- **Eski görev çubuğu geri gelmezse:** `smooth --restore`. README'ye göre program kapanınca ya da çökünce ikinci, küçük bir süreç çubuğu geri getirir.
- **Microsoft Defender dosyaya trojan derse:** README önce yukarıdaki değeri denetlemeni, aynıysa dosyayı Microsoft'a yanlış alarm olarak göndermeni ve Defender'ı açık bırakmanı istiyor.
- **Klavye:** kısayolları yakalayabilmek için bütün tuşlar programın bir hook'undan geçer; README bunların bilgisayardan çıkmadığını yazıyor. Bazı virüs tarayıcıları bu yüzden uyarabilir.
- **Bir mesaj iki kez görünüyorsa** **Settings → Notifications** altında Windows bildirimlerinden ya da Smooth'unkilerden birini kapat.
- Sanal masaüstleri ve Win+Tab Windows'ta kalır; yönetici olarak çalışan bir program öndeyken Windows'un kendi Başlat menüsü ve Alt+Tab'ı görülebilir.

## Bağlantılar

- Repo: https://github.com/fursonek/smooth
- Sürümler: https://github.com/fursonek/smooth/releases
- Değişiklikler: https://github.com/fursonek/smooth/blob/main/CHANGELOG.md
- Issues: https://github.com/fursonek/smooth/issues
- Discord: https://discord.gg/ypYdthMUR6

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-31-3 videosu için hazırlandı: https://www.youtube.com/shorts/y2dw6Ssm9ps. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
