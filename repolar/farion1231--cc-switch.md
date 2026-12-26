---
repo: farion1231/cc-switch
url: https://github.com/farion1231/cc-switch
lisans: MIT
surum: v4.0.61 (2026-12-23)
readme_tarihi: 2026-12-21
dogrulama: denenmedi
bolum: trend-short/t2026-12-25-6
ozet: Claude Code, Codex ve diğer yapay zekâ kodlama araçlarının sağlayıcı, MCP, skill ve prompt ayarlarını tek ekrandan yöneten masaüstü uygulaması.
---

# cc-switch — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

CC Switch; Claude Code, Claude Desktop, Codex, Gemini CLI, Grok Build, OpenCode ve benzeri kodlama araçlarını tek masaüstü uygulamasından yönetir. API sağlayıcısını bir tıkla değiştirir; MCP sunucularını, skill'leri ve prompt'ları tek yerde toplar, JSON, TOML ya da YAML dosyalarını elle düzenlemen gerekmez. Sağlayıcı kartlarında kalan kota görünür, Usage sayfası token ve harcamayı izler, Apps sayfası araçları kurar ve günceller. Aggregation kipi farklı sağlayıcıların modellerini tek listede toplar. Lisansı MIT.

## Gereksinimler

- Windows 10 ve üstü
- macOS 12 (Monterey) ve üstü
- Linux: x86_64 ya da ARM64, glibc 2.35+ ve WebKitGTK 4.1 (örneğin Ubuntu 22.04+, Debian 12+, güncel Fedora); RHEL, Rocky ve Alma 8–9 henüz desteklenmiyor
- Yöneteceğin araçlar için kendi aboneliğin ya da API anahtarın

## Kurulum

macOS (Homebrew, önerilen yol):

```bash
brew install --cask cc-switch
```

Güncelleme:

```bash
brew upgrade --cask cc-switch
```

Arch Linux:

```bash
paru -S cc-switch-bin
```

Windows: Releases sayfasından `CC-Switch-v{version}-Windows.msi` ya da taşınabilir `.zip` dosyasını indir. Diğer Linux dağıtımları: aynı sayfadan `.deb`, `.rpm` ya da `.AppImage`.

## İlk çalıştırma

1. Uygulamayı aç. README'ye göre ilk açılışta var olan Claude Code, Codex, Gemini CLI, Grok Build ve Antigravity ayarların `default` adlı sağlayıcı olarak içe aktarılır.
2. Soldan aracı seç, sağ üstteki "+" (Add Provider) ile hazır ayar seç ya da kendin tanımla.
3. Sağlayıcıyı seçip "Enable" düğmesine bas.
4. Claude Code yeniden başlatma istemez; Codex, Gemini CLI ve Grok Build için terminali ya da aracı yeniden başlat.
5. Resmî girişe dönmek için listedeki resmî sağlayıcıya (örneğin "Claude Official") geç.

## Sık takılınan yerler

- "Direct", "Routing" ve "Aggregation" sekmelerine tıklamak yalnız görünümü değiştirir; gerçekten geçmek için sayfadaki "Start routing" ya da "Switch to Aggregation" düğmesine basılır.
- Bazı sağlayıcılarda kota bilgisi için kartta "Configure usage query" açılmalı.
- README tek resmî sitenin ccswitch.io olduğunu vurguluyor; başka adresten indirme.
- README'de sponsor sağlayıcıların tanıtımları var; listede yer almaları bu belgenin önerisi değildir.

## Bağlantılar

- Repo: https://github.com/farion1231/cc-switch
- Resmî site: https://ccswitch.io
- Sürümler: https://github.com/farion1231/cc-switch/releases
- Kullanım kılavuzu: https://github.com/farion1231/cc-switch/blob/main/docs/user-manual/en/README.md
- Issues: https://github.com/farion1231/cc-switch/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-25-6 videosu için hazırlandı: https://www.youtube.com/shorts/uYELLwsHj-Y. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
