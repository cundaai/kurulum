---
repo: pola-rs/polars
url: https://github.com/pola-rs/polars
lisans: MIT
surum: py-2.2.0 (2026-11-24)
readme_tarihi: 2026-11-30
dogrulama: denenmedi
bolum: 2026-W49-3
ozet: Rust ile yazılmış, DataFrame API'si ve SQL ile sorgulanan, çok çekirdekte paralel çalışan hızlı veri analizi motoru.
---

# polars — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Polars, Rust ile yazılmış analitik bir sorgu motoru. Sorgularını DataFrame API'siyle, SQL ile ya da ikisini karıştırarak yazarsın; hepsi aynı optimizer ve motordan geçer. README'deki öne çıkanlar: çok iş parçacıklı, vektörel (SIMD) çalışma; belleği aşan işlemlerde diske taşma (spill to disk); ifade (expression) tabanlı güçlü API; I/O ve expression plugin'leriyle genişletme; isteğe bağlı NVIDIA GPU hızlandırma; Apache Arrow biçimiyle kopyasız veri paylaşımı. Python, Rust, Node.js, R ve SQL için belgeleri var. Lisansı MIT.

## Gereksinimler

- Python ve pip (README'deki kurulum yolu Python içindir).
- Kaynaktan derlemek için: güncel Rust derleyicisi ve maturin.
- 2^32'den (~4,2 milyar) fazla satır, 2011 öncesi eski işlemci ya da Apple Silicon'da Rosetta altında `x86-64` Python gibi durumlarda README özel kurulum için kurulum rehberine yönlendiriyor.

## Kurulum

En son sürümü kur:

```sh
pip install polars
```

İsteğe bağlı bağımlılıklar (feature flags) için kullanıcı rehberindeki kurulum sayfasına bak.

Kaynaktan derleme (en yeni kod ya da işlemcine göre en yüksek performans için), README'deki sırayla:

1. Güncel Rust derleyicisini kur (https://www.rust-lang.org/tools/install).
2. maturin'i kur: `pip install maturin`
3. `cd py-polars` ve şunlardan birini seç: `make build` (hızlı derlenir, yavaş çalışır, debug kontrolleri açık), `make build-release` (hızlı çalışır, derlemesi uzun), `make build-dist-release` (en hızlı dosya, çok uzun derleme). README'de `make build-debug`, `make build-nodebug-release` ve `make build-debug-release` seçenekleri de var.

İşlemcin eskiyse ve AVX2 gibi komutları desteklemiyorsa derleme komutuna `LTS_CPU=1` ekle. Rust'taki Python bağlantı crate'inin adı `py-polars` olsa da Python paketi ve modülü `polars` adını taşır.

## İlk çalıştırma

README'deki DataFrame API örneği: bir Parquet dosyasını tembel (lazy) okur, gönderilmiş siparişleri süzer, müşteriye göre toplar ve sıralar. Sorgu kendiliğinden optimize edilir ve bütün çekirdeklerde paralel çalışır (`orders.parquet` senin dosyanla değişmeli):

```python
import polars as pl

df = (
    pl.scan_parquet("orders.parquet")
    .filter(pl.col("status") == "shipped")
    .group_by("customer_id")
    .agg(
        pl.col("amount").sum().alias("total"),
        pl.len().alias("n_orders"),
    )
    .sort("total", descending=True)
    .collect()
)
```

Aynı veriyi SQL ile de sorgulayabilir, iki yolu karıştırabilirsin; kapsamdaki DataFrame ve LazyFrame'ler adıyla sorgulanır, SQL sonucu normal bir LazyFrame döner:

```python
orders = pl.scan_parquet("orders.parquet")

df = (
    pl.sql("SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id")
    .filter(pl.col("total") > 1_000)
    .collect()
)
```

## Bağlantılar

- Repo: https://github.com/pola-rs/polars
- Kullanıcı rehberi: https://docs.pola.rs · Kurulum rehberi: https://docs.pola.rs/user-guide/installation/
- SQL rehberi: https://docs.pola.rs/user-guide/sql/intro/
- Coding agent'lar için: Polars skill'i https://github.com/polars-inc/skills/tree/main/skills/polars · MCP ve LLM notları https://docs.pola.rs/user-guide/misc/polars_llms/
- Performans karşılaştırması (PDS-H): https://www.pola.rs/benchmarks.html
- Sürümler: https://github.com/pola-rs/polars/releases (son Python sürümü py-2.2.0, 24 Kasım 2026)
- Issues: https://github.com/pola-rs/polars/issues
- Video: Haftanın Popüler Repoları, 2–4 Aralık 2026 Cuma bölümü (listenin 3. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-3 bölümü](../bolumler/2026-W49-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=_J1YrJsOimE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
