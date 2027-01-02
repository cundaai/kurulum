---
repo: jub0t/Concat
url: https://github.com/jub0t/Concat
lisans: AGPL-3.0
surum: v0.2.15 (2026-12-27)
readme_tarihi: 2026-12-27
dogrulama: denenmedi
bolum: 2026-W53-3
ozet: Windows, Mac, Linux ve Android için filigransız, hesap istemeyen açık kaynak video düzenleyici.
---

# Concat — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Concat bir video düzenleyici. Konuşmayı yazıya döküyor; yazıdan sildiğin sözcükler videodan da kesiliyor. Uzun kayıttan dikey kısa videolar çıkarıyor, sözcük sözcük ilerleyen altyazı ekliyor, arka planı kaldırıyor ve 4K'ya kadar dışa aktarıyor. README'ye göre filigran, hesap ve abonelik yok; düzenleme ve yapay zekâ özellikleri kendi cihazında çalışıyor. CapCut projelerini içe aktarabiliyor; CapCut ile resmî bir bağı yok.

## Gereksinimler

- Windows: 64 bit Intel ya da AMD.
- macOS: Apple silicon ya da Intel.
- Linux: x86_64 ya da ARM.
- Android telefon ya da tablet.
- Altyazı, seslendirme ve arka plan kaldırma özellikleri bir kez indirilir, sonra çevrimdışı çalışır.
- Ayrıntılı sistem gereksinimleri: https://concatapp.com/guides/system-requirements

## Kurulum

README yalnız iki resmî kaynağı gösteriyor: https://concatapp.com ve https://github.com/jub0t/Concat/releases. Sistemine uyan dosyayı indir:

- Windows: kurulum dosyası ya da `.msi`
- Linux: `.deb`, `.rpm`, `.AppImage` ya da Arch paketi
- macOS ve Android: aynı indirme sayfası

Kaynaktan derlemek istersen Rust 1.93 ya da üstü, FFmpeg 7+ geliştirme kütüphaneleri, cmake ve bir C++ derleyicisi gerekir. macOS'ta FFmpeg:

```sh
brew install ffmpeg
```

Repoyu indirdikten sonra:

```sh
cd src
cargo run -p concat          # the editor window
```

## İlk çalıştırma

1. Uygulamayı aç ve videonu içine bırak.
2. Konuşmayı yazıya döktür; istemediğin sözcükleri yazıdan sil.
3. Altyazı stilini seç ve dışa aktar.

Adım adım ilk kurgu: https://concatapp.com/guides/first-edit

Claude gibi bir agent'a bağlamak için yerleşik MCP sunucusu `concat --mcp` ile açılır; ayarı docs/MCP.md dosyasında.

## Sık takılınan yerler

- Kaynaktan derlerken Linux dağıtımının FFmpeg'i 7'den eskiyse README, BtbN'in `shared` derlemesini `FFMPEG_DIR` ile göstermeyi söylüyor.
- Uygulamayı kullanmak serbest. Kodu kapalı kaynaklı bir üründe kullanacaksan AGPL koşullarına ve LICENSING.md dosyasına bak.

## Bağlantılar

- Repo: https://github.com/jub0t/Concat
- Site ve indirme: https://concatapp.com
- Türkçe README: https://github.com/jub0t/Concat/blob/main/docs/README.tr.md
- MCP ayarı: https://github.com/jub0t/Concat/blob/main/docs/MCP.md
- Issues: https://github.com/jub0t/Concat/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-3 bölümü](../bolumler/2026-W53-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=CVk_HqmWe7o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
