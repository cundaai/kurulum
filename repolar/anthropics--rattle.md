---
repo: anthropics/rattle
url: https://github.com/anthropics/rattle
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-22-2
ozet: Programın doğru çalıştığını işlemcide çalışan baytlara kadar ispatlamaya yarayan, Rust'a benzeyen araştırma dili.
---

# Rattle — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Derleme adımları reponun kendi belgesinden: `rattle/README.md` (17 Aralık 2026).

## Ne işe yarar

Rattle, Anthropic'in yayımladığı, Rust'a benzeyen ve bağımlı tiplere (dependent types) sahip bir dil. Fonksiyonlara `requires` ve `ensures` sözleşmeleri yazılır; derleyici bunları ispat yükümlülüğüne çevirir ve doğrulanmış backend'leriyle x86 Linux çalıştırılabilir dosyası üretirken programın anlamının korunduğunu ispatlar. README'ye göre hedefler: uçtan uca doğrulama, Rust'tan 10 kat hızlı debug derlemesi hedefi ve LLVM O3 ile yarışan doğrulanmış bir O3 backend. Repoda üç parça var: Rattle dili (`rattle/`), sözleşme ve ispatların yazıldığı AnTT ispat yardımcısı (`antt/`) ve x86 işlemcileri ile Linux süreçlerinin biçimsel modeli (`x86-model/`). Örnekler arasında doğrulanmış bir zlib, doğrulanmış bir ışın izleyici ve Linux'u açabilen x86 modeli var. Lisansı Apache-2.0.

**Uyarı (README):** Araştırma önizlemesi; bakımı yapılmıyor ve katkı kabul edilmiyor. Güvenlik denetiminden geçmedi; güvenilmeyen ya da kötü niyetli kodun dağıtımı veya doğrulanması için kullanılmamalı.

## Gereksinimler

`rattle/README.md` "Building from source" bölümüne göre:

- Derleyicinin ilk hazırlanması (bootstrap) 12 çekirdek ve 32 GiB bellekle 4–6 saat sürer.
- [rustup](https://rustup.rs), ağ erişimi, Bash 4.4 ya da üstü, GNU komut satırı araçları (coreutils 8.31 ya da üstü).
- x86 modeli `../x86-model` konumunda (repo klonlandığında `rattle/` klasörünün yanında durur).
- Kütüphane derlemesi için `bazel` (README'nin "Building without proofs" örneğinde kullanılır).

## Kurulum

Ana README kurulum komutu vermez; derleyiciyi derlemeyi `rattle/README.md`'ye bırakır. Oradaki komutlar `rattle/` klasörünün içinde çalıştırılır:

```sh
(cd ../antt && rustup target add x86_64-unknown-linux-musl)
./bootstrap.sh
```

Bu adım AnTT'yi Cargo ile derler, AnTT ile ilk derleyiciyi kurar, sonra derleyiciyi kendisiyle dört kez yeniden derler ve son iki derlemenin bayt bayt aynı olduğunu denetler. Sonuç `build/rattle` dosyasıdır. Sağlıklı bir çalıştırma bir saat boyunca hiçbir şey yazmayabilir. Derleyiciyi ya da mantığı değiştirdikten sonra mevcut derleyiciden yaklaşık 45 dakikada yeniden derlemek için `./bootstrap.sh build/rattle`.

## İlk çalıştırma

`rattle/README.md`'deki "Building without proofs" örneği, ispatları atlayarak bir örnek programı (`bank`) derleyip çalıştırır. README'nin uyarısı: bu kipte Rattle hiçbir güvence vermez.

```sh
bazel build --output_groups=code //library/{core,os,access,heap,global,alloc,std}
build/rattle build --unproved --crate-name bank --output build/bank \
    --library-crates core,os,access,heap,global,alloc,std \
    $(for c in core os access heap global alloc std; do echo $c=bazel-bin/library/$c/$c.rti; done) \
    bank=tests/first_programs/bank/src/main.rt,core,std
build/bank
```

Ana README'nin "Getting Started" önerileri: dili öğrenmek için `rattle/docs/GUIDE.md`, AnTT için `antt/docs/primer.md`; bir yapay zekâ modeliyle çalışmak için `skills` klasöründeki iki skill (Agent Skills biçiminde, aracının skill klasörüne kopyalanabilir); x86 modelinde ikili dosya çalıştırmak için `x86-model/README.md`.

## Bağlantılar

- Repo: https://github.com/anthropics/rattle
- Derleme belgesi: https://github.com/anthropics/rattle/blob/main/rattle/README.md
- Rehber: https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md · AnTT primer: https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md
- Tehdit modeli: https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md
- Video: Haftanın Popüler Repoları, 22 Aralık 2026 tek repoluk Short

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-22-2 videosu için hazırlandı: https://www.youtube.com/shorts/P1RbD1IXvgI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
