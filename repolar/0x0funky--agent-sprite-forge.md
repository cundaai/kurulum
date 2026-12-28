---
repo: 0x0funky/agent-sprite-forge
url: https://github.com/0x0funky/agent-sprite-forge
lisans: MIT
surum: v1.0.2 (2026-12-26)
readme_tarihi: 2026-12-25
dogrulama: denenmedi
bolum: trend-short/t2026-12-27-5
ozet: Yazılı tariften 2D oyun karakteri, animasyon seti ve harita üreten agent skill'leri.
---

# agent-sprite-forge — kurulum ve ilk örnek

> **Bu belge, README'nin 25 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Agent Sprite Forge, bir isteği 2D oyun görseline çeviren skill paketidir. Önce karakterin tek bir ana görseli üretilir; onayladığında bu görselden bekleme, yürüme, koşma, saldırı, zıplama ve hasar alma gibi hareketler çıkarılır, döngüye alınır ve Godot, Aseprite ya da web oyunu için paketlenir. 1.0 sürümüyle tarayıcıda oynanabilen oyunlar da üretebiliyor. Claude Code, Codex, Grok ve Antigravity ile çalışır. Lisansı MIT.

## Gereksinimler

- Python 3.10+ ile numpy, Pillow ve scipy.
- Video, sprite seti ve paketleme için `PATH` içinde ffmpeg 5.1+ (libvpx-vp9 ve libx264 ile).
- Görsel ve video üretimi için bunlardan biri: OpenAI, Gemini, xAI, BytePlus ya da fal.ai API anahtarı; ya da oturum açılmış Codex CLI, Antigravity CLI (yalnız görsel) veya Grok CLI. Üretim sağlayıcının ücretine ya da kotasına bağlıdır.
- Derinlikli oyun sahneleri için ayrıca Blender 4.2+ ve Chrome, Edge ya da Chromium.

## Kurulum

Claude Code (plugin):

```bash
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

Codex:

```bash
git clone https://github.com/0x0funky/agent-sprite-forge.git
cd agent-sprite-forge
python -m pip install -r requirements.txt
python tools/install_skills.py --apply --host codex
```

Aynı klasörden Grok için `python tools/install_skills.py --apply --host grok`, Antigravity CLI (1.5.16 ya da üstü) için `python tools/install_skills.py --apply --host agents`. Skill'lerin yüklenmesi için yeni bir agent oturumu başlat.

## İlk çalıştırma

1. Ana görseli iste:

```text
Use $generate2dsprite to make a master still of Aria, a young swordswoman hero: short dark hair, a teal hooded cloak, a long red scarf and one steel sword. Side view, facing right, HD.
```

2. Agent denemeleri gösterir; birini onayla ve hareketleri iste:

```text
Use $video2dsprite to animate the approved Aria master: idle, walk, run, attack, jump and hurt. Package them for Godot and the web.
```

## Sık takılınan yerler

- Harcama için kendiliğinden bir üst sınır yok; `--budget-usd` ya da `--max-calls` ile sen koyarsın. Her çağrı projedeki `.forge/ledger.jsonl` dosyasına yazılır.
- API anahtarları ortam değişkeninden ya da kullanıcı ayar klasöründeki `agent-sprite-forge/config.json` dosyasından okunur; proje klasörüne koyma.
- API anahtarı yoksa oturum açılmış Codex, Antigravity ya da Grok CLI kullanılır.
- Kurulu kopyanın değişip değişmediğini görmek için `python tools/install_skills.py --check --host codex`.

## Bağlantılar

- Repo: https://github.com/0x0funky/agent-sprite-forge
- Sürümler: https://github.com/0x0funky/agent-sprite-forge/releases
- Issues: https://github.com/0x0funky/agent-sprite-forge/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-27-5 videosu için hazırlandı: https://www.youtube.com/shorts/fWjH8EFmKCI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
