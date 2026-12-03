---
repo: agentscope-ai/agentscope
url: https://github.com/agentscope-ai/agentscope
lisans: Apache-2.0
surum: v2.0.12 (2026-11-16)
readme_tarihi: 2026-11-13
dogrulama: denenmedi
bolum: 2026-W49-2
ozet: AI agent'ları yazmak ve hazır web arayüzlü, çok kullanıcılı bir agent servisi olarak çalıştırmak için Python agent framework'ü.
---

# agentscope — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

AgentScope 2.0, README'nin tanımıyla üretime hazır, kullanımı kolay bir agent framework'ü. Yaklaşımı, modelleri katı prompt'lar ve kalıplaşmış akışlarla sınırlamak yerine modellerin akıl yürütme ve tool kullanma yeteneğinden yararlanmak. Son eklenenlerden bazıları: lider agent'ın üye agent'lara iş dağıttığı TeamPipeline, çok adımlı işleri standart iş prosedürü (SOP) olarak çalıştırma, her yanıt için uygun modeli seçen model yönlendirme, gerçek zamanlı sesli agent'lar ve ses klonlama.

Framework'ün yanında hazır bir **agent servisi** de geliyor: FastAPI backend ve hazır Web UI (`examples/web_ui`) ile agent'larını çok kullanıcılı, çok oturumlu bir uygulamaya çevirir. İçinde agent takımları ve görev planlama, Feishu (Lark) ve Discord gibi mesajlaşma kanallarına bağlantı, RAG servisi, MCP ve skill hub'ı, model ve skill paylaşımı, SQL/NoSQL kalıcılık ve zamanlanmış görevler var. Lisansı Apache-2.0.

## Gereksinimler

- Python 3.11 ya da üstü (README).
- README'deki komutlar `uv` kullanıyor.
- Agent servisi ve Web UI örneği için: git, Python ve `pnpm` (Web UI'yi başlatmak için).
- Agent'ların konuşacağı bir model sağlayıcısı (DashScope, OpenAI, Gemini, MiniMax vb.). README sağlayıcı anahtarının nasıl verileceğini bu bölümlerde anlatmıyor; ayrıntı belgelerde.

## Kurulum

PyPI'dan:

```bash
uv pip install agentscope
```

Ya da kaynaktan, düzenlenebilir kipte:

```bash
# Pull the source code from GitHub
git clone -b main https://github.com/agentscope-ai/agentscope.git

# Install the package in editable mode
cd agentscope

uv pip install -e .
```

## İlk çalıştırma

README'nin hazır örneği agent servisi ve Web UI. Önce backend'i başlat:

```bash
git clone -b main https://github.com/agentscope-ai/agentscope.git
cd agentscope/examples/agent_service

# start the agent service backend
python main.py
```

Sonra ikinci bir terminalde Web UI'yi başlat:

```bash
cd agentscope/examples/web_ui

# start the webui
pnpm install
pnpm dev
```

Arayüz açıldığında agent takımlarını, görev planlamayı ve arka plana alınan uzun süreli tool çağrılarını deneyebilirsin. README Web UI'nin hangi adreste açıldığını ve model anahtarının nerede ayarlandığını yazmıyor; bunlar için `pnpm dev` çıktısına ve agent servisi belgesine (https://docs.agentscope.io/latest/en/deploy/agent-service) bak. Kendi kodunla agent yazmak için de belgelerdeki örneklerden başla.

## Bağlantılar

- Repo: https://github.com/agentscope-ai/agentscope
- Belgeler: https://docs.agentscope.io/
- Agent servisi: https://docs.agentscope.io/latest/en/deploy/agent-service
- Agent takımı: https://docs.agentscope.io/latest/en/deploy/agent-team
- Sürümler: https://github.com/agentscope-ai/agentscope/releases (son sürüm v2.0.12, 16 Kasım 2026)
- Issues: https://github.com/agentscope-ai/agentscope/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 2 Aralık 2026 Çarşamba bölümü (listenin 3. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-2 bölümü](../bolumler/2026-W49-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=tqC0qDgWUKs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
