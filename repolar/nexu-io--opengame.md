---
repo: nexu-io/opengame
url: https://github.com/nexu-io/opengame
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-11-27
dogrulama: denenmedi
bolum: trend-short/t2026-11-29-1
ozet: Claude Code, Codex, Gemini CLI gibi coding agent'lara MCP ve skill üzerinden oyun yaptıran, 25 hazır oyun şablonu içeren açık kaynak oyun stüdyosu.
---

# opengame — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenGame, bilgisayarındaki coding agent'ı (README'ye göre DeepSeek TUI / Harness, Claude Code, Codex, Cursor, Gemini CLI ve toplam 22 yerel agent) bir oyun stüdyosuna bağlar. Agent, yerel bir MCP server üzerinden 12 `openmotion_game_*` aracını kullanır: oyun taslağı açar, dosyaları yazar, mantığı doğrular, headless Chrome ile oyunu dener, kapak görseli ve kısa bir oynanış videosu (trailer) çıkarır, sonunda oyunu yerel Game Studio kataloğuna koyar. İçinde kaynak kodu düzenlenebilir 25 hazır HTML5 / Three.js oyun şablonu var (3D yarış, platform, puzzle, 9:16 dikey mini oyunlar); bir şablonu "Remix" ile alıp karakterini, dünyasını ve görsel stilini değiştirebilirsin. Görsel, müzik ve ses üretimi için kendi API anahtarlarını bağlarsın (README: BYOA + BYOK). Lisansı Apache-2.0.

## Gereksinimler

- Kaynaktan Studio çalıştırmak için **Git**, **Git LFS**, **npm** ve **Node.js 22.18+** (README; CI'da Node.js 26.11.1 kullanılıyor).
- Kurulu en az bir coding agent (Claude Code, Codex CLI, Gemini CLI, Cursor Agent ya da README'deki listeden biri).
- Skill kurulumu için Vercel'in Skills CLI'ı (`npx` ile çalışır, ayrı kurulum gerekmez).
- Oyunun denenmesi (`playtest`) ve trailer için headless Chrome kullanılır; README'nin teknoloji tablosu Puppeteer Core / Chrome ve FFmpeg sayıyor.
- Görsel, müzik, ses ya da video üretmek istersen o hizmetlerin kendi API anahtarları (`<API_ANAHTARI>`); anahtarlar `MOTION_DATA_DIR` klasöründe durur.

## Kurulum

README'nin Quick Start bölümü üç adım veriyor.

**1. Agent'ına tek bir prompt ver.** Aşağıdaki cümleyi agent'ına yapıştır; agent kurulum belgesini okuyup OpenGame'i kendine bağlar ve şablon galerisini açar:

```text
Follow https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md to connect OpenGame to this agent and open the Game Studio template gallery.
```

**2. Ana OpenGame skill'ini Skills CLI ile kur:**

```sh
npx skills add https://github.com/nexu-io/opengame/tree/skills --skill opengame
```

README'ye göre bu komut OpenGame'in giriş talimatlarını agent'ına kopyalar; doğrudan `--skill openmotion-game` da kurulabilir. Agent'ın araçları çağırabilmesi için 3. adımdaki Studio ve MCP kurulumunu da tamamlamak gerekir.

**3. OpenGame Studio'yu kaynaktan yerelde çalıştır:**

```sh
git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false clone --depth 1 --single-branch --branch main https://github.com/nexu-io/opengame.git
cd opengame
git lfs install --local --skip-smudge
npm ci
npm run build:studio
npm start
```

README: katalog açılır açılmaz gezilebilir; bir şablonu oynadığında ya da remix ettiğinde o şablonun dosyaları ilk kullanımda indirilir. Tidebreaker şablonu çevrimdışı çalışır.

**Agent'a göre MCP bağlantısı** (README'nin "Setup & MCP Tools" bölümü):

- Claude Code: aşağıdaki stdio MCP kaydını ekle, `openmotion-game` skill'ini kur, araçların açık olduğunu `/mcp` ile kontrol et.
- Codex CLI: checkout klasöründe `bash scripts/install-motion.command` çalıştır; plugin ve MCP server kendiliğinden kaydedilir.
- DeepSeek TUI / Harness: `openmotion-game` skill'ini kur ve Cordis ayarıyla bağla ya da checkout klasöründe `node integrations/dsh/install.ts` çalıştır.
- Öbür MCP istemcileri için README'deki elle yazılan kayıt (yollar kendi bilgisayarına göre):

```json
{
  "mcpServers": {
    "openmotion": {
      "command": "/absolute/path/to/node",
      "args": ["--experimental-strip-types", "/absolute/path/to/opengame/mcp.ts"],
      "env": {
        "MOTION_DATA_DIR": "/absolute/path/to/opengame-data"
      }
    }
  }
}
```

## İlk çalıştırma

1. `npm start` ile Studio'yu aç ve hazır şablon galerisinde bir oyunu oyna (çevrimdışı denemek için Tidebreaker).
2. Agent'ında MCP araçlarının göründüğünü kontrol et (Claude Code'da `/mcp`).
3. Agent'a bir şablonu remix etmesini ya da yeni bir oyun açmasını söyle. README'deki araç sırası: `openmotion_game_create` ile taslak (2D, Three.js ile 3D ya da 9:16 `playableAd`), `openmotion_game_write_files` ile dosyalar, `openmotion_game_validate` ile denetim ve 50 adımlık duman testi, `openmotion_game_playtest` ile headless Chrome'da deneme, `openmotion_game_capture_cover` ve `openmotion_game_trailer` ile kapak ve video, `openmotion_game_publish` ile Studio kataloğuna yayın.

README adım adım bir "ilk oyun" örneği vermiyor; akış Quick Start ve MCP araç tablosundan çıkarıldı. Ayrıntılı kurulum `docs/opengame-setup.md` belgesinde.

## Sık takılınan yerler

- `MOTION_DATA_DIR` klasörünü git checkout'unun dışında tut: README'ye göre oyunların, üretilen dosyalar ve sağlayıcı anahtarları böylece repo güncellemelerinden ayrı kalır.
- Clone komutu Git LFS dosyalarını baştan indirmez (`--skip-smudge`); şablon dosyaları ilk oynamada ya da remix'te iner, bu yüzden ilk açılış internet ister (Tidebreaker hariç).
- Node.js sürümü 22.18'den eskiyse kurulum ilerlemeyebilir; MCP kaydı `--experimental-strip-types` ile TypeScript dosyasını doğrudan çalıştırır.

## Bağlantılar

- Repo: https://github.com/nexu-io/opengame
- Kurulum belgesi: https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md
- Mimari: https://github.com/nexu-io/opengame/blob/main/docs/opengame-architecture.md · MCP araçları: https://github.com/nexu-io/opengame/blob/main/docs/mcp-phase1-tools.md
- Oyun şablonları: https://github.com/nexu-io/opengame/tree/main/templates/games
- Skills CLI: https://github.com/vercel-labs/skills
- Issues: https://github.com/nexu-io/opengame/issues · Katkı: https://github.com/nexu-io/opengame/blob/main/CONTRIBUTING.md
- Video: Haftanın Popüler Repoları, bağımsız Short (29 Kasım 2026)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-11-29-1 videosu için hazırlandı: https://www.youtube.com/shorts/7YOjLiiN6Dk. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
