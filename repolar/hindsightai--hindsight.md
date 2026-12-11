---
repo: hindsightai/hindsight
url: https://github.com/hindsightai/hindsight
lisans: MIT
surum: v1.3.1 (2026-12-02)
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: trend-short/t2026-12-10-5
ozet: Yapay zekâ agent'larına yalnız sohbet geçmişini değil zamanla öğrenmeyi sağlayan, kendi sunucunda çalışan hafıza sistemi.
---

# hindsight — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Hindsight, zamanla öğrenen agent'lar yapmak için bir hafıza sistemi. README'ye göre çoğu agent hafızası sohbet geçmişini hatırlamaya odaklanırken Hindsight agent'ların yalnız hatırlamasını değil öğrenmesini hedefliyor. Üç temel işlem var: retain (bilgiyi sakla), recall (hafızada ara) ve reflect (hafızaya dayanarak yanıt üret). Kendi sunucunda (Docker, pip, Kubernetes) ya da gömülü Python kütüphanesi olarak çalışır; Python, Node.js / TypeScript, Go client'ları, CLI, REST API ve MCP sunucusu vardır; coding agent'lara (Claude Code, Cursor ve diğerleri) eklenebilir. Barındırılan seçenek Hindsight Cloud README'ye göre kullanım başına ücretlendiriliyor ve başlangıç kredisi veriyor. Lisansı MIT.

## Gereksinimler

- Docker (önerilen yol) ya da Python ve pip; Kubernetes için Helm.
- Bir LLM sağlayıcısı: README'ye göre 25'ten fazla sağlayıcı (`openai`, `anthropic`, `gemini`, `ollama`, `lmstudio` ve diğerleri) `HINDSIGHT_API_LLM_PROVIDER` ile seçilir. Mevcut abonelikler de çalışır: `claude-code` (Claude Pro/Max), `openai-codex`, `cursor`, `github-copilot` API anahtarı istemez.
- Depolama: PostgreSQL + pgvector (Docker imajı gömülü veritabanıyla gelir).
- Intel Mac'te pip kurulumu için `hindsight-all-slim` (README'deki platform tablosu).

## Kurulum

**Docker (önerilen)**, README'den; anahtar yerine kendi değerini yaz:

```bash
export OPENAI_API_KEY=<API_ANAHTARI>

docker run -it --pull always --name hindsight --restart unless-stopped -p 8888:8888 -p 9999:9999 \
  -e HINDSIGHT_API_LLM_API_KEY=$OPENAI_API_KEY \
  -v hindsight-data:/home/hindsight/.pg0 \
  images.hindsight.ai/hindsight:latest
```

API http://localhost:8888, arayüz http://localhost:9999 adresinde açılır.

**Docker, harici PostgreSQL ile**:

```bash
export OPENAI_API_KEY=<API_ANAHTARI>
export HINDSIGHT_DB_PASSWORD=<VERITABANI_PAROLASI>
cd docker/docker-compose
docker compose up
```

**pip ile doğrudan kurulum**:

```bash
pip install hindsight-api
export HINDSIGHT_API_LLM_API_KEY=<API_ANAHTARI>

hindsight-api
```

**Kubernetes (Helm)**:

```bash
helm install hindsight oci://images.hindsight.ai/charts/hindsight \
  --set api.llm.provider=openai \
  --set api.llm.apiKey=<API_ANAHTARI> \
  --set postgresql.enabled=true
```

**Sunucusuz, gömülü Python**:

```bash
pip install hindsight-all -U
```

Windows ve internete kapalı kurulumlar dahil bütün seçenekler: https://hindsight.ai/oss/developer/installation

## İlk çalıştırma

1. Sunucu açıkken bir client kur (README'den):

```bash
pip install hindsight-client -U                                  # Python
npm install @vectorize-io/hindsight-client                        # Node.js / TypeScript
go get github.com/vectorize-io/hindsight/hindsight-clients/go     # Go
curl -fsSL https://hindsight.ai/get-cli | bash          # CLI
```

2. README'deki Python örneği: bilgi sakla, ara ve hafızaya dayanarak yanıt üret.

```python
from hindsight_client import Hindsight

client = Hindsight(base_url="http://localhost:8888")

# Retain: Store information
client.retain(bank_id="my-bank", content="Alice works at Google as a software engineer")

# Recall: Search memories
client.recall(bank_id="my-bank", query="What does Alice do?")

# Reflect: Generate disposition-aware response
client.reflect(bank_id="my-bank", query="Tell me about Alice")
```

Node.js / TypeScript, Go, CLI ve REST API başvuruları README'nin "Connect a client" bölümünde. Agent'a ekleme (LLM wrapper, entegrasyonlar, coding agent'lar, MCP) README'nin "Adding Hindsight to Your Agent" bölümünde.

## Sık takılınan yerler

- Intel (x86_64) Mac'te pip ile `hindsight-all` yerine `hindsight-all-slim` kur (README'deki platform tablosu).

## Bağlantılar

- Repo: https://github.com/hindsightai/hindsight
- Belgeler: https://hindsight.ai/oss
- Kurulum rehberi: https://hindsight.ai/oss/developer/installation
- Issues: https://github.com/hindsightai/hindsight/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-10-5 videosu için hazırlandı: https://www.youtube.com/shorts/vP9cQ6sxrEI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
