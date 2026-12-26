---
repo: anomalyco/blood
url: https://github.com/anomalyco/blood
lisans: MIT
surum: v0.0.22 (2026-12-24)
readme_tarihi: 2026-12-24
dogrulama: denenmedi
bolum: trend-short/t2026-12-25-2
ozet: Native koda ve WebAssembly'ye derlenen, erken aşamadaki sistem programlama dili.
---

# blood — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Blood, native koda ve WebAssembly'ye derlenen bir sistem programlama dili. `blood check` önceki sonuçları yeniden kullanır, `blood test` sonucu değişmiş olamayacak testleri atlar; README, dilin kendi 3,6 milyon satırlık kodunda bir derleyici fonksiyonundaki tek satırlık değişikliğin yaklaşık 0,2 saniyede denetlendiğini yazıyor. Bellek sahipliğini derleme sırasında denetler; garbage collector ve lifetime parametresi yoktur. Aynı repoda native arayüz, SQL ve HTTP kütüphaneleri de bulunur. Lisansı MIT.

**Uyarı (README):** Blood erken pre-alpha aşamasında, 1.0'dan önce geriye uyumluluk yok. Sahiplik denetiminde bilinen boşluklar var; kriptografi ve TLS denetimden geçmedi. Production'da kullanma.

## Gereksinimler

- Apple silicon üzerinde macOS 15 ve üstü: Xcode Command Line Tools
- Linux x86-64: glibc 2.27+, Clang 16+, Intel Haswell ya da AMD Zen ve daha yeni işlemci
- Linux arm64: glibc 2.27+, Clang 16+, AWS Graviton2 ya da Raspberry Pi 5 ve daha yeni işlemci
- Windows 10/11 x86-64: deneysel, ayrı rehberi var (docs/windows-bootstrap.md)

## Kurulum

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh &&
  sh install.sh
export PATH="$HOME/.blood/bin:$PATH"
```

macOS ve Linux'ta `blood update` son sürümü kurar; Windows'ta kurulum yeniden çalıştırılır.

## İlk çalıştırma

Yeni bir proje oluştur, testlerini ve programı çalıştır:

```sh
blood new hello && cd hello
blood test
blood run
```

README'deki sayfalama örneğini denemek için şunu `hello` projesindeki `main.blood` dosyasının sonuna ekleyip `blood test` çalıştır. Test bilerek başarısız olur: son sayfa tam dolmadığında `page_count` aşağı yuvarlar.

```rust
fn page_count(rows: u64) -> u64 { rows / 25 }

test "all rows fit on the pages" (seed: u64, mut random: std.Tape) {
    let rows = random.pick(1000)
    assert page_count(rows) * 25 >= rows
}
```

## Sık takılınan yerler

- Daha eski işlemciler için derlerken `BLOOD_CPU=generic` ayarlanır.
- WebAssembly derlemeleri `wasm-ld` ister.
- `ui` kütüphanesi macOS'ta Xcode Command Line Tools 16.3 ve üstünü, Linux'ta Clang 19 ve üstüyle ek paketleri ister.

## Bağlantılar

- Repo: https://github.com/anomalyco/blood
- Site: https://blood-lang.org
- Windows rehberi: https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md
- Issues: https://github.com/anomalyco/blood/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-25-2 videosu için hazırlandı: https://www.youtube.com/shorts/2pe6e3JVKlM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
