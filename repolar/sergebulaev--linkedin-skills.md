---
repo: sergebulaev/linkedin-skills
url: https://github.com/sergebulaev/linkedin-skills
lisans: MIT
surum: v1.1.33 (2026-12-23)
readme_tarihi: 2026-12-04
dogrulama: denenmedi
bolum: trend-short/t2026-12-27-8
ozet: LinkedIn gönderisi, yorum ve cevap taslağı yazan 12 skill'lik Claude Code ve Codex paketi.
---

# linkedin-skills — kurulum ve ilk örnek

> **Bu belge, README'nin 4 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

linkedin-skills, LinkedIn için 12 skill içerir: gönderi yazma, yorum ve cevap taslağı, yayından önce denetim, yapay zekâ kokan kalıpları temizleme, yedi günlük içerik planı, profil düzenleme ve başka platformdaki içeriği LinkedIn'e uyarlama. Üslubunu kendi yazdıklarından öğrenir. Her skill önce taslak gösterir; onaylamadan bir şey yayınlanmaz. Lisansı MIT.

## Gereksinimler

- Claude Code, Codex, Claude masaüstü / web ya da SKILL.md okuyan başka bir agent.
- claude.ai ve Claude masaüstünde ücretli Claude planı ve açık code execution (README).
- İsteğe bağlı: gönderi ve yorumları kendiliğinden okumak için Apify, doğrudan yayınlamak için Publora, görsel üretmek için Pixfaro hesabı. Bunlar olmadan metni sen yapıştırırsın, taslağı da kendin paylaşırsın.

## Kurulum

Claude Code içinde:

```
/plugin marketplace add sergebulaev/linkedin-skills
/plugin install linkedin-skills@linkedin-skills
```

Codex CLI:

```bash
codex plugin marketplace add sergebulaev/linkedin-skills
codex plugin add linkedin-skills@linkedin-skills
```

SKILL.md okuyan herhangi bir agent:

```bash
npx skills add sergebulaev/linkedin-skills
```

Claude masaüstü ve web: **Customize → Plugins → Add marketplace → Add from a repository** yolunu izle, `sergebulaev/linkedin-skills` yapıştırıp eşitle, sonra plugin'i **Discover** sekmesinden ekle.

## İlk çalıştırma

Yeni bir konuşmada isteğini yaz (README örnekleri):

```text
Write me a LinkedIn post about why AI agencies are replacing traditional ones. Make it viral.
```

```text
Create a 7-day LinkedIn content plan. I'm a B2B SaaS founder targeting VPs of Marketing.
```

Repo'yu klonladıysan kurulumun ve bağlı hesapların durumunu şu komut gösterir:

```bash
python3 scripts/selftest.py
```

## Sık takılınan yerler

- Claude masaüstünde marketplace eşitlemek plugin'i yalnız **Discover** listesine koyar; plugin kartındaki **+** ile ayrıca kurman gerekir.
- Windows'ta düz klonlamada `.claude/skills/` içindeki sembolik bağlar metin dosyası olarak gelir ve skill'ler yüklenmez; Developer Mode ile `git config core.symlinks true` gerekir ya da plugin yolunu kullan.
- Apify, Publora ve Pixfaro ayrı hizmetlerdir; ücretsiz kullanımları sınırlıdır. Anahtarları `.env` dosyasında tut, repoya gönderme.
- README, Humanizer'ın yapay zekâ dedektörlerini geçme sözü vermediğini açıkça yazıyor.

## Bağlantılar

- Repo: https://github.com/sergebulaev/linkedin-skills
- Site: https://cccrafts.ai
- Sürümler: https://github.com/sergebulaev/linkedin-skills/releases
- Issues: https://github.com/sergebulaev/linkedin-skills/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-27-8 videosu için hazırlandı: https://www.youtube.com/shorts/qIA2H3AmZ10. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
