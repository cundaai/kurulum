---
repo: BitterSecurity/Decepticon
url: https://github.com/BitterSecurity/Decepticon
lisans: Apache-2.0
surum: v2.2.2 (2026-10-28)
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: 2026-W50-2
ozet: Yetkili kırmızı takım çalışmalarında (izinli sızma testi) uzman agent'larla çalışan, Docker üzerinde yerelde kurulan açık kaynak otonom güvenlik agent'ı.
---

# Decepticon — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

> **Uyarı: yalnız izinli olduğun sistemlerde kullan.** README'nin kendi uyarısı da bu: sistem sahibinin açık ve yazılı izni olmadan hiçbir sistemde ya da ağda kullanılmamalı; izinsiz erişim suçtur ve sorumluluk kullananındır. Bu belge yalnız kurulumu anlatır.

## Ne işe yarar

Decepticon, yetkili kırmızı takım (red team) çalışmaları için yazılmış otonom bir agent'tır. README'ye göre her çalışma operatörün onayladığı hedef ve kurallarla (RoE) başlar; işi kill chain aşamalarına göre ayrılmış 16 uzman agent yürütür. Komutlar ayrı bir ağdaki Kali Linux sandbox'ında çalışır, bulgular Neo4j bilgi grafiğinde tutulur. Bir de savunma tarafı var: Blue kipi ve yerel savunma izleme (Blue Cell). Ekip projeyi Rust'a taşıyor ve Windows, Linux, macOS için masaüstü uygulaması hazırlıyor; şimdilik terminal CLI ile kullanılıyor. Lisansı Apache-2.0.

## Gereksinimler

- Docker ve Docker Compose v2.
- macOS (Apple Silicon ve Intel), Linux (amd64, arm64) ya da Windows (amd64, arm64); Windows'ta PowerShell ile doğrudan ya da WSL2 (Ubuntu / Kali) içinde.
- Bir model sağlayıcısı. README'deki sağlayıcılar: Anthropic, OpenAI, Google Gemini, MiniMax, DeepSeek, xAI, Mistral, OpenRouter, Nvidia NIM ve yerelde çalışan Ollama. Ücretsiz yol Ollama ile yerel model; öbürleri ücretli API anahtarı (`<API_ANAHTARI>`) ister. Ücretli abonelikle oturum açma (Claude Max/Pro/Team, ChatGPT Pro/Plus/Team, Gemini Advanced, Copilot Pro, SuperGrok, Perplexity Pro) de destekleniyor.
- Hedef için sistem sahibinin yazılı izni.

## Kurulum

README'deki komutlar güncel açık kaynak sürümünü kurar. Başlatıcı servisleri senin makinende Docker Compose ile ayağa kaldırır ve terminal CLI'ı açar.

macOS / Linux / WSL2:

```bash
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # Interactive setup wizard (provider, API key, model profile)
decepticon           # Start the core stack and drop into the terminal CLI
```

Windows (PowerShell, doğrudan):

```powershell
irm https://decepticon.red/install.ps1 | iex
decepticon onboard
decepticon
```

`decepticon onboard` sihirbazı model sağlayıcısını, API anahtarını ve model profilini sorar. Profiller: `eco` (varsayılan), `max` (her agent en üst katmanda) ve `test` (her agent en alt katmanda; geliştirme ve CI için).

Kendi ürününü üzerine kurmak istersen SDK olarak PyPI'dan (README):

```bash
pip install decepticon              # core SDK
pip install "decepticon[neo4j]"     # + the knowledge-graph attack-chain tools
```

SDK yalnız istemcidir; agent'ları çalıştırmak için yukarıdaki Docker servisleri (ya da kendi eşdeğerlerin) yine gerekir. Ayrıntı: docs/library-usage.md.

## İlk çalıştırma

1. `decepticon onboard` ile sağlayıcını ve profilini seç.
2. `decepticon` ile çekirdek servisleri başlat; README'ye göre varsayılan başlatma LiteLLM, PostgreSQL, Neo4j, Skillogy, LangGraph ve sandbox servislerini açar ve seni terminal CLI'a bırakır. Uzman iş yükleri (BloodHound CE, Sliver C2, REA/Ghidra) yalnız gerektiğinde açılır.
3. CLI içinde `/` yazıp komutlara göz at; yukarı/aşağı ile seç, Enter ile çalıştır. Başlangıç için: `/help` (komutlar), `/model` ve `/status` (model seçimi, bağlantılar), `/mode red` ya da `/mode blue` (Red ya da Blue inceleme kipi), `/plan` (isteğe bağlı planlama kipi), `/sessions` ve `/resume` (kayıtlı konuşmalar), `/quit` (sohbetten çıkar; servisler çalışmaya devam eder).

İlk çalışmanın (engagement) hedef ve kural tanımı adım adım README'de değil, Getting Started belgesinde: docs/getting-started.md. Hedef olarak yalnız izinli olduğun bir sistemi ya da kendi test ortamını kullan.

Claude Code ya da Codex'ten kullanmak için, Decepticon'u başlattıktan sonra MCP sunucusunu kaydet (README):

```bash
claude mcp add --scope user decepticon -- decepticon mcp serve
codex mcp add decepticon -- decepticon mcp serve
```

Hangi agent kuruluysa onun komutunu kullan, sonra `decepticon skill install` ile iki agent'a operatör rehberini ekle.

## Sık takılınan yerler

- README'deki CLI kısayolları `main` dalını anlatıyor, henüz yayımlanmamış değişiklikler de içinde; kaynakta birleşen bir değişiklik kurulu imajları güncellemez. Sürüm geçmişi ve güncelleme davranışı: CHAGELOG.md, docs/cli-experience.md.
- `/new` yeni bir çalışma açmaz ve hedef yetkisini değiştirmez; aynı çalışmada yeni bir konuşma başlatır (README).

## Bağlantılar

- Repo: https://github.com/BitterSecurity/Decepticon
- Site: https://decepticon.red · Belgeler: https://docs.decepticon.red
- Başlangıç: https://github.com/BitterSecurity/Decepticon/blob/main/docs/getting-started.md · Tam kurulum: https://github.com/BitterSecurity/Decepticon/blob/main/docs/setup-guide.md
- CLI başvurusu: https://github.com/BitterSecurity/Decepticon/blob/main/docs/cli-reference.md · Modeller: https://github.com/BitterSecurity/Decepticon/blob/main/docs/models.md
- Sürümler: https://github.com/BitterSecurity/Decepticon/releases (son sürüm v2.2.2, 28 Ekim 2026)
- Issues: https://github.com/BitterSecurity/Decepticon/issues · Discord: https://discord.gg/TZUYsZgrRG
- Video: Haftanın Popüler Repoları, 7–9 Aralık 2026 Çarşamba bölümü (listenin 2. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-2 bölümü](../bolumler/2026-W50-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=67TdTcGYh8s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
