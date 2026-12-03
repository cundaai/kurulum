---
repo: opensandbox-group/OpenSandbox
url: https://github.com/opensandbox-group/OpenSandbox
lisans: Apache-2.0
surum: release-1.3.0 (2026-11-30)
readme_tarihi: 2026-11-28
dogrulama: denenmedi
bolum: 2026-W49-2
ozet: AI agent'larına kod çalıştırmak, komut vermek, dosya yönetmek ve tarayıcı ya da masaüstü kullanmak için kendi altyapında yalıtılmış sandbox veren açık kaynak çalışma ortamı.
---

# OpenSandbox — kurulum ve ilk örnek

> **Bu belge, README'nin 28 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenSandbox, AI uygulamalarına ve agent'lara kendi altyapında yalıtılmış ortamlar (sandbox) verir: kod çalıştırma, komut yürütme, dosya okuma-yazma, tarayıcı ya da masaüstü kullanma. Yerelde Docker ile başlar, aynı API ile Kubernetes'e taşınır. Firecracker tabanlı "Fast Sandbox" çalışma ortamı, standart container ya da Kata gibi VM yalıtımı, giden trafik kuralları, anahtarları sandbox'a göstermeden dış servislere bağlanmayı sağlayan Credential Vault, boşta duraklatma ve uyandırma gibi özellikleri var. Python, Java/Kotlin, TypeScript/JavaScript, C#/.NET ve Go SDK'ları, `osb` komut satırı aracı ve Claude Code, Cursor gibi istemciler için MCP sunucusu sunar. Agentic AI Foundation (AAIF) projesi; lisansı Apache-2.0.

## Gereksinimler

- Docker (yerelde çalıştırmak için şart).
- Python 3.10 ya da üstü ve `uv` (README'deki `uvx` / `uv run` komutları için; elle sanal ortam kurmak gerekmez).
- Kubernetes'e kurmak istersen README'nin Deployment Guide belgesi.

## Kurulum

1. Sandbox sunucusunun ayar dosyasını Docker örneğinden oluştur ve sunucuyu başlat (README'deki blok, açıklama satırlarıyla birlikte):

```bash
uvx opensandbox-server init-config ~/.sandbox.toml --example docker

# Start the local server. Because example.config.toml leaves server.api_key unset,
# type YES at the startup prompt (or pass OPENSANDBOX_INSECURE_SERVER=YES in
# non-interactive shells; if you set server.api_key in ~/.sandbox.toml, also
# export OPEN_SANDBOX_API_KEY=<your-api-key> for client calls).
uvx opensandbox-server

# Show help
# uvx opensandbox-server -h
```

   Örnek ayarda API anahtarı boş olduğu için sunucu açılışta onay ister; `YES` yazarsın. Bu kimlik doğrulamasız bir yerel deneme kurulumudur; başkalarının erişebileceği bir makinede `~/.sandbox.toml` içinde `server.api_key` ver ve istemci tarafında `OPEN_SANDBOX_API_KEY` ortam değişkenine `<API_ANAHTARI>` olarak aynı değeri yaz.

2. Kendi kodundan kullanmak için SDK'yı kur. Python:

```bash
pip install opensandbox
```

   Öbür diller: `npm install @alibaba-group/opensandbox`, `dotnet add package Alibaba.OpenSandbox`, `go get github.com/alibaba/OpenSandbox/sdks/sandbox/go`; Java/Kotlin için Maven ve Gradle satırları README'nin SDKs bölümünde.

3. İsteğe bağlı komut satırı aracı `osb`:

```bash
pip install opensandbox-cli
# or
uv tool install opensandbox-cli
```

4. İsteğe bağlı MCP sunucusu (Claude Code, Cursor gibi istemciler için):

```bash
pip install opensandbox-mcp
opensandbox-mcp --domain localhost:8080 --protocol http
```

## İlk çalıştırma

Sunucu açıkken README'deki örneği `quickstart.py` olarak kaydet. Alpine imajından bir sandbox açar, içinde komut çalıştırır, bir betik dosyası yazıp geri okur, betiği çalıştırır ve sandbox'ı kapatır:

```python
import asyncio

from opensandbox import Sandbox
from opensandbox.models import WriteEntry

async def main() -> None:
    # 1. Create a sandbox from the alpine image
    sandbox = await Sandbox.create("alpine")

    try:
        # 2. Execute a shell command
        execution = await sandbox.commands.run("echo 'Hello OpenSandbox!'")
        print(execution.logs.stdout[0].text)

        # 3. Write a script file
        await sandbox.files.write_files([
            WriteEntry(
                path="/tmp/hello.sh",
                data="echo \"Hello $1\"\necho '2 + 2 =' $((2 + 2))",
                mode=755,
            )
        ])

        # 4. Read the file back
        content = await sandbox.files.read_file("/tmp/hello.sh")
        print(f"Content: {content}")

        # 5. Execute the script
        execution = await sandbox.commands.run("sh /tmp/hello.sh OpenSandbox")
        for log in execution.logs.stdout:
            print(log.text)

    finally:
        # 6. Cleanup the sandbox
        await sandbox.destroy()

if __name__ == "__main__":
    asyncio.run(main())
```

Sonra `uv` ile geçici bir ortamda çalıştır:

```bash
# If server.api_key is configured, export OPEN_SANDBOX_API_KEY=<your-api-key> first
uv run --with opensandbox python quickstart.py
```

Aynı akışı `osb` ile terminalden de deneyebilirsin (README'nin CLI bölümü):

```bash
osb config init
osb config set connection.domain localhost:8080
osb config set connection.protocol http
# Required when server.api_key is configured (omit for local no-auth testing):
# osb config set connection.api_key <your-api-key>

osb sandbox create --image python:3.12 --timeout 30m -o json
osb command run <sandbox-id> -o raw -- python -c "print(1 + 1)"
osb sandbox kill <sandbox-id> -o json
```

Claude Code, Gemini CLI, Codex CLI, LangGraph, Playwright, Chrome, masaüstü ve VS Code örnekleri README'nin Examples tablosunda ve `examples/` klasöründe.

## Sık takılınan yerler

- Örnek ayar API anahtarı içermez; sunucu açılışta `YES` onayı ister. Etkileşimsiz kabukta (betik, CI) README `OPENSANDBOX_INSECURE_SERVER=YES` vermeyi söylüyor; `server.api_key` verdiysen istemci tarafında `OPEN_SANDBOX_API_KEY` tanımlı olmalı, yoksa istemci çağrıları reddedilir.
- Üretimde imajları digest ile sabitle; README'ye göre güncel toplu sürümlerde imza ve provenance doğrulamasında bilinen bir eksik var (issue 2463), eski bileşen sürümlerindeki Cosign doğrulamasının aynısı varsayılmamalı.
- Güvenlik açıklarını herkese açık issue ile değil SECURITY.md'deki yoldan bildir (README).

## Bağlantılar

- Repo: https://github.com/opensandbox-group/OpenSandbox
- Site ve belgeler: https://open-sandbox.ai
- Sunucu ayarları: https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/getting-started/configuration.md
- Kubernetes kurulumu: https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/deployment/index.md
- Örnek kataloğu: https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/examples/index.md
- CLI: https://github.com/opensandbox-group/OpenSandbox/blob/main/cli/README.md · MCP: https://github.com/opensandbox-group/OpenSandbox/blob/main/sdks/mcp/sandbox/python/README.md
- Sürümler: https://github.com/opensandbox-group/OpenSandbox/releases (son sürüm release-1.3.0, 30 Kasım 2026)
- Issues: https://github.com/opensandbox-group/OpenSandbox/issues · Discord: https://discord.gg/g7FuPs8YeD
- Video: Haftanın Popüler Repoları, 30 Kasım – 2 Aralık 2026 Çarşamba bölümü (listenin 7. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-2 bölümü](../bolumler/2026-W49-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=tqC0qDgWUKs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
