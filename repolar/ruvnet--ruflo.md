---
repo: ruvnet/ruflo
url: https://github.com/ruvnet/ruflo
lisans: MIT
surum: v3.85.1 (2026-12-08)
readme_tarihi: 2026-12-07
dogrulama: denenmedi
bolum: trend-short/t2026-12-09-6
ozet: Claude Code ve Codex'e agent ekipleri (swarm), hook'lar, hafıza ve MCP sunucusu ekleyen açık kaynak agent meta-harness'ı.
---

# Ruflo — kurulum ve ilk örnek

> **Bu belge, README'nin 7 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Ruflo, Claude Code ve Codex için bir "agent meta-harness"tır. Proje klasöründe `init` çalıştırınca projeye ruflo'nun agent'larını, hook'larını, hafızasını ve MCP sunucusunu ekler; Claude Code bir sonraki açılışta bunları kullanır. README'ye göre tam CLI kurulumu 98 agent, 60'tan fazla komut, 30 skill, MCP sunucusu, hook'lar ve bir daemon getirir. Codex ve öbür MCP istemcileri de MCP sunucusuna bağlanabilir. Lisansı MIT.

## Gereksinimler

- Node.js ve `npx`.
- Claude Code (yalnız plugin yolu için 2.1.287 ve üstü) ya da Codex veya başka bir MCP istemcisi.
- Windows'ta `curl … | bash` satırı için POSIX shell (Git-Bash, WSL); `npx` satırı PowerShell ve cmd'de de çalışır.

## Kurulum

Proje klasöründe (README "Run your first task"):

```bash
npx ruflo@latest init
```

Etkileşimli kurulum sihirbazı:

```bash
npx ruflo@latest init wizard
```

Yalnız Claude Code plugin'leri (projeye dosya eklemez), Claude Code içinde:

```text
/plugin marketplace add ruvnet/ruflo
/plugin install ruflo-core@ruflo
/plugin install ruflo-console@ruflo
/plugin install ruflo-mods@ruflo
/reload-plugins
/ruflo
```

Codex ya da başka bir MCP istemcisi için komut `npx`, argümanlar `["-y", "ruflo@latest", "mcp", "start"]`.

## İlk çalıştırma

`init` sonrası aynı klasörde Claude Code'u aç ve gerçek bir görev ver; README'nin örneği:

```text
Use a ruflo swarm to review this repo: find the riskiest module, write tests for it, and summarise what you changed.
```

Sonucu denetle: agent'tan seçtiği modülün adını, eklediği testi ve test komutunun sonucunu iste; projedeki diff'i gözden geçir. Konsol Claude Code olmadan da açılır: `npx ruflo tui`.

## Sık takılınan yerler

- Plugin yolu ile CLI kurulumu çok farklı şeyler kurar: plugin yolu projeye dosya eklemez ve hook kurmaz; CLI kurulumu `.claude/`, `.claude-flow/`, `CLAUDE.md` ve ayarlar ekler (README tablosu).
- README'ye göre mod'lar hesabının izinleriyle çalışır; kurmadan önce kodlarına bak.
- Windows'ta "'bash' is not recognized" hatasında `npx` satırını kullan.

## Bağlantılar

- Repo: https://github.com/ruvnet/ruflo
- npm: https://www.npmjs.com/package/ruflo
- İlk görev anlatımı: https://github.com/ruvnet/ruflo/blob/main/docs/ruflo-explained.md
- Issues: https://github.com/ruvnet/ruflo/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-09-6 videosu için hazırlandı: https://www.youtube.com/shorts/v8gLm7iYbHg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
