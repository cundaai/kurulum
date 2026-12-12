---
repo: apify/apify-mcp-server
url: https://github.com/apify/apify-mcp-server
lisans: MIT
surum: v0.24.0 (2026-12-10)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-11-9
ozet: Yapay zekâ agent'ını Apify'ın hazır web veri toplama araçlarına bağlayan MCP sunucusu.
---

# Apify MCP Server — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Apify MCP Server, yapay zekâ agent'ını Apify Store'daki binlerce hazır araca (Actor) bağlar: web sayfası okuma, arama sonuçları, Google Haritalar, e-ticaret ve sosyal medya verisi. İsteğini düz cümleyle yazarsın; agent uygun aracı arar, girdisini ve ücretini kontrol eder, çalıştırır ve sonucu okur. Her site için ayrı MCP sunucusu kurman gerekmez. Sunucunun lisansı MIT; araçlar Apify platformunda çalışır.

## Gereksinimler

- MCP destekleyen bir araç: Claude Code, ChatGPT, Cursor, VS Code, Codex ve başkaları.
- Apify hesabı. Sunucuya bağlanmak ücretsiz; araç çalıştırmaları her aracın kendi ücretiyle Apify hesabından düşer. Ücretsiz planda aylık sınırlı bir kullanım hakkı var.
- Yalnız yerel sunucu için Node.js 22 ya da üstü.

## Kurulum

En kolay yol: https://mcp.apify.com adresindeki yapılandırıcıda aracını seç, verdiği ayarı ya da komutu kopyala.

Claude Code:

```bash
claude mcp add apify "https://mcp.apify.com" -t http
```

Cursor (Apify CLI kuruluysa; aynı komut `claude-code`, `vscode`, `codex`, `kiro` ve `antigravity` için de var):

```bash
apify mcp install cursor
```

VS Code ve GitHub Copilot için MCP ayarı:

```json
{
  "servers": {
    "apify": {
      "type": "http",
      "url": "https://mcp.apify.com"
    }
  }
}
```

OAuth desteklemeyen araçlarda `Authorization: Bearer <APIFY_TOKEN>` başlığı kullanılır; token'ı parola gibi sakla.

## İlk çalıştırma

İlk kullanımda açılan tarayıcı penceresinde Apify'da oturum aç. Sonra agent'ına düz cümleyle sor; README'nin örneği:

```text
Find dentists in Austin, Texas on Google Maps with their phone numbers, websites, and ratings.
```

Ücreti sınırlamak için agent'ına `maxTotalChargeUsd` ya da `maxItems` sınırı koymasını söyle.

## Sık takılınan yerler

- Yerel sunucu açılmıyorsa Node.js sürümüne bak (22 ve üstü).
- Oturum hatasında yeniden bağlan ya da token kullan; yerel sunucuda `APIFY_TOKEN` yalnız terminalde değil, aracın MCP ayarında da olmalı.
- Kullanım verisi varsayılan olarak gönderilir; kapatmak için adres:

```text
https://mcp.apify.com?telemetry-enabled=false
```

- Kişisel veri toplarken sitenin kullanım koşullarına ve KVKK'ya uymak senin sorumluluğun.

## Bağlantılar

- Repo: https://github.com/apify/apify-mcp-server
- Yapılandırıcı: https://mcp.apify.com · Belgeler: https://docs.apify.com/mcp
- Ücretler: https://apify.com/pricing
- Issues: https://github.com/apify/apify-mcp-server/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-11-9 videosu için hazırlandı: https://www.youtube.com/shorts/tSMZSgH6pIY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
