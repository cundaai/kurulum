---
repo: microsoft/graphrag
url: https://github.com/microsoft/graphrag
lisans: MIT
surum: v3.3.0 (2026-10-08)
readme_tarihi: 2026-08-14
dogrulama: denenmedi
bolum: trend-short/t2026-12-28-9
ozet: Metinlerden LLM ile bilgi grafiği çıkarıp soruları bu grafiğe göre cevaplayan Microsoft araştırma projesi.
---

# GraphRAG — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Ağustos 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

GraphRAG, düz metinden LLM yardımıyla düzenli veri ve bilgi grafiği çıkaran bir pipeline'dır. Amaç, LLM'in kendi belgelerin hakkındaki sorulara bu grafiğe dayanarak cevap vermesi. Bir araştırma projesidir, Microsoft'un resmî destekli ürünü değildir. README'ye göre büyük ölçüde bakım modunda: yeni özellik eklenmiyor, hata ve güvenlik düzeltmeleri sürüyor. Lisansı MIT.

## Gereksinimler

- Python 3.10–3.12 (başlangıç belgesi).
- OpenAI ya da Azure OpenAI API anahtarı. İndeksleme bu hesapta ücretli kullanım yaratır.

## Kurulum

README kurulum için başlangıç belgesine yönlendiriyor; komutlar o belgeden (docs/get_started.md).

```bash
mkdir graphrag_quickstart
cd graphrag_quickstart
python -m venv .venv
```

macOS ve Linux:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

Sonra:

```bash
python -m pip install graphrag
```

## İlk çalıştırma

1. Çalışma klasörünü hazırla ve sorulduğunda modelleri seç:

```sh
graphrag init
```

2. Oluşan `.env` dosyasında `GRAPHRAG_API_KEY=<API_KEY>` satırına kendi anahtarını yaz.
3. Örnek metni indir:

```sh
curl https://www.gutenberg.org/cache/epub/24022/pg24022.txt -o ./input/book.txt
```

4. İndeksle (genellikle birkaç dakika sürer):

```sh
graphrag index
```

5. Soru sor:

```sh
graphrag query "What are the top themes in this story?"
```

Belirli bir kişi ya da ayrıntı için:

```sh
graphrag query \
"Who is Scrooge and what are his main relationships?" \
--method local
```

## Sık takılınan yerler

- İndeksleme pahalı olabilir. Belge, önce örnek metinle ve ucuz modellerle denemeni öneriyor.
- Hazır ayarlar kendi verinde en iyi sonucu vermeyebilir; README prompt ayarı (prompt tuning) öneriyor.
- Küçük sürüm geçişlerinde `graphrag init --root [path] --force` çalıştır. Bu komut ayarlarının ve prompt'larının üstüne yazar, önce yedek al.
- `.env` dosyasını git'e ekleme.

## Bağlantılar

- Repo: https://github.com/microsoft/graphrag
- Belgeler: https://microsoft.github.io/graphrag
- Başlangıç: https://microsoft.github.io/graphrag/get_started/
- Prompt ayarı: https://microsoft.github.io/graphrag/prompt_tuning/overview/
- Makale: https://arxiv.org/pdf/2404.16130

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-28-9 videosu için hazırlandı: https://www.youtube.com/shorts/QlvIh2NRGKU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
