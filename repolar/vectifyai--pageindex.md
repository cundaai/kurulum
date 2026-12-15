---
repo: VectifyAI/PageIndex
url: https://github.com/VectifyAI/PageIndex
lisans: MIT
surum: v0.8.11 (2026-12-11)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-14-10
ozet: Vektör veritabanı ve parçalama kullanmadan belgeden içindekiler benzeri bir ağaç çıkarıp LLM'e soruyu cevaplayan sayfaları buldurtan, akıl yürütmeye dayalı RAG kütüphanesi.
---

# PageIndex — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

PageIndex, vektör veritabanı ve parçalama (chunking) kullanmayan, akıl yürütmeye dayalı bir RAG yaklaşımıdır. README'ye göre belgeyi bir insan gibi okur: PDF'in kendi düzeninden, LLM kullanmadan, LLM'ler ve agent'lar için iyileştirilmiş bir içindekiler tablosuna benzeyen bir ağaç çıkarır; index modeli yalnız düğüm özetlerini yazar. Soru sorulunca chat modeli bu ağaçta arayıp doğru sayfaları bulur ve cevabı yazar; istersen her iddia sayfa numarasıyla kaynak gösterir. Kendi LLM'inle ya da OpenAI Agents SDK, Anthropic SDK, Claude Agent SDK, LangChain gibi agent framework'leriyle kullanılır. Ayrıca ücretli PageIndex Cloud hizmeti var. Lisansı MIT.

## Gereksinimler

- Python ve `pip`.
- Kullandığın sağlayıcının API anahtarı (OpenAI için `OPENAI_API_KEY`, Anthropic için `ANTHROPIC_API_KEY`, OpenRouter için `OPENROUTER_API_KEY`). Model adları LiteLLM adlandırmasını izler. README'ye göre Claude aboneliğin varsa Claude Code üzerinden anahtarsız da kullanılabilir (`pageindex[claude]`).
- Yerel kip metin tabanlı PDF'lerle çalışır; taranmış dosyalar ve görsel anlama için README PageIndex Cloud'u gösteriyor.

## Kurulum

```bash
pip install -U pageindex
```

Claude aboneliğiyle kullanmak için:

```bash
pip install -U "pageindex[claude]"
```

Anthropic SDK ile agent kurmak için `pip install -U "pageindex[anthropic]"`.

## İlk çalıştırma

README'nin hızlı başlangıç örneği (anahtar yerine kendi anahtarını yaz):

```python
import os
from pageindex import PageIndexClient

os.environ["OPENAI_API_KEY"] = "<API_ANAHTARI>"

client = PageIndexClient(
    index="gpt-6-luna",                 # model to build the tree index
    chat="gpt-6.2-sol",                 # model to search the tree
)
doc_id = client.submit_document("report.pdf")["doc_id"]

answer = client.chat("What was the 2023 operating margin?", doc_id=doc_id)
print(answer)
```

`submit_document` ağacı senin makinende kurar; indekslenen belgeler `./.pageindex` klasöründe tutulur. Ne indekslendiğini görmek için:

```python
tree = client.get_document_structure(doc_id)    # titles, page ranges, summaries; no text
pages = client.get_page_content(doc_id, "5-7")  # the text of pages 5 to 7
docs = client.list_documents()                  # every indexed document
```

Kaynak göstererek cevap için `citations=True`:

```python
cited = client.chat("Summarize this document.", doc_id=doc_id, citations=True)
```

Claude aboneliğiyle model adlarının başına `claude-code/` eklenir: `index="claude-code/haiku"`, `chat="claude-code/opus"`.

## Sık takılınan yerler

- README önerisi: `index=` için temel bir model yeterli (ağacın yapısı LLM'siz çıkarılıyor), `chat=` için gücünün yettiği en iyi model.
- `index=` verilmezse indeksleme `gpt-6-luna` kullanır ve `OPENAI_API_KEY` ister.
- Agent araçları varsayılan olarak yalnız okur; belge silmeye izin vermek için `include_management=True` gerekir.

## Bağlantılar

- Repo: https://github.com/VectifyAI/PageIndex
- Site: https://pageindex.ai
- Cloud belgeleri: https://docs.pageindex.ai/
- Örnek belgeler ve ağaçlar: https://github.com/VectifyAI/PageIndex/tree/main/examples
- Sürümler: https://github.com/VectifyAI/PageIndex/releases (son sürüm v0.8.11, 11 Aralık 2026)
- Issues: https://github.com/VectifyAI/PageIndex/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-14-10 videosu için hazırlandı: https://www.youtube.com/shorts/YrwOyRPHJ_0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
