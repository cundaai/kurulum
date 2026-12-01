---
repo: tobi/qmd
url: https://github.com/tobi/qmd
lisans: MIT
surum: v2.9.0 (2026-11-18)
readme_tarihi: 2026-11-18
dogrulama: denenmedi
bolum: 2026-W48
ozet: Markdown notlarını, toplantı dökümlerini ve belgeleri anahtar kelime, anlam ve LLM sıralamasıyla tamamen bilgisayarında arayan, agent'lar için MCP sunucusu da sunan CLI arama motoru.
---

# qmd — kurulum ve ilk örnek

> **Bu belge, README'nin 18 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

QMD (Query Markup Documents), hatırlaman gereken her şey için bilgisayarında çalışan bir arama motoru. Markdown notlarını, toplantı dökümlerini, belgeleri ve bilgi tabanlarını indeksler; anahtar kelimeyle ya da doğal dille ararsın. Agent akışları için tasarlandı.

Üç aramayı birleştirir: BM25 tam metin arama, vektörle anlamsal arama ve LLM ile yeniden sıralama (re-ranking). Hepsi `node-llama-cpp` ve GGUF modelleriyle yerelde çalışır. Üç arama komutu var: `qmd search` (hızlı anahtar kelime), `qmd vsearch` (anlamsal), `qmd query` (karma + yeniden sıralama, en iyi sonuç). Koleksiyonlara "context" açıklaması eklemek, README'ye göre QMD'nin asıl özelliği: LLM'lerin hangi belgeyi seçeceğine daha iyi karar vermesini sağlar.

Agent'lar için `--json` ve `--files` çıktıları, Claude Desktop ve Claude Code gibi istemcilere bağlanan bir MCP sunucusu (stdio ya da HTTP) ve kendi uygulamana gömmek için bir SDK sunar. Lisansı MIT.

## Gereksinimler

- Node.js 22 ya da üstü, ya da Bun 1.0.0 ya da üstü.
- macOS'ta eklenti desteği için Homebrew SQLite:

```sh
brew install sqlite
```

- Disk ve indirme: ilk kullanımda HuggingFace'ten üç GGUF modeli kendiliğinden iner ve `~/.cache/qmd/models/` altında saklanır: `embeddinggemma-300M-Q8_0` (vektör, ~300 MB), `qwen3-reranker-0.6b-q8_0` (yeniden sıralama, ~640 MB), `qmd-query-expansion-1.7B-q4_k_m` (sorgu genişletme, ~1,1 GB).
- Bulut API anahtarı gerekmez. İstersen yerel model yerine OpenAI uyumlu bir embedding sunucusu da kullanılabilir (README'nin "Remote Embeddings" bölümü).

## Kurulum

Global kurulum (Node ya da Bun):

```sh
npm install -g @tobilu/qmd
# or
bun install -g @tobilu/qmd
```

Kurmadan doğrudan çalıştırmak için `npx @tobilu/qmd ...` ya da `bunx @tobilu/qmd ...`.

Kaynaktan, geliştirme için:

```sh
git clone https://github.com/tobi/qmd
cd qmd
bun install
bun link
```

README'ye göre Linux'ta Bun'ın llama backend'inin istediği C++ runtime'ı `nix develop` sağlar.

Claude Code'a plugin olarak eklemek için (README'nin önerdiği yol):

```bash
claude plugin marketplace add tobi/qmd
claude plugin install qmd@qmd
```

Claude Desktop'ta ya da Claude Code'da elle MCP ayarı istersen `~/Library/Application Support/Claude/claude_desktop_config.json` (Claude Desktop) ya da `~/.claude/settings.json` (Claude Code) dosyasına şunu ekle:

```json
{
  "mcpServers": {
    "qmd": {
      "command": "qmd",
      "args": ["mcp"]
    }
  }
}
```

## İlk çalıştırma

README'nin Quick Start akışı. Önce notlarının, belgelerinin ve toplantı dökümlerinin klasörlerini koleksiyon olarak ekle (klasör yollarını kendine göre değiştir):

```sh
qmd collection add ~/notes --name notes
qmd collection add ~/Documents/meetings --name meetings
qmd collection add ~/work/docs --name docs
```

Her koleksiyona, aramada sonuçla birlikte dönecek bir açıklama (context) ekle:

```sh
qmd context add qmd://notes "Personal notes and ideas"
qmd context add qmd://meetings "Meeting transcripts and notes"
qmd context add qmd://docs "Work documentation"
```

Anlamsal arama için embedding'leri üret (ilk çalıştırmada modeller iner):

```sh
qmd embed
```

Ara:

```sh
qmd search "project timeline"           # Fast keyword search
qmd vsearch "how to deploy"             # Semantic search
qmd query "quarterly planning process"  # Hybrid + reranking (best quality)
```

Bir belgeyi yolu ya da arama sonucundaki docid ile getir:

```sh
qmd get "meetings/2024-01-15.md"
qmd get "#abc123"
```

Agent'a yapılandırılmış sonuç vermek için:

```sh
qmd search "authentication" --json -n 10
qmd query "error handling" --all --files --min-score 0.4
```

İndeksin durumunu görmek ve kurulumu denetlemek için `qmd status` ve `qmd doctor` (runtime, sqlite-vec, embedding parmak izleri ve GPU kontrolü). Birden çok istemcinin modelleri yeniden yüklemeden paylaşacağı uzun ömürlü bir MCP sunucusu için `qmd mcp --http` (varsayılan `localhost:8181`), arka planda `qmd mcp --http --daemon`, durdurmak için `qmd mcp stop`.

## Sık takılınan yerler

- Embedding modelini değiştirince (örneğin Çince, Japonca, Korece gibi diller için `QMD_EMBED_MODEL` ile Qwen3-Embedding'e geçince) bütün koleksiyonları `qmd embed -f` ile yeniden indekslemen gerekir; vektörler modeller arasında uyumlu değil (README). Varsayılan `embeddinggemma` İngilizce için ayarlı.
- Bir repoyla gelen `.qmd/index.yml` dosyasındaki `update` komutları, proje dışını gösteren koleksiyon yolları ve varsayılan dışı modeller kendiliğinden kullanılmaz: terminalde onay ister, agent, CI ve MCP gibi terminalsiz ortamlarda atlanır. Onay için `qmd trust` (README'deki güvenlik notu).
- HTTP sunucusunu `--host 0.0.0.0` ile bütün ağa açarsan Host denetimi atlanır ve uç noktaların kimlik doğrulaması yoktur; README dışarıdan erişilen bir sunucunun önüne kendi kimlik doğrulamanı koymanı söylüyor.
- Metadata filtresiyle arama yalnız metadata'sı çıkarılmış belgeleri kapsar; sürüm yükselttikten sonra `qmd update` çalıştır, `qmd status` bekleyen sayıyı gösterir.
- Remote embedding kullanırken `OPENAI_API_KEY` gibi ortam değişkenlerine kendiliğinden düşülmez; anahtar gerekiyorsa `apiKeyEnv` ile değişkenin adını ver (anahtarın kendisini yazma).

## Bağlantılar

- Repo: https://github.com/tobi/qmd
- npm paketi: `@tobilu/qmd`
- README bölümleri: Quick Start, MCP Server (HTTP Transport), SDK / Library Usage, Requirements, Usage (koleksiyon, context, `index.yml`, arama seçenekleri, metadata filtresi), Model Configuration
- Değişiklik günlüğü: CHANGELOG.md
- Sürümler: https://github.com/tobi/qmd/releases (son sürüm v2.9.0, 18 Kasım 2026)
- Issues: https://github.com/tobi/qmd/issues
- Video: Haftanın Popüler Repoları, 23–29 Kasım 2026 bölümü (listenin 9. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W48 bölümü](../bolumler/2026-W48.md) videosu için hazırlandı: https://www.youtube.com/watch?v=qD5hwLwbUyM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
