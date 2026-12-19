---
repo: jamwithai/production-agentic-rag-course
url: https://github.com/jamwithai/production-agentic-rag-course
lisans: MIT
surum: week7.0 (2025-11-26)
readme_tarihi: 2026-03-21
dogrulama: denenmedi
bolum: 2026-W51-3
ozet: arXiv makalelerini toplayıp sorulara yanıt veren bir araştırma asistanını haftalık adımlarla kurdurarak üretim düzeyinde agentic RAG öğreten ücretsiz kurs.
---

# production-agentic-rag-course — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Mart 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

"The Mother of AI Project" adlı ücretsiz bir kursun ilk aşaması: adım adım bir araştırma asistanı (arXiv Paper Curator) yaparsın. Sistem arXiv'den akademik makaleleri kendiliğinden çeker, içeriklerini işler ve sorularını RAG (Retrieval-Augmented Generation) ile yanıtlar. Kurs önce anahtar kelime aramasını (BM25) sağlam kurar, sonra vektörlerle karma aramaya (hybrid search) geçer. Yedi hafta:

1. Docker, FastAPI, PostgreSQL, OpenSearch ve Airflow ile altyapı.
2. arXiv'den makale çeken ve ayrıştıran veri hattı.
3. Filtreli BM25 anahtar kelime araması.
4. Parçalama (chunking) ve karma arama.
5. Yerel LLM (Ollama), streaming yanıt ve Gradio arayüzüyle tam RAG hattı.
6. Langfuse ile izleme ve Redis ile önbellek.
7. LangGraph ile agentic RAG ve telefondan erişim için Telegram botu.

Her haftanın bir blog yazısı, bir notebook'u ve bir sürüm etiketi var. Lisansı MIT.

## Gereksinimler

README'den:

- Docker Desktop (Docker Compose ile).
- Python 3.12 ya da üstü.
- UV paket yöneticisi (kurulum: https://docs.astral.sh/uv/getting-started/installation/).
- En az 8 GB RAM ve 20 GB boş disk.
- `.env` dosyasında anahtarlar: 4. haftadan itibaren `JINA_API_KEY` (Jina embedding'lerinin ücretsiz anahtarı), 7. hafta için `TELEGRAM__BOT_TOKEN`, 6. hafta için isteğe bağlı `LANGFUSE__PUBLIC_KEY` ve `LANGFUSE__SECRET_KEY`. Değerleri kendi hesaplarından al ve `<API_ANAHTARI>` yerine yaz; bir yerde paylaşma.

README'ye göre yerel geliştirme ücretsiz; isteğe bağlı dış LLM servisleri seçilirse yaklaşık 2–5 dolar tutar.

## Kurulum

README'nin Quick Start adımları:

```bash
# 1. Clone and setup
git clone <repository-url>
cd arxiv-paper-curator

# 2. Configure environment (IMPORTANT!)
cp .env.example .env
# The .env file contains all necessary configuration for OpenSearch, 
# arXiv API, and service connections. Defaults work out of the box.
# You need to add Jina embeddings free api key and langfuse keys (check the blogs)

# 3. Install dependencies
uv sync

# 4. Start all services
docker compose up --build -d

# 5. Verify everything works
curl http://localhost:8000/api/v1/health
```

`<repository-url>` yerine reponun adresini yaz. Dikkat: README klasör adını `arxiv-paper-curator` olarak veriyor; repoyu bugünkü adıyla klonlarsan klasörün adı `production-agentic-rag-course` olur, `cd` komutunu ona göre yaz.

Belirli bir haftanın kodunu almak için (README'den; `<WEEK_TAG>` yerine `week1.0`, `week2.0` gibi):

```bash
# Clone a specific week's code
git clone --branch <WEEK_TAG> https://github.com/jamwithai/arxiv-paper-curator
cd arxiv-paper-curator
uv sync
docker compose down -v
docker compose up --build -d

# Replace <WEEK_TAG> with: week1.0, week2.0, etc.
```

README Makefile'ı da öneriyor: `make help` bütün komutları listeler; `make start` servisleri başlatır, `make health` sağlıklarını denetler, `make stop` durdurur.

## İlk çalıştırma

1. Servisler ayağa kalkınca adresler (README'deki tablo): API belgeleri http://localhost:8000/docs, Gradio sohbet arayüzü http://localhost:7861, Langfuse http://localhost:3000, Airflow http://localhost:8080, OpenSearch Dashboards http://localhost:5601. Airflow kullanıcı adı ve parolası `airflow/simple_auth_manager_passwords.json.generated` dosyasında.
2. Kursa 1. haftanın notebook'uyla başla:

```bash
# Launch the Week 1 notebook
uv run jupyter notebook notebooks/week1/week1_setup.ipynb
```

3. 5. haftaya gelince tam RAG hattını ve sohbet arayüzünü dene:

```bash
# Launch the Week 5 notebook
uv run jupyter notebook notebooks/week5/week5_complete_rag_system.ipynb

# Launch Gradio interface
uv run python gradio_launcher.py
# Open http://localhost:7861
```

Diğer haftaların notebook'ları `notebooks/week3/`, `notebooks/week4/`, `notebooks/week6/` ve `notebooks/week7/` altında; 7. haftanınki `notebooks/week7/week7_agentic_rag.ipynb`.

## Sık takılınan yerler

README'nin Troubleshooting bölümünden:

- Servisler başlamıyorsa 2–3 dakika bekle ve `docker compose logs` ile kayıtlara bak; tek bir servis için `docker compose logs [service-name]`.
- Port çakışması varsa 8000, 8080, 5432 ve 9200 portlarını kullanan diğer servisleri durdur.
- Bellek sorunu varsa Docker Desktop'a ayrılan belleği artır.
- Her şeyi sıfırlamak için: `docker compose down --volumes && docker compose up --build -d`
- Daha fazlası için 1. hafta notebook'undaki sorun giderme bölümü.

## Bağlantılar

- Repo: https://github.com/jamwithai/production-agentic-rag-course
- Sürümler (haftalık etiketler): https://github.com/jamwithai/production-agentic-rag-course/releases (son etiket week7.0, 26 Kasım 2025)
- Blog yazıları: https://jamwithai.substack.com/p/the-mother-of-ai-project (giriş) · 7. hafta: https://jamwithai.substack.com/p/agentic-rag-with-langgraph-and-telegram
- Issues: https://github.com/jamwithai/production-agentic-rag-course/issues
- Video: Haftanın Popüler Repoları, 18 Aralık 2026 bölümü (listenin 5. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-3 bölümü](../bolumler/2026-W51-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=8n7nA_wZIxs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
