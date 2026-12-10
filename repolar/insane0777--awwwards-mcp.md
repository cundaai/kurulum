---
repo: INSANE0777/Awwwards-mcp
url: https://github.com/INSANE0777/Awwwards-mcp
lisans: MIT
surum: v1.23.0 (2026-12-05)
readme_tarihi: 2026-12-07
dogrulama: denenmedi
bolum: trend-short/t2026-12-09-2
ozet: Coding agent'larına Awwwards'taki ödüllü sitelerden gerçek ekran görüntüleri, renk paleti ve teknoloji bilgisi getiren, bir sayfayı bölüm bölüm yeniden kurmaya yardım eden açık kaynak MCP sunucusu.
---

# Awwwards MCP — kurulum ve ilk örnek

> **Bu belge, README'nin 7 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

awwwards-mcp, Claude Code, Codex, Cursor, OpenCode gibi MCP destekleyen coding agent'lara Awwwards'taki ödüllü sitelerden tasarım örneği getirir. Agent düz cümleyle arar ("dark 3D portfolio sites" gibi), gerçek ekran görüntülerini görür ve bir sitenin "design DNA"sını çıkarır: renk paleti, teknoloji, tasarım öğeleri, ödül geçmişi. README'ye göre herhangi bir bağlantıyı da inceleyebilir: sayfanın bölümlerini ve kaydırma/hover hareketlerini çıkarır, sayfayı bölüm bölüm yeniden kurar ve sonucu çalışır bir Vite, Astro ya da Next.js projesine çevirir; `verify_build` ile yapılanı asıl sayfayla karşılaştırır. API anahtarı ve hesap gerekmez, sunucu yerelde çalışır. Lisansı MIT.

## Gereksinimler

- Node.js 22.13 ve üstü (`node -v`).
- MCP destekleyen bir agent (Claude Code, Codex CLI, OpenCode, Cursor, Claude Desktop, Gemini CLI…).
- Tarayıcı gerektiren araçlar (`capture_live_site`, `record_site_motion`, `verify_build` vb.) için Playwright, Chromium ve ffmpeg-static ayrıca kurulur (aşağıda).

## Kurulum

Claude Code (temel araçlar, tarayıcısız yol):

```bash
claude mcp add awwwards -- npx -y awwwards-mcp
```

Codex CLI:

```bash
codex mcp add awwwards -- npx -y awwwards-mcp
```

Ortak `mcpServers` biçimini okuyan istemciler (Claude Desktop, Cursor, Windsurf, Gemini CLI…):

```json
{
  "mcpServers": {
    "awwwards": { "command": "npx", "args": ["-y", "awwwards-mcp"] }
  }
}
```

Tarayıcılı araçlar için genel kurulum (README "Browser-enabled install"):

```bash
npm install -g awwwards-mcp playwright ffmpeg-static
npm exec --global -- playwright install chromium
```

Sonra istemciyi `npx` yerine kurulu komuta yönlendir:

```bash
claude mcp remove awwwards
claude mcp add awwwards -- awwwards-mcp
```

## İlk çalıştırma

1. Agent'ı (ya da MCP sunucusunu) yeniden başlat; istemci yeni komutu ancak yeniden başlayınca alır.
2. Agent'tan düz cümleyle arama iste, örneğin "dark 3D portfolio sites" ya da "soft pastel e-commerce".
3. Tarayıcılı kurulumu denetlemek için README agent'a bir tarayıcı aracı çalıştırmayı öneriyor, örneğin `analyze_page_structure` aracını `https://example.com` üzerinde.

## Sık takılınan yerler

- `npx -y awwwards-mcp` yolu Playwright içermez; tarayıcı araçları çalışmak yerine kurulum ipucu döndürür. Bunlar için genel kurulumu yap.
- Yerel destek raporu: `npx awwwards-mcp triage` (hiçbir şey yüklenmez).
- `verify_build` yapıyı ve hareketi puanlar, görsel benzerliği puanlamaz (README "Limitations").
- README'ye göre araç kişisel tasarım ilhamı içindir; Awwwards'ın ekran görüntüleri ve içeriği Awwwards'a ve sahiplerine aittir, toplu kazıma ya da yeniden yayın yapma. Ticari kullanımda awwwards.com koşullarına kendin bak.

## Bağlantılar

- Repo: https://github.com/INSANE0777/Awwwards-mcp
- npm: https://www.npmjs.com/package/awwwards-mcp
- Site: https://awwwards-mcp.vercel.app
- Issues: https://github.com/INSANE0777/Awwwards-mcp/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-09-2 videosu için hazırlandı: https://www.youtube.com/shorts/jeil0RhKmCQ. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
