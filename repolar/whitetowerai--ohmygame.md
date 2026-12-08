---
repo: WhiteTowerAI/ohmygame
url: https://github.com/WhiteTowerAI/ohmygame
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-02
dogrulama: denenmedi
bolum: 2026-W49
ozet: Anlattığın oyunu bir agent'a tasarlatıp görsellerini, kodunu ve testini tek tuvalde yaptıran, sonunda bağlantıyla yayınlayan açık kaynak oyun stüdyosu.
---

# ohmygame — kurulum ve ilk örnek

> **Bu belge, README'nin 2 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OhMyGame, yapay zekâyla oyun yapmak için bir masaüstü stüdyosu. Bir oyunu anlatırsın; agent tasarım belgesini yazar, görselleri üretir, kodu yazar, oyunu canlı önizlemede çalıştırıp kendisi oynayarak dener, bir şey bozulursa düzeltmeyi dener ve sonunda herkesin açabileceği bir bağlantıya yayınlar. Tasarım belgeleri, görseller, video, 3B modeller ve sesler kodun yanında tek bir tuvalde durur.

README'ye göre en iyi başlangıç web oyunları (Phaser, Three.js, React Three Fiber); başka motorlar da çalışır. Plugin'lerle agent'a yeni skill ve araçlar eklenir; Godot, Unity, Unreal Engine, Blender, Aseprite ve Tiled için plugin'ler hazır gelir. Claude Code, Codex ya da OpenCode üzerinde ya da kendi anahtarınla 40'tan fazla model sağlayıcısıyla çalışır; ters yönde, tuval ve test araçlarını kendi agent'ından MCP ile de kullanabilirsin. Proje beta aşamasında. Lisansı Apache-2.0 (OhMyGame adı ve logosu lisansa dahil değil).

## Gereksinimler

- Hazır uygulama için macOS (Apple silicon) ya da Windows (x64). README'ye göre Intel Mac ve Linux yol haritasında.
- Uygulama model olmadan gelir: ilk açılışta bir model sağlayıcısını kendi API anahtarınla ya da zaten kullandığın bir coding agent'ı (Claude Code, Codex, OpenCode) bağlaman gerekir. Model sağlayıcısının hesabı ve kullanım koşulları sana aittir.
- Oyunu bağlantıyla yayınlamak için hesap gerekir; README'ye göre hesap yalnız yayınlamak için gerekli.
- Kaynaktan derlemek için Bun 1.4.5+ ve Node.js 22.19+.

## Kurulum

Hazır uygulama: README'deki indirme bağlantıları macOS (Apple silicon) için https://ohmygame.ai/download/mac, Windows (x64) için https://ohmygame.ai/download/windows. Eski sürümler ve sürüm notları Releases sayfasında. Windows sürümü henüz kod imzalı değil, ilk kurulumda SmartScreen uyarı verebilir.

Kaynaktan derleme (README "Build from source"):

```bash
git clone https://github.com/WhiteTowerAI/ohmygame.git
cd ohmygame
bun install --frozen-lockfile
bun run dev            # web renderer + local daemon
bun run dev:desktop    # or the Electron app
```

`bun run dev` web arayüzünü ve yerel servisi, `bun run dev:desktop` ise Electron uygulamasını başlatır. README'ye göre kaynaktan derlenen sürüm telemetri göndermez. Dallar, denetimler ve isteğe bağlı bulut kurulumu için CONTRIBUTING.md.

## İlk çalıştırma

README adım adım bir ilk örnek vermiyor; ilk açılış için kendi sitesindeki "first run" belgesine yönlendiriyor (https://ohmygame.ai/docs/first-run/). README'den çıkan akış:

1. Uygulamayı aç ve bir model sağlayıcısı (`<API_ANAHTARI>` ile) ya da kullandığın bir coding agent'ı bağla. Model seçenekleri: https://ohmygame.ai/docs/models/
2. Yapmak istediğin oyunu anlat; agent tasarım belgesini, görselleri ve kodu hazırlar, oyunu canlı önizlemede çalıştırıp dener.
3. Oyun hazır olunca bağlantıya yayınla; yayınlanan oyun tarayıcıda oynanır ve Community sayfasında görünür. Çok oyunculu web oyunlarında odalar, oturum açma, kayıtlar ve skor tabloları da birlikte gelir (README, docs/multiplayer.md).

## Sık takılınan yerler

- Windows sürümü kod imzalı olmadığı için SmartScreen ilk kurulumda uyarabilir (README).
- Hazır sürümler kullanım verisi ve çökme raporu gönderir; Settings → About altında **Send usage data and crash reports** ile kapatılır (README).
- Katkı yaparken `dev` dalından dal aç ve pull request'i `dev`'e gönder; `main` sürümleri tutar (README).

## Bağlantılar

- Repo: https://github.com/WhiteTowerAI/ohmygame
- Site ve belgeler: https://ohmygame.ai · https://ohmygame.ai/docs/ (kurulum: https://ohmygame.ai/docs/install/, ilk açılış, modeller, plugin'ler)
- Teknik belgeler (repoda): https://github.com/WhiteTowerAI/ohmygame/blob/main/docs/README.md
- Sürümler: https://github.com/WhiteTowerAI/ohmygame/releases (GitHub'da sürüm etiketi görünmüyor)
- Topluluk oyunları: https://ohmygame.ai/community/
- Issues: https://github.com/WhiteTowerAI/ohmygame/issues · Discord: https://discord.gg/TkrgvGQ2Zc
- Video: Haftanın Popüler Repoları, 30 Kasım – 6 Aralık 2026 bölümü (listenin 7. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49 bölümü](../bolumler/2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Y82whhqAo7k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
