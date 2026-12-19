---
repo: anthropics/knowledge-work-plugins
url: https://github.com/anthropics/knowledge-work-plugins
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: 2026-W51-3
ozet: Claude'u satış, destek, ürün yönetimi, pazarlama, hukuk, finans ve veri gibi işlerde uzmanlaştıran, Anthropic'in Claude Cowork ve Claude Code için açık kaynak plugin'leri.
---

# knowledge-work-plugins — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bu repo, Anthropic'in kendi plugin'lerini barındırır. Her plugin bir iş rolü için skill'leri, bağlayıcıları (MCP sunucuları), slash komutlarını ve alt agent'ları bir araya getirir; asıl hedef Claude Cowork, ama Claude Code ile de uyumlu. README'de 11 plugin var: productivity (görev, takvim, günlük iş akışı), sales (müşteri araştırması, görüşme hazırlığı, pipeline), customer-support, product-management (spec, yol haritası, araştırma özeti), marketing, legal (sözleşme ve gizlilik sözleşmesi incelemesi), finance (yevmiye kaydı, mutabakat, kapanış), data (SQL, analiz, panolar), enterprise-search, bio-research ve yeni plugin yazmak ya da var olanı şirketine uyarlamak için cowork-plugin-management. Hepsi dosya tabanlı: markdown ve JSON, kod ya da derleme yok. Lisansı Apache-2.0.

## Gereksinimler

- Claude Cowork ya da Claude Code.
- İsteğe bağlı: plugin'in bağlayıcılarında adı geçen araçlarda hesap (örneğin sales için Slack, HubSpot, Notion; data için Snowflake, BigQuery…). Bağlayıcılar olmadan da skill'ler ve komutlar çalışır, ama ilgili araçtan veri çekilemez.

## Kurulum

Cowork'te: plugin'leri https://claude.com/plugins/ adresinden kur.

Claude Code'da, README'deki komutlarla önce marketplace'i ekle, sonra istediğin plugin'i kur (örnekte sales):

```bash
# Add the marketplace first
claude plugin marketplace add anthropics/knowledge-work-plugins

# Then install a specific plugin
claude plugin install sales@knowledge-work-plugins
```

Başka bir plugin için `sales` yerine tablodaki adı yaz (örneğin `product-management`, `data`).

## İlk çalıştırma

README'ye göre kurulan plugin kendiliğinden devreye girer: skill'ler konu açıldığında kendisi çalışır, slash komutları oturumda hazırdır. README'nin örnek komutları `/sales:call-prep` (müşteri görüşmesine hazırlık) ve `/data:write-query` (SQL sorgusu yazma). Örneğin sales plugin'ini kurduktan sonra Claude Code oturumunda `/sales:call-prep` yazıp görüşeceğin firmayı söylersin. README adım adım bir ilk görev örneği vermiyor.

Plugin'i şirketine uyarlamak için README'nin önerileri: `.mcp.json` dosyasında bağlayıcıları kendi araçlarına çevir, skill dosyalarına kendi terimlerini, ekip yapını ve süreçlerini ekle; yeni bir rol için `cowork-plugin-management` plugin'ini kullan. Her plugin'in yapısı:

```
plugin-name/
├── .claude-plugin/plugin.json   # Manifest
├── .mcp.json                    # Tool connections
├── commands/                    # Slash commands you invoke explicitly
└── skills/                      # Domain knowledge Claude draws on automatically
```

## Sık takılınan yerler

- Bu repo yalnız Anthropic'in kendi plugin'lerini içerir; `.claude-plugin/marketplace.json` bütün Claude plugin'lerinin listesi değil. Öbür plugin'ler claude.ai/plugins adresinde (README).
- Bu repoya gönderilen pull request'lere etkin bakılmıyor; kendi plugin'ini yayımlamak için claude.ai/directory/manage adresinden başvurulur (README).

## Bağlantılar

- Repo: https://github.com/anthropics/knowledge-work-plugins
- Plugin dizini: https://claude.com/plugins/ · Kendi plugin'ini gönderme: https://claude.ai/directory/manage
- Claude Cowork: https://claude.com/product/cowork · Claude Code: https://claude.com/product/claude-code
- MCP: https://modelcontextprotocol.io/
- Issues: https://github.com/anthropics/knowledge-work-plugins/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-3 bölümü](../bolumler/2026-W51-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=8n7nA_wZIxs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
