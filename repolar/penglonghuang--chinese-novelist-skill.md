---
repo: PenglongHuang/chinese-novelist-skill
url: https://github.com/PenglongHuang/chinese-novelist-skill
lisans: MIT
surum: v2.4.0 (2026-11-24)
readme_tarihi: 2026-12-04
dogrulama: denenmedi
bolum: trend-short/t2026-12-18-10
ozet: Coding agent'lara sorularla karakter ve taslak belirleyip 10–50 bölümlük Çince roman yazdıran açık kaynak skill.
---

# chinese-novelist-skill — kurulum ve ilk örnek

> **Bu belge, README'nin 4 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README Çince yazılmış; aşağıdaki anlatım README'nin "快速开始" (hızlı başlangıç) ve özellik bölümlerinin Türkçesidir. Komutlar olduğu gibi aktarıldı.

## Ne işe yarar

chinese-novelist, bir agent'a sıfırdan 10–50 bölümlük tam bir Çince roman yazdıran bir skill. README'deki özelliklere göre: üç katmanlı soru-cevapla karakterleri ve taslağı belirler (soruları atlayabilir ya da rastgele ürettirebilirsin), tür, bakış açısı ve üslup tercihlerini hatırlar, yarıda kalırsa kaldığı yerden sürdürür, bölümleri sırayla, alt agent'larla paralel ya da Agent Teams ile yazar, her bölümü tutarlılık ve anlatım için okur, sözcük sayısını script'le denetleyip yetmeyeni düzeltir. Yazım sürerken ilerlemeyi ve metni gösteren yerel, salt okunur bir "kitaplık" arayüzü kendiliğinden açılır. Metin Çince üretilir.

## Gereksinimler

- README'nin saydığı agent'lardan biri: Claude Code, Codex CLI, Gemini CLI, Cursor, Windsurf, Trae, CodeBuddy, Qwen Code, iFlow CLI, Aider, OpenCode, WorkBuddy ve benzerleri.
- `npx` için Node.js.
- Uzun romanlar çok token harcar; README bunu söyleyip bir sponsorun API hizmetini öneriyor. Bu belge herhangi bir hizmeti önermez; kendi agent aboneliğin ya da API anahtarınla çalışır.

## Kurulum

README'deki tek komut:

```bash
npx skills add PenglongHuang/chinese-novelist-skill
```

## İlk çalıştırma

Kurduktan sonra agent'ına README'deki cümleyi yaz ("chinese-novelist ile bana bir roman yaz"):

```
使用 chinese-novelist 帮我写一部小说
```

README'ye göre akış dört aşamalı: soru-cevap, planı onaylama, yazım ve son denetim. Dosyalar çalışma klasöründe `.chinese-novelist/` altında tutulur: tercihler (`user-preferences.json`, projeler arasında ortak) ve her roman için ayrı bir klasörde taslak, karakter dosyası, yazım planı, üslup temeli, bölüm özetleri ve her bölüm ayrı bir Markdown dosyası.

## Bağlantılar

- Repo: https://github.com/PenglongHuang/chinese-novelist-skill
- Sürümler: https://github.com/PenglongHuang/chinese-novelist-skill/releases (son sürüm v2.4.0, 24 Kasım 2026)
- Issues: https://github.com/PenglongHuang/chinese-novelist-skill/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-18-10 videosu için hazırlandı: https://www.youtube.com/shorts/P8vKZKLzQUc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
