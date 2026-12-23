---
repo: RitOnchain/opentick
url: https://github.com/RitOnchain/opentick
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-20
dogrulama: denenmedi
bolum: trend-short/t2026-12-22-1
ozet: Kendi bilgisayarında tek dosya olarak çalışan, hesap ve API anahtarı istemeyen açık kaynak grafik ve deneme işlem terminali.
---

# OpenTick — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenTick, README'nin deyişiyle TradingView'e hafif, kendi makinende çalışan, açık kaynak bir alternatif. Anthropic'in Rattle diliyle yazılmış; arayüzün tamamı (grafik motoru dahil) yaklaşık 130 KB'lık tek bir HTML dosyası olarak programın içine gömülü ve hiç bağımlılığı yok. 8 zaman aralığı, 8 gösterge, 11 çizim aracı, fiyat alarmları, geçmişi yeniden oynatma (bar replay), emir defteri derinliği ve sanal parayla deneme işlemi (paper trading) sunar. Hesap açmak ya da API anahtarı gerekmez; çizimlerin ve ayarların tarayıcında kalır. İşlemler her zaman deneme işlemidir. Lisansı MIT.

## Gereksinimler

- Kurmadan denemek için yalnız bir tarayıcı: canlı demo Binance'in herkese açık piyasa verisiyle BTC, ETH, SOL ve XRP fiyatlarını gösterir (Binance'e ulaşılamazsa simüle fiyatlara geçer).
- Yerelde çalıştırmak için: **yalnız x86-64 Linux**, AVX2 destekli işlemci, gcc, `bazel` adıyla kurulu [Bazelisk](https://bazel.build/install/bazelisk) ve [rustup](https://rustup.rs).
- Rattle derleyicisinin bir kerelik hazırlanması 4–6 saat ve 32 GiB RAM ister; sonraki derlemeler 16 GiB ile yapılır.
- Docker imajı isteğe bağlı (önce ikili dosya derlenmiş olmalı).

## Kurulum

Tarayıcıda denemek: README'deki canlı demoyu aç: https://ritonchain.github.io/opentick/

Yerelde (README'deki sırayla; Rattle bu reponun yanına klonlanır, OpenTick onu `../rattle/rattle` altında bulur):

```sh
# 1. Rattle, next to this repository (OpenTick finds it at ../rattle/rattle)
git clone https://github.com/anthropics/rattle.git
(cd rattle/antt && rustup target add x86_64-unknown-linux-musl)
(cd rattle/rattle && ./bootstrap.sh)          # once: 4-6 hours, 32 GiB

# 2. OpenTick
git clone https://github.com/RitOnchain/opentick.git
cd opentick
bazel run //crates/server:opentick            # builds, checks the proofs, and starts the server
```

Son komut derler, ispatları denetler ve sunucuyu başlatır.

## İlk çalıştırma

Sunucu açılınca tarayıcıda şu adrese git: **http://127.0.0.1:8080**

Ayarlar ortam değişkenleriyle verilir: `OPENTICK_HOST` (varsayılan `127.0.0.1`; ağdaki öbür cihazlardan erişmek için `0.0.0.0`), `OPENTICK_PORT` (varsayılan `8080`) ve `OPENTICK_TOKEN` (verilirse her API çağrısı bu token'ı ister; sayfayı `http://host:port/?token=<TOKEN>` diye açarsın). README'deki örnek:

```sh
OPENTICK_HOST=0.0.0.0 OPENTICK_TOKEN=$(openssl rand -hex 16) OPENTICK_PORT=9000 bazel run //crates/server:opentick
```

Derlenen tek dosyayı başka bir x86-64 Linux makinesine taşımak:

```sh
bazel build //crates/server:opentick
cp -L bazel-bin/crates/server/opentick ~/opentick && ~/opentick
```

Docker ile:

```sh
bazel build //crates/server:opentick
mkdir -p build && cp -L bazel-bin/crates/server/opentick build/opentick
docker build -t opentick .
docker run --rm -p 127.0.0.1:8080:8080 opentick   # local only; add -e OPENTICK_TOKEN=... to share it
```

## Sık takılınan yerler

- Rattle yalnız x86-64 Linux'ta çalışır; macOS ya da Windows'ta yerel derleme README'de anlatılmıyor, orada canlı demoyu kullan.
- Sunucuyu `0.0.0.0` üzerinde açarsan `OPENTICK_TOKEN` ver; vermezsen sunucu uyarı yazar.
- Canlı demoda sağ üstteki rozet hangi veriyi gördüğünü söyler (`LIVE · BINANCE DATA`, `DEMO · SIMULATED DATA`, `LIVE · NATIVE SERVER`). Binance akışı 15 saniye susarsa `LIVE · RECONNECTING…` görünür ve akış kendiliğinden yeniden bağlanır.

## Bağlantılar

- Repo: https://github.com/RitOnchain/opentick
- Canlı demo: https://ritonchain.github.io/opentick/
- Rattle dili: https://github.com/anthropics/rattle
- Issues: https://github.com/RitOnchain/opentick/issues
- Video: Haftanın Popüler Repoları, 22 Aralık 2026 tek repoluk Short

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-22-1 videosu için hazırlandı: https://www.youtube.com/shorts/4X5N5LCaDMg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
