---
repo: Moh4696/cinematic-skill
url: https://github.com/Moh4696/cinematic-skill
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-11-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-21-4
ozet: Coding agent'ına senaryosu, sesi ve kamu malı fotoğraflarıyla, her karesi Python koduyla çizilen sesli belgesel film yaptıran skill.
---

# Cinematic Skill — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Cinematic Skill, coding agent'ına baştan sona sesli belgesel film yaptırır. Agent'ından örneğin "Wright kardeşler üzerine 90 saniyelik bir belgesel" istersin; senaryoyu yazar, sesi kaydeder, kamu malı fotoğrafları lisanslarıyla bulur ve tek bir tasarlanmış dünya üzerinde kesintisiz bir kamera hareketi kurar. Damgalar, vurgular ve sayılar anlatıcının söylediği kelimeye denk gelir; sonda ses efektleri, isteğe bağlı müzik ve gömülü altyazı eklenir. README'ye göre hiçbir şey üretilmiş video değil: her kare Python'da Skia ile kodla çizilir, bu yüzden film her seferinde aynı çıkar ve yeni bir ses tüm filmi kendiliğinden yeniden zamanlar. Lisansı MIT.

## Gereksinimler

- Bir coding agent: Claude Code, Codex, Cursor, Gemini CLI, OpenCode ya da `npx skills` CLI'ının desteklediği öbürleri.
- `npx skills` yolu için Node 22.20 veya üstü (Node'suz shell kurucusu da var).
- Python 3 ve `requirements.txt` içindekiler (skia-python, numpy, pillow; scipy isteğe bağlı).
- `PATH` üzerinde ffmpeg.

## Kurulum

README'den olduğu gibi:

```bash
npx skills add Moh4696/cinematic-skill
```

Sonra yeni bir agent oturumu aç.

**Claude Code plugin:**

```
/plugin marketplace add Moh4696/cinematic-skill
/plugin install cinematic-skill@cinematic-skill
```

**Codex plugin:**

```bash
codex plugin marketplace add Moh4696/cinematic-skill
codex plugin add cinematic-skill@cinematic-skill
```

**Gemini CLI:**

```bash
gemini extensions install https://github.com/Moh4696/cinematic-skill
```

**Node olmadan, shell kurucusu** (`~/.cinematic-skill` altına klonlar, bulduğu her agent'a skill'i bağlar; güncellemek için yeniden çalıştır):

```bash
curl -fsSL https://raw.githubusercontent.com/Moh4696/cinematic-skill/main/install.sh | bash
```

Script'lerin kullandığı Python paketleri:

```bash
pip install -r requirements.txt      # skia-python, numpy, pillow (scipy optional)
```

Skill'in `check_setup.py` dosyası her şeyi denetler ve eksik olanı söyler.

## İlk çalıştırma

Repodaki örnek belgeseli ("Twelve Seconds") kendi bilgisayarında üretmek için README'deki komutlar:

```bash
cd skills/cinematic-film/scripts
python3 new_project.py ~/wright --example
python3 fetch_commons.py get --project ~/wright
python3 make_map.py --project ~/wright && python3 prep_assets.py --project ~/wright
python3 tts_say.py --project ~/wright && python3 split_takes.py --project ~/wright && python3 build_narration.py --project ~/wright
python3 render.py --project ~/wright --size 1280x720 --out out/draft.mp4 --audio audio/narration.m4a
```

README'ye göre 16 GB belleği olan bir dizüstünde 92 saniyelik film 1080p'de yaklaşık 6 dakikada çizilir. Kendi filmin için agent'ına konuyu ve süreyi söylemen yeterli.

## Bağlantılar

- Repo: https://github.com/Moh4696/cinematic-skill
- Issues: https://github.com/Moh4696/cinematic-skill/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-21-4 videosu için hazırlandı: https://www.youtube.com/shorts/2tahx9akWWA. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
