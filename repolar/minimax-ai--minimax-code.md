---
repo: MiniMax-AI/minimax-code
url: https://github.com/MiniMax-AI/minimax-code
lisans: MIT
surum: v0.8.5 (2026-12-07)
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: trend-short/t2026-12-11-7
ozet: Terminalde kod yazan, MiniMax hesabıyla ya da kendi model anahtarınla çalışan açık kaynak coding agent.
---

# MiniMax Code — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

MiniMax Code (`mcode`), terminalde çalışan açık kaynak bir coding agent'tır: projeni okur, kodu değiştirir, testleri çalıştırır. MiniMax hesabıyla ya da OpenAI, Anthropic veya Google Gemini uyumlu kendi anahtarınla kullanılır. Plan kipi, izin kipleri, MCP desteği, TypeScript ve Python SDK'leri, editörler için ACP sunucusu var. Lisansı MIT.

## Gereksinimler

- macOS, Linux, WSL ya da Windows. Tek komutluk kurulum Alpine (musl) Linux'u desteklemiyor.
- npm ile kuracaksan Node.js 22.19+ (22.x), 24.2+ (24.x), 25 ya da 26. Kurulum script'i gerekirse Node.js'i kendisi hazırlar.
- Kredisi olan bir MiniMax hesabı ya da kendi API anahtarın; model çağrıları ücretli olabilir.

## Kurulum

macOS, Linux ve WSL:

```bash
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://filecdn.minimax.chat/public/install.ps1 | iex
```

npm ile:

```bash
npm install -g @minimax-ai/code@latest --registry=https://registry.npmjs.org/ --ignore-scripts=false --include=optional --allow-scripts=@minimax-ai/code,better-sqlite3
```

Terminali kapatıp aç ve denetle:

```bash
mcode --version
mcode --help
```

## İlk çalıştırma

MiniMax hesabıyla oturum aç (Çin dışındaki hesaplar için):

```bash
mcode login --region global
```

Ya da kendi anahtarınla: önce `MCODE_PROVIDER_API_KEY` ortam değişkenine anahtarını koy, sonra adres, biçim ve model adını kendi sağlayıcına göre değiştir:

```bash
mcode provider add --name my-provider --base-url https://example.com/v1 \
  --api-format openai-completions --model my-model \
  --api-key-env MCODE_PROVIDER_API_KEY --use
mcode
```

Projende çalıştır:

```bash
cd /path/to/your/project
mcode "Find a failing test, fix the implementation, and run the relevant tests."
```

Plan kipi `Shift+Tab`, izin kipi `Alt+M`, durdurma `Esc`.

## Sık takılınan yerler

- `--use` kaydetmeden önce bağlantıyı dener; deneme başarısızsa hiçbir şey kaydedilmez.
- Çin'deki hesaplar için oturum komutu `mcode login` (bölgesiz).
- Program `~/.minimax-code`, kullanıcı verileri `~/.minimax` klasöründe durur; kaldırmadan önce README'nin Uninstall bölümünü oku.

## Bağlantılar

- Repo: https://github.com/MiniMax-AI/minimax-code
- Hızlı başlangıç: https://agent.minimax.io/docs/cli/quick-start · Sorun giderme: https://agent.minimax.io/docs/cli/faq
- Kurulum belgesi: https://github.com/MiniMax-AI/minimax-code/blob/main/docs/installation.md
- Issues: https://github.com/MiniMax-AI/minimax-code/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-11-7 videosu için hazırlandı: https://www.youtube.com/shorts/7ZBOhNWs2YM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
