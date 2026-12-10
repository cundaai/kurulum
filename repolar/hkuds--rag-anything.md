---
repo: HKUDS/RAG-Anything
url: https://github.com/HKUDS/RAG-Anything
lisans: MIT
surum: v1.4.4 (2026-10-28)
readme_tarihi: 2026-11-23
dogrulama: denenmedi
bolum: trend-short/t2026-12-09-1
ozet: Metin, görsel, tablo ve denklem içeren belgeleri tek sistemde işleyip soru sorulabilir hâle getiren, LightRAG üzerine kurulu açık kaynak bir RAG framework'ü.
---

# RAG-Anything — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

RAG-Anything, içinde metin, görsel, tablo, denklem ve grafik bulunan belgeleri (PDF, Office belgeleri, görseller) parçalara ayırıp her içerik türünü kendi yöntemiyle işleyen, sonra bunlara soru sormanı sağlayan bir RAG framework'üdür. LightRAG üzerine kuruludur. README'ye göre belgede görsel varsa sorgu sırasında görseli bir görsel dil modeline (VLM) de gösterebilir. Ayrıştırıcı olarak MinerU (varsayılan), Docling ya da PaddleOCR seçilebilir. Lisansı MIT.

## Gereksinimler

- Python 3.10 ve üstü. Varsayılan ayrıştırıcı MinerU 3.x yalnız Python 3.10–3.13'ü destekliyor; Python 3.14'te MinerU kurulmaz, Docling ayrıştırıcısı kullanılır ya da ortam Python 3.13 ile kurulur.
- MinerU 4.x henüz desteklenmiyor; `mineru --version` 3.x göstermeli.
- Office belgeleri (.doc, .docx, .ppt, .pptx, .xls, .xlsx) için LibreOffice kurulu olmalı.
- Bir LLM ve embedding için API erişimi (README örneği OpenAI uyumlu bir uç kullanıyor; anahtarı kendin verirsin).
- MinerU modelleri ilk kullanımda kendiliğinden iner.

## Kurulum

PyPI'den (README'nin önerdiği yol):

```bash
# Basic installation
pip install raganything

# With optional dependencies for extended format support:
pip install 'raganything[all]'              # All optional features (Docling not included)
```

Kaynaktan, uv ile:

```bash
git clone https://github.com/HKUDS/RAG-Anything.git
cd RAG-Anything
uv sync
```

LibreOffice (Office belgeleri için), macOS'ta:

```bash
brew install --cask libreoffice
```

Ubuntu/Debian'da: `sudo apt-get install libreoffice`.

MinerU kurulumunu denetle (3.x göstermeli):

```bash
mineru --version
```

## İlk çalıştırma

Kaynaktan kurduysan örnek betiğin seçeneklerini gör:

```bash
uv run python examples/raganything_example.py --help
```

README'deki uçtan uca örnekte bir `RAGAnythingConfig` (çalışma klasörü `./rag_storage`, `parser="mineru"`, görsel/tablo/denklem işleme açık) kurulur, LLM, görsel model ve embedding işlevleri tanımlanır, bir belge (`path/to/your/document.pdf`) işlenir ve ardından soru sorulur. Örnekteki `api_key` yerine kendi anahtarını (`<API_ANAHTARI>`) yaz; README'deki tam kod örneği "Usage Examples" bölümünde.

## Sık takılınan yerler

- MinerU 4.x kuruluysa `check_parser_installation()` `False` döner; aynı ortama 3.x kur: `pip install -U "mineru[core]>=3.4.1,<4"`.
- Küçük Linux ya da Docker imajlarında (`python:3.12-slim` gibi) `libGL.so.1` ya da `libxcb.so.1` hatası çıkarsa: `apt-get update && apt-get install -y --no-install-recommends libgl1 libglib2.0-0`.
- `uv sync` sırasında ağ zaman aşımında (özellikle opencv paketleri) README `UV_HTTP_TIMEOUT=120 uv sync` öneriyor.

## Bağlantılar

- Repo: https://github.com/HKUDS/RAG-Anything
- Teknik rapor: http://arxiv.org/abs/2510.12323
- Sürümler: https://github.com/HKUDS/RAG-Anything/releases
- Issues: https://github.com/HKUDS/RAG-Anything/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-09-1 videosu için hazırlandı: https://www.youtube.com/shorts/f44KifuCz6I. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
