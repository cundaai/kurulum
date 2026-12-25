---
repo: nexu-io/opentv
url: https://github.com/nexu-io/opentv
lisans: Apache-2.0
surum: v0.1.12 (2026-12-23)
readme_tarihi: 2026-12-23
dogrulama: denenmedi
bolum: trend-short/t2026-12-24-1
ozet: Yapay zekâ modelleriyle kısa dizi ve hareketli çizgi roman hazırlamak için yerelde çalışan açık kaynak stüdyo.
---

# OpenTV — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenTV, yapay zekâ modelleriyle kısa dizi, hareketli çizgi roman ve reklam videosu hazırlamak için açık kaynak bir stüdyo. README onu Higgsfield ve LibTV'ye açık kaynak, önce yerelde çalışan bir alternatif olarak tanıtıyor. Karakterleri, kostümleri ve çekimleri bir tuval üzerinde birbirine bağlıyor, 3D sahnede kamera açısını seçiyor, zaman çizelgesinde kurguyu yapıyorsun. README'ye göre 210'dan fazla hazır şablon ve coding agent'lar için 49 MCP aracı içeriyor. Projeler düz yerel klasörlerde durur. Lisansı Apache-2.0.

## Gereksinimler

- Hazır masaüstü uygulaması için macOS (Apple silicon ya da Intel) ya da Windows (x64). README başlıkta Linux'u da anıyor ama doğrudan indirme bağlantısı vermiyor; Releases sayfasına bak.
- Kaynaktan çalıştırmak için Node.js `>= 22.19.0` ve FFmpeg / FFprobe (macOS'te `brew install ffmpeg`).
- Görsel ve video üretmek için bir model sağlayıcısının API anahtarı (örneğin AtlasCloud) ya da OpenDesign Go oturumu. README model kullanımını birim ücretlerle listeliyor: uygulama açık kaynak, bulut modellerinin kullanımı ücretli. Yerelde ücretsiz video üretimi README'de henüz yol haritasında.

## Kurulum

En kısa yol masaüstü uygulaması; yerel motor içinde gelir:

- macOS (Apple silicon): https://releases.open-design.ai/opentv/desktop/stable/latest/OpenTV-mac-arm64.dmg
- macOS (Intel): https://releases.open-design.ai/opentv/desktop/stable/latest/OpenTV-mac-x64.dmg
- Windows (x64): https://releases.open-design.ai/opentv/desktop/stable/latest/OpenTV-win-x64-setup.exe

Masaüstü uygulamasını kaynaktan çalıştırmak için:

```sh
git clone https://github.com/nexu-io/opentv.git
cd opentv && npm install && npm run build
cd desktop && npm install && npm run dev
```

Tarayıcıda çalışan stüdyo için:

```sh
git clone https://github.com/nexu-io/opentv.git
cd opentv && npm install
cp .env.example .env.local   # add ATLASCLOUD_API_KEY (or sign in to OpenDesign Go in Settings)
npm run build && npm start   # open http://127.0.0.1:41730 (`npm run dev` for hot reload)
```

`.env.local` dosyasında `ATLASCLOUD_API_KEY` değerine kendi `<API_ANAHTARI>` değerini yaz; dosyayı kimseyle paylaşma.

## İlk çalıştırma

1. Masaüstü uygulamasını aç ya da tarayıcıda `http://127.0.0.1:41730` adresine git.
2. Boş bir tuvalle, yerel bir dosyayla ya da öne çıkan şablonlardan biriyle başla.
3. Coding agent'ını bağlamak istersen repo klasöründe şu komutları çalıştır (`codex` yerine `claude`, `agy`, `cursor`, `opencode`, `workbuddy` ya da `deepseek` yazabilirsin):

```sh
npm run setup -- --host codex   # also: claude | agy | cursor | opencode | workbuddy | deepseek
npm run mcp:check
```

4. Agent'a README'deki örnek prompt'u ver:

```text
Use OpenTV MCP tools and opentv://skills/short-drama to create a 9:16 cyberpunk mystery short drama with locked character & style consistency, render shots with MiniMax H3 and HappyWan, voice with Gemini TTS, and stitch final.mp4 with embedded SRT subtitles via FFmpeg.
```

Bu örnek bulut modellerini kullanır; çalıştırmadan önce sağlayıcının ücretine bak.

## Sık takılınan yerler

- Kaynaktan ve kendi sunucunda kurulumda FFmpeg ile FFprobe'u senin kurman gerekir.
- Platform bağlantıları için gereken yt-dlp, `npm install` sırasında indirilir; indirme başarısız olursa ilk bağlantıda yeniden denenir. Yerel dosyalar ve doğrudan video bağlantıları için gerekmez.
- İnternetsiz container kurulumunda README, kaynak kod yerindeyken `npm run postinstall` çalıştırıp cache'i son imajda tutmanı söylüyor.

## Bağlantılar

- Repo: https://github.com/nexu-io/opentv
- Site: https://open-design.ai/studio/short-drama
- Sürümler: https://github.com/nexu-io/opentv/releases (son sürüm v0.1.12, 23 Aralık 2026)
- Issues: https://github.com/nexu-io/opentv/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-24-1 videosu için hazırlandı: https://www.youtube.com/shorts/mopAOGoQqjU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
