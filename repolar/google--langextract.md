---
repo: google/langextract
url: https://github.com/google/langextract
lisans: Apache-2.0
surum: v1.7.3 (2026-12-22)
readme_tarihi: 2026-10-14
dogrulama: denenmedi
bolum: 2026-W53-2
ozet: Uzun metinlerden istediğin bilgileri dil modeliyle çıkaran ve her bilginin metindeki yerini gösteren Python kütüphanesi.
---

# LangExtract — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

LangExtract, düz metinden düzenli veri çıkaran bir Python kütüphanesi. Ne aradığını bir prompt ve birkaç örnekle anlatıyorsun; seçtiğin dil modeli metni tarıyor. Bulduğu her bilgiyi metindeki tam yerine bağlıyor, sonuçları renkli işaretlenmiş etkileşimli bir HTML sayfasında gösteriyor. Uzun belgeleri parçalara bölüp paralel işliyor. Gemini, OpenAI ve Ollama ile yerel modelleri destekliyor. Lisansı Apache-2.0.

## Gereksinimler

- Python ve `pip`.
- Bulut modeli için API anahtarı (Gemini anahtarı AI Studio'dan). Ollama ile yerel modelde anahtar gerekmiyor.

## Kurulum

```bash
pip install langextract
```

Ayrı bir sanal ortamda kurmak istersen:

```bash
python -m venv langextract_env
source langextract_env/bin/activate  # On Windows: langextract_env\Scripts\activate
pip install langextract
```

Bulut modeli kullanacaksan anahtarı ortam değişkeni olarak ver:

```bash
export LANGEXTRACT_API_KEY="<API_ANAHTARI>"
```

## İlk çalıştırma

README'nin örneği: bir cümleden karakterleri, duyguları ve ilişkileri çıkarmak.

1. Görevi ve örneği tanımla:

```python
import langextract as lx
import textwrap

# 1. Define the prompt and extraction rules
prompt = textwrap.dedent("""\
    Extract characters, emotions, and relationships in order of appearance.
    Use exact text for extractions. Do not paraphrase or overlap entities.
    Provide meaningful attributes for each entity to add context.""")

# 2. Provide a high-quality example to guide the model
examples = [
    lx.data.ExampleData(
        text="ROMEO. But soft! What light through yonder window breaks? It is the east, and Juliet is the sun.",
        extractions=[
            lx.data.Extraction(
                extraction_class="character",
                extraction_text="ROMEO",
                attributes={"emotional_state": "wonder"}
            ),
            lx.data.Extraction(
                extraction_class="emotion",
                extraction_text="But soft!",
                attributes={"feeling": "gentle awe"}
            ),
            lx.data.Extraction(
                extraction_class="relationship",
                extraction_text="Juliet is the sun",
                attributes={"type": "metaphor"}
            ),
        ]
    )
]
```

2. Çalıştır:

```python
# The input text to be processed
input_text = "Lady Juliet gazed longingly at the stars, her heart aching for Romeo"

# Run the extraction
result = lx.extract(
    text_or_documents=input_text,
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-3.5-flash",
)
```

3. Sonucu kaydet ve HTML sayfasını üret:

```python
# Save the results to a JSONL file
lx.io.save_annotated_documents([result], output_name="extraction_results.jsonl", output_dir=".")

# Generate the visualization from the file
html_content = lx.visualize("extraction_results.jsonl")
with open("visualization.html", "w", encoding="utf-8") as f:
    if hasattr(html_content, 'data'):
        f.write(html_content.data)  # For Jupyter/Colab
    else:
        f.write(html_content)
```

Kurmadan denemek için tarayıcıda açılan bir demo var: https://google-langextract.hf.space/

## Sık takılınan yerler

- `Prompt alignment` uyarısı, örnekteki `extraction_text` değerleri örnek metinle birebir aynı değilse ya da sırası farklıysa çıkar.
- Model bazen bilgiyi senin metninden değil, verdiğin örnekten alabilir. Böyle sonuçlarda `char_interval` boş olur; README bunları süzmek için şu satırı veriyor: `[e for e in result.extractions if e.char_interval]`.
- Büyük işlerde hız sınırına takılmamak için README ücretli Gemini katmanını öneriyor.

## Bağlantılar

- Repo: https://github.com/google/langextract
- PyPI: https://pypi.org/project/langextract/
- Demo: https://google-langextract.hf.space/
- Uzun metin örneği: https://github.com/google/langextract/blob/main/docs/examples/longer_text_example.md

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-2 bölümü](../bolumler/2026-W53-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Yn4V899kyTY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
