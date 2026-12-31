---
repo: dkaraush/tinyasr
url: https://github.com/dkaraush/tinyasr
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-29
dogrulama: denenmedi
bolum: trend-short/t2026-12-30-5
ozet: Konuşmayı cihazın içinde yazıya çeviren, Türkçe dahil 75 dili destekleyen küçük konuşma tanıma kütüphanesi.
---

# tinyasr — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

tinyasr, konuşmayı telefonda, bilgisayarda ya da tarayıcıda (WebAssembly) yazıya çeviren bir Rust kütüphanesi ve model koleksiyonudur. Model başına indirme yaklaşık 30–38 MiB, bellek kullanımı yaklaşık 120 MiB. Canlı akışla çalışır; noktalama, büyük harf, sözcük zamanları ve paragraf ayırma hazır gelir. Konuşulan dili de tanıyabilir. README'deki karşılaştırmada Türkçe için sözcük hata oranı FLEURS'te 7,5, Common Voice 17'de 7,9. Lisansı, modeller dahil, Apache-2.0.

## Gereksinimler

- Denemek için yalnız bir tarayıcı (canlı demo).
- Yerel derleme için Rust ve `cargo`. README en düşük Rust sürümünü yazmıyor.
- Son kullanıcı uygulaması değil, kütüphanedir: kendi uygulamana bağlaman gerekir.

## Kurulum

README hazır paket ya da kurulum dosyası anlatmıyor; yalnız yerel derleme komutunu veriyor. Repoyu indirip klasöründe çalıştır:

```bash
cargo build --release --features c-api
# library will be built at target/release/libtinyasr.a
# include headers are at include/tinyasr.h and include/tinylid.h (language identification)
```

Modeller reponun `models/` klasöründe ve HuggingFace sayfasında duruyor.

## İlk çalıştırma

1. Derlemeden önce canlı demoyu aç: https://dkaraush.github.io/tinyasr/web/
2. Türkçeyi dene ve sonucu kendi sesinle ölç.
3. Kendi uygulamanda kullanmak için derlenen `libtinyasr.a` dosyasını ve `include/tinyasr.h` başlığını projene ekle. README örnek bir çağrı kodu vermiyor; işlevler başlık dosyasında.

## Bağlantılar

- Repo: https://github.com/dkaraush/tinyasr
- Canlı demo: https://dkaraush.github.io/tinyasr/web/
- Karşılaştırma: https://dkaraush.github.io/tinyasr/benchmark.html
- Modeller: https://huggingface.co/TelegramMessenger/TinyASR
- Issues: https://github.com/dkaraush/tinyasr/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-30-5 videosu için hazırlandı: https://www.youtube.com/shorts/whUdnYcomIg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
