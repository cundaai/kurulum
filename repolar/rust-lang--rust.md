---
repo: rust-lang/rust
url: https://github.com/rust-lang/rust
lisans: Apache-2.0
surum: 1.101.0 (2026-12-24)
readme_tarihi: 2026-02-15
dogrulama: denenmedi
bolum: 2026-W52
ozet: Hızlı ve bellek açısından güvenli programlar yazmak için kullanılan Rust programlama dilinin ana reposu.
---

# rust — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Şubat 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bu repo Rust programlama dilinin kendisi: derleyici, standart kütüphane ve belgeler burada. README üç özelliği öne çıkarıyor: hız ve düşük bellek kullanımı, bellek ve thread hatalarını derleme sırasında yakalayan tip sistemi, iyi belgeler ve araçlar (paket yöneticisi Cargo, rustfmt, Clippy, rust-analyzer). Lisansı MIT ve Apache 2.0.

## Gereksinimler

- Linux, macOS ya da Windows.
- Bir linker. macOS'ta `xcode-select --install`, Ubuntu'da `build-essential` paketi, Windows'ta kurulumun yönlendirdiği Visual Studio araçları.

## Kurulum

README kurulum için resmî kitaba (The Rust Programming Language, 1.1 Installation) gönderiyor; aşağıdaki komutlar oradan. Linux ya da macOS:

```sh
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

Windows'ta https://www.rust-lang.org/tools/install sayfasındaki kurulum dosyasını indir ve yönergeleri izle.

Repoyu kaynaktan derlemek mümkün ama README bunu önermiyor (INSTALL.md).

## İlk çalıştırma

Kurulumu doğrula:

```sh
rustc --version
```

Sürüm numarası, commit kimliği ve tarih görünmeli. Sonraki adım kitabın "Hello, World!" bölümü: https://doc.rust-lang.org/book/ch01-02-hello-world.html

Güncellemek için:

```sh
rustup update
```

## Sık takılınan yerler

- `rustc` bulunamıyorsa Rust'ın `PATH`'te olduğunu denetle; Linux ve macOS'ta `echo $PATH`.
- Linker hatası alırsan bir C derleyicisi kur; bazı Rust paketleri de C derleyicisi ister.
- Kaldırmak için `rustup self uninstall`.

## Bağlantılar

- Repo: https://github.com/rust-lang/rust
- Site: https://www.rust-lang.org
- Kurulum bölümü: https://doc.rust-lang.org/book/ch01-01-installation.html
- Resmî kitap: https://doc.rust-lang.org/book/index.html
- Sürümler: https://github.com/rust-lang/rust/releases

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52 bölümü](../bolumler/2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=6VXiO5Xqcy4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
