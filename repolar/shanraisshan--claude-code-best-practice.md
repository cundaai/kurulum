---
repo: shanraisshan/claude-code-best-practice
url: https://github.com/shanraisshan/claude-code-best-practice
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-16
dogrulama: denenmedi
bolum: trend-short/t2026-12-17-5
ozet: Claude Code'un agent, komut, skill ve hook yapı taşlarını ders gibi anlatan, örnek iş akışları ve derlenmiş ipuçları içeren açık kaynak rehber.
---

# Claude Code Best Practice — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

claude-code-best-practice, Claude Code'u sohbet botu gibi değil, yapı taşlarıyla kurulmuş bir iş akışı olarak kullanmayı anlatan bir rehber. README kendini önce bir kurs gibi okunacak başvuru kaynağı olarak tanıtıyor: agent, komut (command), skill ve hook kavramları; Research → Plan → Execute → Review → Ship düzeninde toplanan geliştirme iş akışları; skill ve agent derlemeleri; Claude ekibinden ve topluluktan kaynaklı ipuçları ("Tips and tricks" bölümü, README başlığında 84). Çalışan örnek olarak komut → agent → skill zincirini gösteren bir orkestrasyon akışı içeriyor. Lisansı MIT.

## Gereksinimler

- Claude Code (repodaki komut ve agent örneklerini çalıştırmak için).
- Okumak için yalnız bir tarayıcı yeter; README'nin ilk önerisi de repoyu önce bir ders gibi okumak.

## Kurulum

README bir kurulum komutu vermiyor; bu bir yazılım paketi değil, okunacak ve örnekleri denenecek bir başvuru reposu. README'nin "How to Use" bölümü adım adım şunu öneriyor:

1. Repoyu bir iş akışı ya da skill olarak değil, bir kurs olarak oku.
2. Claude'u sohbet botu gibi kullanma; agent, komut, skill ve hook yapı taşlarını öğrenip kendi iş akışını kur.
3. Komut → agent → skill akışının tamamını görmek için `/weather-orchestrator` komutunu çalıştır (ayrıntı repodaki orchestration-workflow/orchestration-workflow.md).

Örnek komutu denemek için repoyu kendi bilgisayarına almak gerekir; README klonlama komutunu ayrıca yazmıyor (GitHub sayfasındaki Code düğmesi adresi verir).

## İlk çalıştırma

README'nin önerdiği ilk deneme, repo klasöründe Claude Code açıkken:

```text
/weather-orchestrator
```

Sonraki adımlar (README "How to Use"):

- Çalışırken özel hook seslerini dinle; uygulaması ayrı bir repoda: https://github.com/shanraisshan/claude-code-hooks. Agent Teams gibi öbür örnekler bu reponun `implementation/` klasöründe.
- "Hot" tablosundaki ileri konuları ve uygulamalarını incele; örneğin Ralph Wiggum kendi kendini geliştiren döngüsü klonlanabilir tam bir repo: https://github.com/shanraisshan/ralph-wiggum-self-evolving-loop
- Claude'u kendi projende "Tips and tricks" bölümüne yönlendir ve düzenleme önermesini iste, özellikle `CLAUDE.md` dosyanın yapısı için.

## Bağlantılar

- Repo: https://github.com/shanraisshan/claude-code-best-practice
- Orkestrasyon örneği: https://github.com/shanraisshan/claude-code-best-practice/blob/main/orchestration-workflow/orchestration-workflow.md
- Claude Code belgeleri: https://code.claude.com/docs
- Issues: https://github.com/shanraisshan/claude-code-best-practice/issues
- Video: Haftanın Popüler Repoları, 17 Aralık 2026 tek repoluk Short

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-17-5 videosu için hazırlandı: https://www.youtube.com/shorts/M1TFObyAO-g. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
