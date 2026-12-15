---
repo: ollama/ollama
url: https://github.com/ollama/ollama
lisans: MIT
surum: v0.40.22 (2026-12-05)
readme_tarihi: 2026-11-06
dogrulama: denenmedi
bolum: 2026-W50
ozet: Açık modelleri (Gemma, Qwen, DeepSeek, gpt-oss…) kendi bilgisayarında ya da bulutta tek komutla çalıştıran, REST API ve coding agent bağlantıları sunan araç.
---

# Ollama — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Ollama, açık dil modellerini bilgisayarında indirip çalıştırmanı sağlar; README'ye göre en yeni modellere yerelde ya da bulutta erişebilirsin. Tek komutla bir modelle sohbet edebilir, Ollama'yı Claude Code, Codex, Copilot CLI, OpenCode gibi coding agent'lara bağlayabilir ya da OpenClaw ile WhatsApp, Telegram, Slack ve Discord'da çalışan kişisel bir asistana çevirebilirsin. Modelleri yöneten bir REST API'si, Python ve JavaScript kütüphaneleri var; arkada llama.cpp kullanır. Topluluğun yaptığı yüzlerce arayüz ve entegrasyon README'de listeleniyor. Lisansı MIT.

## Gereksinimler

- macOS, Windows ya da Linux; ya da Docker.
- README donanım şartı yazmıyor. Seçtiğin modelin boyutu bilgisayarının belleğine sığmalı; model listesi ve boyutları ollama.com/library sayfasında.
- Python ya da JavaScript kütüphanesi için ilgili dilin kurulu olması.

## Kurulum

macOS:

```shell
curl -fsSL https://ollama.com/install.sh | sh
```

Ya da elle indir: https://ollama.com/download/Ollama.dmg

Windows (PowerShell):

```shell
irm https://ollama.com/install.ps1 | iex
```

Ya da elle indir: https://ollama.com/download/OllamaSetup.exe

Linux:

```shell
curl -fsSL https://ollama.com/install.sh | sh
```

Elle kurulum adımları: https://docs.ollama.com/linux#manual-install

Docker: resmî imaj Docker Hub'da `ollama/ollama` adıyla duruyor (README çalıştırma komutunu vermiyor; imaj sayfasına bak). Homebrew, Pacman, Nix, Helm Chart gibi paket yöneticisi bağlantıları README'nin "Package Managers" listesinde.

## İlk çalıştırma

Komutu tek başına çalıştır; sana bir model çalıştırmayı ya da Ollama'yı Claude Code, OpenClaw, OpenCode, Codex, Copilot gibi agent'larına veya uygulamalarına bağlamayı önerir:

```
ollama
```

Bir modelle sohbet etmek için (README'nin örneği Gemma 4):

```
ollama run gemma4
```

Belirli bir coding agent'ı Ollama ile açmak için, örneğin Claude Code:

```
ollama launch claude
```

Kişisel asistan için OpenClaw:

```
ollama launch openclaw
```

REST API ile (Ollama çalışırken):

```
curl http://localhost:11434/api/chat -d '{
  "model": "gemma4",
  "messages": [{
    "role": "user",
    "content": "Why is the sky blue?"
  }],
  "stream": false
}'
```

Python'dan: önce `pip install ollama`, sonra

```python
from ollama import chat

response = chat(model='gemma4', messages=[
  {
    'role': 'user',
    'content': 'Why is the sky blue?',
  },
])
print(response.message.content)
```

JavaScript'ten: önce `npm i ollama`, sonra README'deki `ollama.chat` örneği. Ayrıntılar quickstart sayfasında.

## Bağlantılar

- Repo: https://github.com/ollama/ollama
- Site ve indirme: https://ollama.com · https://ollama.com/download
- Model listesi: https://ollama.com/library
- Belgeler: https://docs.ollama.com/quickstart · CLI: https://docs.ollama.com/cli · REST API: https://docs.ollama.com/api · Modelfile: https://docs.ollama.com/modelfile · Model içe aktarma: https://docs.ollama.com/import
- Agent entegrasyonları: https://docs.ollama.com/integrations/claude-code · https://docs.ollama.com/integrations/codex · https://docs.ollama.com/integrations/opencode
- Kaynaktan derleme: https://github.com/ollama/ollama/blob/main/docs/development.md
- Docker imajı: https://hub.docker.com/r/ollama/ollama
- Kütüphaneler: https://github.com/ollama/ollama-python · https://github.com/ollama/ollama-js
- Sürümler: https://github.com/ollama/ollama/releases (son sürüm v0.40.22, 5 Aralık 2026)
- Issues: https://github.com/ollama/ollama/issues · Discord: https://discord.gg/ollama
- Video: Haftanın Popüler Repoları, 7–13 Aralık 2026 Pazartesi bölümü (listenin 4. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50 bölümü](../bolumler/2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=uBaBwABImDU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
