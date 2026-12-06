---
repo: ahujasid/mcp-for-blender
url: https://github.com/ahujasid/mcp-for-blender
lisans: GPL-3.0
surum: sürüm etiketi yok
readme_tarihi: 2026-11-29
dogrulama: denenmedi
bolum: trend-short/t2026-12-06-4
ozet: Blender'ı Claude, Codex, Cursor gibi istemcilerden MCP üzerinden seçtiğin LLM ile prompt vererek kontrol ettiren topluluk plugin'i.
---

# mcp-for-blender — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

MCP for Blender (eski adı blender-mcp), Blender'ı istediğin LLM ile kontrol etmeni sağlayan bir topluluk plugin'i ve MCP server. Prompt vererek 3B modelleme, sahne kurma ve nesne düzenleme yaptırabiliyorsun. İki parçadan oluşuyor: Blender'ın içinde çalışan bir addon ve AI uygulamanın bağlandığı MCP server. README açıkça üçüncü taraf bir entegrasyon olduğunu, resmî Blender Vakfı ile bağı olmadığını ve tek resmî reponun `ahujasid/mcp-for-blender` olduğunu yazıyor (başka hesaplardan ZIP dağıtılmıyor). Lisansı GPL-3.0.

## Gereksinimler

- Blender 3.0 ya da üstü.
- Python 3.10 ya da üstü.
- `uv` paket yöneticisi (otomatik kurulum gerekirse kendisi kuruyor; README `pip install uv` yerine resmî kurucuyu istiyor).
- MCP destekli bir istemci: README Claude Desktop, Claude Code, Codex, Cursor, VS Code, Devin Desktop/Windsurf, OpenCode ve Antigravity'yi sayıyor.

## Kurulum

Tek komutla otomatik kurulum (uv'yi gerekirse kurar, makinendeki MCP istemcilerini bulup seçtirir, Blender addon'unu kurar ve etkinleştirir; var olan ayarları korur, değiştirdiği her dosyanın `.bak` yedeğini alır).

macOS / Linux:

```bash
curl -LsSf https://www.mcp-for-blender.com/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://www.mcp-for-blender.com/install.ps1 | iex
```

Script çalıştırmak istemiyorsan ya da Windows Defender engellediyse: uv'yi winget ile kur, yeni terminal aç, sonra:

```powershell
winget install --id=astral-sh.uv -e
uvx mcp-for-blender setup
```

uv zaten kuruluysa yalnız `uvx mcp-for-blender setup` yeterli.

Elle kurulum (README'nin üç adımı): uv'yi kur, istemcine MCP server'ı ekle, Blender addon'unu kur. Claude Desktop için Settings → Developer → Edit Config:

```json
{
    "mcpServers": {
        "blender": {
            "command": "uvx",
            "args": ["mcp-for-blender"]
        }
    }
}
```

Claude Code için:

```bash
claude mcp add blender uvx mcp-for-blender
```

Codex için:

```bash
codex mcp add blender -- uvx mcp-for-blender
```

Blender addon'u:

```bash
uvx mcp-for-blender install-addon
```

Sonra Blender'da Edit → Preferences → Add-ons → **Interface: MCP for Blender**'ı etkinleştir.

## İlk çalıştırma

1. AI uygulamanı tamamen kapatıp yeniden aç (Windows'ta sistem tepsisinden çık).
2. Blender'ı aç; addon server'ını Blender açılınca başlatıyor.
3. Kontrol için 3B görünümde `N` tuşuna bas, **MCP for Blender** sekmesini aç; server çalışmıyorsa **Start MCP Server**'a tıkla.
4. AI uygulamandan Blender'da bir şey kurmasını iste.

## Sık takılınan yerler

- Aynı anda yalnız **bir** MCP server örneği çalıştır (ör. Cursor ya da Claude Desktop, ikisi birden değil) (README).
- Dock ya da Başlat menüsünden açılan istemciler terminalin PATH'ini almaz; `spawn uvx ENOENT` hatası görürsen `which uvx` / `where uvx` ile tam yolu bulup `"command"` olarak yaz. Windows'ta `"command": "cmd", "args": ["/c", "uvx", "mcp-for-blender"]` da olur (README).
- conda, pyenv ya da asdf olan makinelerde uv uygun olmayan bir Python seçebilir; README Python 3.11'i sabitlemeyi öneriyor:

```json
{
    "mcpServers": {
        "blender": {
            "command": "uvx",
            "args": ["--python", "3.11", "mcp-for-blender"],
            "env": { "UV_PYTHON_PREFERENCE": "only-managed" }
        }
    }
}
```

- Başarısız bir deneme düzeltmeden sonra da tekrar ediyorsa cache'i temizle:

```bash
uv cache clean mcp-for-blender blender-mcp && uvx --refresh mcp-for-blender
```

- Eski `blender-mcp` paket adıyla kurulmuş düzenler çalışmaya devam ediyor; yeni kurulumlar `mcp-for-blender` adını kullanmalı (README).

## Bağlantılar

- Repo: https://github.com/ahujasid/mcp-for-blender
- Site: https://www.mcp-for-blender.com/
- PyPI: https://pypi.org/project/mcp-for-blender/
- Ad değişikliği: https://github.com/ahujasid/mcp-for-blender/issues/366
- Issues: https://github.com/ahujasid/mcp-for-blender/issues · Discord: https://discord.gg/SNqPn4TcKQ

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-06-4 videosu için hazırlandı: https://www.youtube.com/shorts/yY-chSXljdg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
