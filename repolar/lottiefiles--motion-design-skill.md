---
repo: LottieFiles/motion-design-skill
url: https://github.com/LottieFiles/motion-design-skill
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-11-17
dogrulama: denenmedi
bolum: trend-short/t2027-01-01-6
ozet: Coding agent'lara arayüz animasyonunda zamanlama, geçiş ve hareket ilkelerini öğreten skill.
---

# motion-design-skill — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Motion Design Skill, agent'ın animasyon kodu yazmadan önce zamanlamayı, easing'i, öğelerin sırasını ve hareketin vereceği duyguyu düşünmesini sağlar. Disney'in 12 animasyon ilkesinin arayüze uyarlanmış hâlini, giriş ve çıkış animasyonları ile başarı, hata ve yükleniyor durumları için hazır tarifleri içerir. CSS, Framer Motion, GSAP, Lottie ve Spring gibi sistemlerle kullanılabilir. Lisansı MIT.

## Gereksinimler

- `npx` (Node.js ile gelir)
- Skill destekleyen bir agent: README, Claude Code, Cursor, Codex ve GitHub Copilot dahil 40'tan fazla agent sayıyor

## Kurulum

```bash
npx skills add LottieFiles/motion-design-skill
```

İsteğe bağlı: MP4, GIF, WebM ya da Lottie dosyası üretmek istersen README, LottieFiles'ın ayrı bir hizmeti olan Creator MCP'yi öneriyor. Claude Code için:

```bash
claude mcp add --transport http --scope user creator-mcp https://creator.mcp.lottiefiles.com/mcp
```

Codex için:

```bash
codex mcp add creator-mcp --url https://creator.mcp.lottiefiles.com/mcp
```

## İlk çalıştırma

Skill, arayüz animasyonu üzerinde çalışırken devreye girer. README'deki örnek prompt'lar:

```
Add a playful entrance animation to these card components
```

```
Create a loading → success → error state transition for this form submit button
```

```
Review my animation code and suggest improvements based on motion design principles
```

## Bağlantılar

- Repo: https://github.com/LottieFiles/motion-design-skill
- Creator MCP belgesi: https://docs.lottiefiles.com/en/creator-mcp
- Desteklenen agent'lar: https://skills.sh
- Issues: https://github.com/LottieFiles/motion-design-skill/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-01-6 videosu için hazırlandı: https://www.youtube.com/shorts/dbybPMA2C4A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
