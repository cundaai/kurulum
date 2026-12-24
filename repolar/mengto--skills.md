---
repo: MengTo/Skills
url: https://github.com/MengTo/Skills
lisans: MIT
surum: bw (2026-12-01)
readme_tarihi: 2026-12-21
dogrulama: denenmedi
bolum: 2026-W52-2
ozet: DesignCode'un kurucusu Meng To'nun açılış sayfaları, Three.js sahneleri, oyunlar ve videolar için coding agent'lara verilen açık kaynak skill koleksiyonu.
---

# MengTo/Skills — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bu repo, DesignCode'da yapay zekâ araçlarıyla uygulama ve oyun yapmayı öğreten Meng To'nun kendi açılış sayfalarından, oyunlarından ve filmlerinden çıkardığı skill'leri topluyor. Her skill bir `SKILL.md` dosyası; README'nin dediği gibi, bağlantısını yapmak istediğin sayfa ya da sahneyle birlikte Codex, Claude Code ya da Cursor'a veriyorsun. Klasörler konulara ayrılmış: `web-design` (açılış sayfası, fiyat sayfası, GSAP, Three.js, Tailwind CSS…), `3d` (su, gökyüzü, sanal tur gibi Three.js sahneleri), `game-development` ve `game-combat` (boss dövüşleri, prosedürel zindanlar, piksel oyunlar, büyü efektleri), `illustration` (illüstrasyon stilleri), `video-editing` (YouTube eğitimi planlama, uzun videodan Short çıkarma), `ui` ve `workflow`. Birçok skill'in yanında bir `demo/index.html` ve aynı sonucu yeniden üretmek için `PROMPT.md` var. Lisansı MIT.

## Gereksinimler

- Skill okuyabilen bir coding agent: README Codex, Claude Code ve Cursor'u sayıyor.
- Web ve 3B skill'leri için tarayıcıda çalışan bir proje (skill'ler HTML, CSS, JavaScript ve Three.js üzerine).

## Kurulum

README tek bir kurulum komutu vermiyor. Kullanım şekli: istediğin skill'in `SKILL.md` dosyasının bağlantısını agent'ına ver. Tüm dosyaları yerelde istersen repoyu klonla:

```bash
git clone https://github.com/MengTo/Skills.git
```

Bazı setlerin kendi kurulum sayfası var: üç oyun skill'i için RAIN-HOLLOW.md ("Install all three and replay the fight"), beş Three.js skill'i için ROOM-07.md ("install all five skills together"). Bu iki sayfayı README'den aç ve oradaki adımları izle.

Her skill klasörünün düzeni (README):

```txt
agent-skills/<category>/<skill-name>/
  SKILL.md            # required: frontmatter + workflow
  REFERENCES.md       # optional: links only
  ARTICLE.md          # optional: long-form explanation
  assets/             # optional: images, templates, examples
  scripts/            # optional: helper scripts
  demo/               # optional: visual or interaction proof
    index.html         # standalone HTML, CSS, and JavaScript
    PROMPT.md          # exact recreation and remix prompts
    assets/            # local demo assets when required
```

## İlk çalıştırma

1. README'deki listeden bir skill seç; örneğin `agent-skills/web-design/landing-page/SKILL.md`.
2. Agent'ına o dosyanın bağlantısını ve yapmak istediğin sayfayı anlatan bir prompt ver.
3. Skill'in `demo/` klasörü varsa `index.html` dosyasını tarayıcıda açıp beklenen sonucu gör; `PROMPT.md` aynı demoyu yeniden üretmek ve değiştirmek için kullanılan prompt'ları içerir.

README adım adım bir "ilk görev" örneği vermiyor; akış README'nin kullanım cümlesinden ve klasör düzeninden çıkarıldı.

## Bağlantılar

- Repo: https://github.com/MengTo/Skills
- DesignCode: https://designcode.io
- Rain Hollow skill'leri: https://github.com/MengTo/Skills/blob/main/RAIN-HOLLOW.md
- Room 07 skill'leri: https://github.com/MengTo/Skills/blob/main/ROOM-07.md
- Issues: https://github.com/MengTo/Skills/issues
- Video: Haftanın Popüler Repoları, 21–23 Aralık 2026 bölümü (listenin 3. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-2 bölümü](../bolumler/2026-W52-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=LA3G4YNf04A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
