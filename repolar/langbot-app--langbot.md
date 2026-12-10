---
repo: langbot-app/LangBot
url: https://github.com/langbot-app/LangBot
lisans: Apache-2.0
surum: v4.12.1 (2026-12-08)
readme_tarihi: 2026-12-07
dogrulama: denenmedi
bolum: 2026-W50-2
ozet: Dil modellerini Discord, Telegram, Slack, WeChat gibi mesajlaşma platformlarına bağlayıp web panelinden yönetilen yapay zekâ botları kurduran açık kaynak platform.
---

# LangBot — kurulum ve ilk örnek

> **Bu belge, README'nin 7 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

LangBot, dil modellerini (LLM) sohbet platformlarına bağlayıp yapay zekâ destekli mesajlaşma botları kurmaya yarayan açık kaynak bir platformdur. Tek kod tabanıyla Discord, Telegram, Slack, LINE, QQ, WeChat, WeCom, Lark, DingTalk, KOOK ve Matrix (köprülerle Signal, WhatsApp gibi platformlar) destekler. Çok turlu sohbet, tool calling, çok kipli (multi-modal) girdi, akışlı yanıt ve yerleşik RAG (bilgi tabanı) sunar; Dify, Coze, n8n, Langflow gibi araçlarla bütünleşir. OpenAI, Anthropic, DeepSeek, Gemini gibi servislerin yanında Ollama ve LM Studio ile yerel modelleri de kullanır. Erişim denetimi, hız sınırı, hassas kelime süzgeci, eklenti sistemi, MCP desteği, görsel iş akışı tuvali (beta) ve YAML düzenlemeden ayar yapılan bir web paneli vardır. Agent'lar için `/mcp` adresinde yerleşik MCP sunucusu ve `lbctl` CLI'ı sunar. Lisansı Apache-2.0.

## Gereksinimler

- Kendi makinende kurulum için macOS, Linux ya da Windows; README'ye göre tek satırlık kurulum Python'u kendisi kurar, yönetici yetkisi istemez. İstersen Docker ile de kurar.
- Docker Compose yolu için Docker ve Git.
- Kullanacağın dil modeli için bir sağlayıcı anahtarı (ör. `<API_ANAHTARI>`) ya da Ollama / LM Studio gibi yerel model.
- Bağlayacağın mesajlaşma platformunda bir bot hesabı ve onun bilgileri (platformun kendi geliştirici ayarlarından).

## Kurulum

Kendi makinende ücretsiz kurulum (README'nin kendi barındırmak için önerdiği yol), macOS / Linux:

```bash
curl -fsSL https://langbot.app/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://langbot.app/install.ps1 | iex
```

Bu betik önce LangBot CLI'ı `lbctl`'i kurar, sonra LangBot'u varsayılan olarak doğrudan (Python'u kendisi ayarlayarak) ya da Docker ile kurar.

Docker Compose ile:

```bash
git clone https://github.com/langbot-app/LangBot
cd LangBot/docker
docker compose --profile all up -d
```

Başka yollar (Docker, elle kurulum, BTPanel, Kubernetes): https://langbot.app/docs/en/deploy/langbot/docker · https://langbot.app/docs/en/deploy/langbot/manual · https://langbot.app/docs/en/deploy/langbot/kubernetes

Barındırılan seçenekler: README'nin "Recommended" dediği LangBot Cloud (https://space.langbot.app/cloud) kurulum gerektirmez; ücretlendirmesi README'de yazmıyor, kendi makinende kurulum ise ücretsiz. Zeabur ve Railway'e tek tıkla dağıtım düğmeleri de var; bunlar o servislerin kendi ücret koşullarına tabidir.

## İlk çalıştırma

1. Kurulum bitince tarayıcıda http://localhost:5300 adresini aç (README, tek satırlık kurulum için bu adresi veriyor).
2. Web panelinden bir model sağlayıcısı ekle, bir bot tanımla ve mesajlaşma platformunu bağla. README bu adımları ayrıntılı anlatmıyor; resmî rehber: https://langbot.app/docs/en/insight/guide
3. README'nin önerdiği adım adım örnekler: 5 dakikada çok platformlu bot kurmak (https://langbot.app/en/blog/deploy-ai-bot-in-5-minutes/), DeepSeek'i WeChat, Discord ve Telegram'a bağlamak, bir Dify agent'ını Discord, Telegram ve Slack'te çalıştırmak, n8n destekli bot kurmak (bağlantılar README'nin "Practical guides" satırında).
4. Coding agent'ınla yönetmek için: web panelinin **API & MCP** sekmesinden bir API anahtarı ayarla; agent `/mcp` adresindeki MCP sunucusuna bu anahtarla bağlanır. `lbctl` kurulumu ve komutları için CLI reposu: https://github.com/langbot-app/langbot-cli

## Sık takılınan yerler

- Sonradan sürüm yükseltmek için README `lbctl upgrade` komutunu veriyor.
- Tek satırlık kurulum, internetten indirilen betiği doğrudan çalıştırır (`curl … | bash`, `irm … | iex`); çalıştırmadan önce betiği açıp okumak istersen adresleri tarayıcıda açabilirsin.
- MCP sunucusu web API'siyle aynı anahtarı kullanır (genel anahtar `config.yaml`'da ya da kullanıcıya özel anahtar); bu anahtarı parola gibi sakla, herkese açık yerlere koyma.

## Bağlantılar

- Repo: https://github.com/langbot-app/LangBot
- Site ve belgeler: https://langbot.app · https://langbot.app/docs/en/insight/guide · özellikler: https://langbot.app/docs/en/insight/features
- Eklenti pazarı: https://space.langbot.app
- CLI: https://github.com/langbot-app/langbot-cli
- Sürümler: https://github.com/langbot-app/LangBot/releases (son sürüm v4.12.1, 8 Aralık 2026)
- Issues: https://github.com/langbot-app/LangBot/issues · Discord: https://discord.gg/wdNEHETs87
- Video: Haftanın Popüler Repoları, 7–9 Aralık 2026 bölümü

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-2 bölümü](../bolumler/2026-W50-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=67TdTcGYh8s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
