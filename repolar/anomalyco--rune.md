---
repo: anomalyco/rune
url: https://github.com/anomalyco/rune
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-27
dogrulama: denenmedi
bolum: 2026-W52
ozet: Aynı Rust koduyla macOS, Windows, Linux, iOS, Android ve web için arayüz yazdıran, GPU ile çizen UI framework'ü.
---

# rune — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Rune, Rust ile yazılan yerel uygulamalar için bir arayüz framework'ü. Pencereyi GPU ile kendisi çizer; metin, yerleşim ve animasyon da kendi içindedir. macOS, Windows, Linux, iOS, Android ve web hedeflerini destekler. Her uygulama ekransız da çalışabilir: bir coding agent arayüzü PNG olarak çizdirir, öğe ağacını okur ve sahte girdiyle dener. Lisansı MIT.

## Gereksinimler

- Rust ve cargo (rustup ile).
- Windows'ta MSVC araç zinciri için rustup'ın istediği Visual Studio C++ build tools. GNU araç zinciri kullanıyorsan ayrıca MinGW-w64 binutils gerekir.
- README'ye göre Rune henüz ön sürüm: belirli bir `dev` commit'ine sabitlemen gerekir.

## Kurulum

Var olan bir projeye eklemek için `Cargo.toml` dosyasına (`<dev rev>` yerine `dev` dalındaki bir commit'in kimliği gelir):

```toml
[dependencies]
rune = { git = "https://github.com/anomalyco/rune", rev = "<dev rev>" }
```

Yeni proje açmak ve paketlemek için komut satırı aracı:

```sh
cargo install --git https://github.com/anomalyco/rune --rev <dev rev> rune-cli
```

## İlk çalıştırma

```sh
rune new my-app
cd my-app
rune dev
```

`rune dev` geliştirme döngüsünü başlatır; masaüstü paketi için `rune bundle` kullanılır.

Repoyu indirdiysen en küçük örneği pencere açmadan PNG olarak çizdirebilirsin (examples/README.md):

```sh
cargo run -p hello -- --snap target/hello.png --scene on
```

Coding agent ile başlamak için README'nin önerdiği istem (`<thing>` yerine yapmak istediğini yaz):

> Build me a <thing> with Rune (github.com/anomalyco/rune). Start from examples/hello and check your work headlessly.

## Sık takılınan yerler

- Rune satırlarının hepsinde aynı adres ve aynı `rev` kullanılmalı; `scripts/check_rune_pins.py` bunu denetler.
- Windows'ta GNU araç zinciriyle `dlltool` hatası alırsan README, MSYS2 kurup `pacman -S mingw-w64-ucrt-x86_64-binutils` çalıştırmayı ve `C:\msys64\ucrt64\bin` klasörünü `PATH`'e eklemeyi söylüyor.
- Proje pull request kabul etmiyor; hata ve fikirler için issue açılıyor.

## Bağlantılar

- Repo: https://github.com/anomalyco/rune
- Örnekler: https://github.com/anomalyco/rune/tree/dev/examples
- Komut satırı aracı: https://github.com/anomalyco/rune/blob/dev/crates/rune-cli/README.md
- Electron'dan geçiş: https://github.com/anomalyco/rune/blob/dev/ELECTRON.md
- React'ten geçiş: https://github.com/anomalyco/rune/blob/dev/REACT.md
- Issues: https://github.com/anomalyco/rune/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52 bölümü](../bolumler/2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=6VXiO5Xqcy4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
