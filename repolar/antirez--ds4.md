---
repo: antirez/ds4
url: https://github.com/antirez/ds4
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-18
dogrulama: denenmedi
bolum: trend-short/t2026-12-20-9
ozet: DeepSeek V4 Flash başta olmak üzere birkaç büyük dil modelini kişisel donanımda Metal, CUDA ve ROCm ile çalıştıran küçük, yerel çıkarım motoru (DwarfStar).
---

# ds4 (DwarfStar) — kurulum ve ilk örnek

> **Bu belge, README'nin 18 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

ds4 (README'de adı DwarfStar), birkaç güçlü büyük dil modelini insanların gerçekten sahip olabileceği donanımda çalıştırmayı hedefleyen küçük, yerel bir çıkarım motoru. Önce DeepSeek V4 Flash için iyileştirilmiş; DeepSeek V4.1 Flash, Mistral 5 Nano ve Flash, GLM 5.2 / 5.3, DeepSeek V4 PRO, Qwen3.8 Flash Next ve daha küçük Qwen4-35B-A3B'yi de destekliyor (hangi modelin hangi arka uçta çalıştığı README'de ayrı ayrı yazıyor). Kod bilerek dar tutulmuş: genel bir GGUF çalıştırıcı değil, projenin kendi ürettiği GGUF dosyalarını kullanır. Model yükleme, prompt hazırlama, tool çağrıları, KV durumu, HTTP sunucusu ve yerleşik coding agent birlikte test edilir. Lisansı MIT.

## Gereksinimler

- Desteklenen donanımlardan biri (README'nin platform tablosu): Apple Silicon'da Metal (ana hedef), DGX Spark, Strix Halo / Framework Desktop ya da bir veya daha çok CUDA kartı (Ada/L40S dahil). Her platformun belgesi ön koşulları ve bellek hesabını anlatır.
- Bol bellek: README ilk çalıştırma için 96 ya da 128 GB'lık bir makinede DeepSeek V4 Flash Q2'yi öneriyor; 64 GB'lık Mac için başlangıç seçeneği Qwen3.8'in küçük Q2 sürümü. Daha küçük Mac'te SSD streaming kullanılabilir. Modelin yanında bağlam ve çalışma tamponları için de yer bırak.
- Hızlı bir yerel SSD (bazı modellerin n-gram tabloları diskten okunur) ve model indirmek için yüzlerce GB boş yer.

## Kurulum

```sh
git clone https://github.com/antirez/ds4.git
cd ds4
```

Platformuna göre derle (README'deki tablo):

- Apple Silicon'da Metal: `make` (docs/METAL.md)
- DGX Spark: `make cuda-spark` (docs/DGX_SPARK.md)
- Strix Halo / Framework Desktop: `make strix-halo` (docs/STRIX_HALO.md)
- Bir ya da birden çok CUDA kartı: `make cuda-generic` (docs/CUDA_MULTI_GPU.md)

96 ya da 128 GB'lık makinede ilk çalıştırma için DeepSeek V4 Flash Q2'yi indir:

```sh
./download_model.sh ds4f-q2
```

İndirilenler `gguf/` klasörüne gider; yarım kalan indirmeyi sürdürmek için aynı komutu yeniden çalıştır. Öbür modeller docs/MODELS.md'de.

## İlk çalıştırma

Derleme bitip model indikten sonra (README'nin örnekleri):

```sh
./ds4
./ds4 -p "Explain Redis streams in one paragraph."
./ds4-agent
./ds4-server --ctx 32768
```

- `./ds4` çok turlu etkileşimli CLI'ı açar: `/help`, `/read FILE`, `/ctx N`, `/quit`; Ctrl+C üretimi keser.
- `./ds4-agent` ayrı bir HTTP sunucusu olmadan doğrudan çıkarım yapan yerleşik coding agent; oturumlar `~/.ds4/kvcache` altında `/save`, `/list`, `/switch <sha>` ile saklanır ve sürdürülür.
- `./ds4-server` varsayılanda `http://127.0.0.1:8000` adresini dinler. Pi, OpenCode, Codex CLI ya da Claude Code'u bağlamak için bunu kullan ve docs/CLIENTS.md'yi izle.

Varsayılan model `ds4flash.gguf` bağlantısıdır; başka bir dosya için `-m FILE` ver. Komutlar normalde repo kökünden çalışır; başka yerden başlatırken `--chdir /path/to/ds4` kullan. Her programın bütün seçenekleri için `--help`.

64 GB'lık Mac için README'nin başlangıç örneği (Qwen3.8 küçük Q2; indirme tek bir 137,10 GiB dosya):

```sh
./download_model.sh qwen38-q2
./ds4 --ctx 8192 --prefill-chunk 1024
```

## Sık takılınan yerler

- Düşünme (thinking) varsayılanda açık; doğrudan cevap için `--nothink` ya da `/nothink`.
- Görsel içeren oturumlar henüz kaydedilemiyor. Kayıtlı konuşmalar ve iz dosyaları özel bilgi içerebilir; sohbet günlükleri `~/.ds4/chatlogs/` altında kalır.
- README'nin yazarı (Salvatore) projeyi bir "çalışan şablon" olarak görüyor ve kendi donanımına uyarlamak için coding agent kullanmayı öneriyor; her donanım düzeni hazır desteklenmiyor.

## Bağlantılar

- Repo: https://github.com/antirez/ds4
- Modeller ve bellek: https://github.com/antirez/ds4/blob/main/docs/MODELS.md
- Metal: https://github.com/antirez/ds4/blob/main/docs/METAL.md
- İstemci kurulumu: https://github.com/antirez/ds4/blob/main/docs/CLIENTS.md
- Sunucu: https://github.com/antirez/ds4/blob/main/docs/SERVER.md
- Issues: https://github.com/antirez/ds4/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-20-9 videosu için hazırlandı: https://www.youtube.com/shorts/cA8Z5sUi6ao. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
