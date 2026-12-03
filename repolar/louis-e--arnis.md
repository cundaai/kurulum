---
repo: louis-e/arnis
url: https://github.com/louis-e/arnis
lisans: Apache-2.0
surum: v3.5.0 (2026-11-19)
readme_tarihi: 2026-11-15
dogrulama: denenmedi
bolum: 2026-W49-2
ozet: Haritada seçtiğin gerçek bir bölgeyi OpenStreetMap ve yükseklik verisinden Minecraft, Luanti ya da Hytale dünyasına çeviren açık kaynak masaüstü uygulaması.
---

# arnis — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Arnis, gerçek dünyadaki bir yeri coğrafyası, arazi yükseltisi ve binalarıyla birlikte Minecraft dünyasına dönüştürür. OpenStreetMap'teki yol, bina ve arazi verisini yükseklik verisiyle birleştirip ayrıntılı bir harita üretir; memleketini, büyük şehirleri ya da doğal manzaraları oynanabilir bir dünyaya çevirebilirsin. Minecraft Java Edition (1.21.4 ve üstü), Bedrock Edition, Luanti (Minetest) ve Hytale için dünya üretir. Dünya ölçeği, doğma noktası ve bina içlerinin üretilmesi gibi ayarlar var. Rust ile yazılmış; Windows, macOS ve Linux'ta çalışır. Lisansı Apache-2.0.

## Gereksinimler

- Windows, macOS ya da Linux.
- Üretilen dünyayı açmak için oyunun kendisi: Minecraft Java Edition 1.21.4 ya da üstü, Bedrock Edition, Luanti ya da Hytale.
- Kaynaktan derlemek istersen Rust araç zinciri (`cargo`); Nix kullanıyorsan `nix run` ile doğrudan çalıştırılabilir.
- Harita ve yükseklik verisi indirildiği için internet bağlantısı.

## Kurulum

README'ye göre iki yol var: hazır sürümü indirmek ya da projeyi kendin derlemek.

1. Hazır sürüm: https://github.com/louis-e/arnis/releases sayfasından işletim sistemine uygun son sürümü indir. README ayrı bir kurulum adımı anlatmıyor; indirdiğin uygulamayı açarsın.

   README'nin açık uyarısı: resmî kaynaklar yalnız bu GitHub sayfası ve https://arnismc.com. Arnis'i başka bir siteden indirme; kendini projeyle bağlantılı gösteren başka siteler resmî değildir ve zararlı olabilir.

2. Kaynaktan derleme (README'nin katkı bölümündeki komutlar). Arayüzlü sürüm:

```bash
cargo run --release
```

   Komut satırı sürümü (`C:/YOUR_PATH` kısmını kendi Minecraft `saves` klasörünle, `--bbox` değerini kendi bölgenin koordinatlarıyla değiştir):

```bash
cargo run --release --no-default-features -- --output-dir="C:/YOUR_PATH/.minecraft/saves" --bbox="min_lat,min_lng,max_lat,max_lng"
```

   Nix ile doğrudan:

```bash
nix run github:louis-e/arnis -- --output-dir=YOUR_PATH/.minecraft/saves --bbox="min_lat,min_lng,max_lat,max_lng"
```

## İlk çalıştırma

1. Arnis'i aç.
2. Haritada dikdörtgen aracıyla dünyaya çevirmek istediğin bölgeyi seç.
3. İstersen ayarları değiştir: dünya ölçeği, doğma noktası, bina içlerinin üretilmesi gibi.
4. *Start Generation* düğmesine bas; üretim bitince dünyayı oyunda aç.

Küçük bir bölgeyle (birkaç sokak) başlamak mantıklı; README alan büyüklüğü için bir sınır vermiyor ama veri ve üretim süresi seçilen alanla büyür. Komut satırı seçenekleri (üretim kipleri, kış teması, One World gibi) wiki'deki Command Line Usage sayfasında.

## Sık takılınan yerler

- Yalnız resmî kaynaktan indir: GitHub Releases ya da arnismc.com. README başka sitelerdeki indirmelerin zararlı olabileceğini özellikle yazıyor.
- Windows'taki çalıştırılabilir dosya bu repodaki release iş akışıyla derlenip SignPath ile imzalanıyor (README "Code Signing Policy"); imzasız bir dosya görürsen resmî olmayabilir.
- Ayarlar, komut satırı kullanımı ve SSS için README seni GitHub Wiki'ye yönlendiriyor.

## Bağlantılar

- Repo: https://github.com/louis-e/arnis
- Resmî site: https://arnismc.com
- Belgeler (wiki): https://github.com/louis-e/arnis/wiki/ · Komut satırı: https://github.com/louis-e/arnis/wiki/Command-Line-Usage
- Sürümler: https://github.com/louis-e/arnis/releases (son sürüm v3.5.0, 19 Kasım 2026)
- Issues: https://github.com/louis-e/arnis/issues · Discord: https://discord.gg/mA2g69Fhxq
- Video: Haftanın Popüler Repoları, 30 Kasım – 2 Aralık 2026 Çarşamba bölümü (listenin 9. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-2 bölümü](../bolumler/2026-W49-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=tqC0qDgWUKs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
