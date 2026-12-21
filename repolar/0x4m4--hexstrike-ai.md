---
repo: 0x4m4/hexstrike-ai
url: https://github.com/0x4m4/hexstrike-ai
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-08-03
dogrulama: denenmedi
bolum: trend-short/t2026-12-20-7
ozet: Claude, GPT ya da Copilot gibi AI agent'larının 150'den fazla siber güvenlik aracını izinli sızma testleri ve güvenlik araştırması için kullanmasını sağlayan MCP sunucusu.
---

# HexStrike AI — kurulum ve ilk örnek

> **Bu belge, README'nin 3 Ağustos 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

> **Yalnız sahibi olduğun ya da yazılı izin aldığın sistemlerde kullan.** İzinsiz tarama ve sızma denemesi birçok ülkede suçtur.

## Ne işe yarar

HexStrike AI (v6.0), MCP uyumlu AI agent'larının (Claude, GPT, Copilot ve öbürleri) 150'den fazla güvenlik aracını kendiliğinden çalıştırmasını sağlayan bir MCP sunucusu: sızma testi, zafiyet bulma, bug bounty otomasyonu, CTF ve güvenlik araştırması için. README'ye göre çok agent'lı bir mimarisi var: agent FastMCP protokolüyle bağlanır, bir karar motoru hedefi inceleyip test stratejisini seçer, agent'lar değerlendirmeyi yürütür ve sistem bulunan sonuçlara göre uyarlanır. Lisansı MIT.

## Gereksinimler

- Python 3 ve `venv`.
- Kullanacağın güvenlik araçlarının sistemde kurulu olması (README'nin listesi: ağ ve keşif için nmap, masscan, amass, nuclei…; web uygulama güvenliği için gobuster, ffuf, sqlmap, nikto…; ikili analiz için gdb, radare2, ghidra…; bulut için prowler, trivy, kube-bench…). README bunları yalnız adlarıyla listeliyor, kurulum komutu vermiyor; araçların çoğu Kali gibi güvenlik dağıtımlarında hazır gelir.
- Browser agent için Chrome ya da Chromium ve chromedriver.
- MCP uyumlu bir istemci: README'ye göre Claude Desktop, Cursor, VS Code Copilot, Roo Code, 5ire (son sürüm v0.14.0 şimdilik desteklenmiyor) ya da başka bir MCP uyumlu agent.

## Kurulum

README'nin hızlı kurulumu:

```bash
# 1. Clone the repository
git clone https://github.com/0x4m4/hexstrike-ai.git
cd hexstrike-ai

# 2. Create virtual environment
python3 -m venv hexstrike-env
source hexstrike-env/bin/activate  # Linux/Mac
# hexstrike-env\Scripts\activate   # Windows

# 3. Install Python dependencies
pip3 install -r requirements.txt
```

Browser agent için Chromium (README):

```bash
sudo apt install chromium-browser chromium-chromedriver
```

Sunucuyu başlat:

```bash
python3 hexstrike_server.py
```

İsteğe bağlı: `python3 hexstrike_server.py --debug` (hata ayıklama kipi) ya da `python3 hexstrike_server.py --port 8888` (port seçimi).

Kurulumu denetle:

```bash
curl http://localhost:8888/health
```

**Claude Desktop ya da Cursor bağlantısı** — `~/.config/Claude/claude_desktop_config.json` dosyasına (README; `/path/to/hexstrike-ai` yerine reponun klasörünü yaz):

```json
{
  "mcpServers": {
    "hexstrike-ai": {
      "command": "python3",
      "args": [
        "/path/to/hexstrike-ai/hexstrike_mcp.py",
        "--server",
        "http://localhost:8888"
      ],
      "description": "HexStrike AI v6.0 - Advanced Cybersecurity Automation Platform",
      "timeout": 300,
      "disabled": false
    }
  }
}
```

**VS Code Copilot** — `.vscode/settings.json`:

```json
{
  "servers": {
    "hexstrike": {
      "type": "stdio",
      "command": "python3",
      "args": [
        "/path/to/hexstrike-ai/hexstrike_mcp.py",
        "--server",
        "http://localhost:8888"
      ]
    }
  },
  "inputs": []
}
```

Öbür istemciler için README bir kurulum ve demo videosuna yönlendiriyor (bağlantılar aşağıda).

## İlk çalıştırma

1. Sunucu çalışırken MCP istemcini (örneğin Claude Desktop) yeniden başlat; hexstrike-ai araçları görünmeli.
2. README'ye göre istemde önce rolünü ve hedefle ilişkini anlat (örneğin güvenlik araştırmacısı olduğunu ve sitenin sana ya da şirketine ait olduğunu), sonra açıkça hexstrike-ai MCP araçlarını kullanmasını iste. Agent hangi değerlendirme türünü (ağ taraması, web uygulama testi, zafiyet değerlendirmesi ya da hepsi) istediğini sorar.
3. Hedef olarak yalnız kendi sistemini ya da test için açılmış alıştırma ortamlarını kullan.

## Sık takılınan yerler

- 5ire'nin v0.14.0 sürümü şimdilik desteklenmiyor (README).
- Araçların bir kısmı sistemde kurulu değilse agent onları çalıştıramaz; README'deki listeyi kendi dağıtımının paket yöneticisiyle tamamla.
- README'deki hız ve başarı oranı tabloları projenin kendi iddiası; bağımsız bir ölçüm değil.

## Bağlantılar

- Repo: https://github.com/0x4m4/hexstrike-ai
- Site: https://www.hexstrike.com/
- Kurulum ve demo videosu (README'nin bağlantısı): https://www.youtube.com/watch?v=pSoftCagCm8
- Issues: https://github.com/0x4m4/hexstrike-ai/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-20-7 videosu için hazırlandı: https://www.youtube.com/shorts/CBMIj95_wzU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
