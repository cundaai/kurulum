---
repo: rohitg00/ai-engineering-from-scratch
url: https://github.com/rohitg00/ai-engineering-from-scratch
lisans: MIT
surum: v2026.12.1 (2026-12-06)
readme_tarihi: 2026-12-05
dogrulama: denenmedi
bolum: trend-short/t2026-12-09-5
ozet: Yapay zekâ mühendisliğini 20 aşama ve 542 derste, her konunun küçük sürümünü sıfırdan kod yazarak öğreten açık kaynak kurs.
---

# AI Engineering From Scratch — kurulum ve ilk örnek

> **Bu belge, README'nin 5 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

AI Engineering From Scratch, yapay zekâ mühendisliğini kod yazarak öğreten açık kaynak bir müfredattır: README'ye göre 20 aşamada 542 ders; Python, TypeScript, Rust, Julia ve Go. Her derste önce bir problemin küçük sürümünü kendin yazıp çalıştırırsın, sonra gerçek araçların aynı işi nerede yaptığını görürsün ve sonunda saklayacağın bir çıktı (örneğin agent'ın için bir skill dosyası) kalır. Dersler sitede okunabilir, bir coding agent ile ya da yerel kodla izlenebilir. README Türkçe dahil birçok dilde okunabiliyor. Lisansı MIT.

## Gereksinimler

- Kod yazabilmek (hangi dil olursa; Python yardımcı olur).
- Yerel kod için Python 3 ve git. Sonraki aşamalarda gereken araçları ön denetim betiği ayrıca söyler.

## Kurulum

```bash
git clone https://github.com/rohitg00/ai-engineering-from-scratch.git
cd ai-engineering-from-scratch
```

Kurmadan okumak istersen dersler sitede: https://aiengineeringfromscratch.com

## İlk çalıştırma

Ön denetim ve bağımlılıksız ilk ders (README "Run local code"):

```bash
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner
python3 phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py
```

README'ye göre ön denetim şimdi gerekenleri sonra gereken araçlardan ayırır ve her eksik için nedeni ve düzeltme komutunu yazar. `vectors.py` dersi, bir matrisin bir vektörle çarpımının sinir ağı katmanının içindeki işlem olduğunu göstererek biter.

## Bağlantılar

- Repo: https://github.com/rohitg00/ai-engineering-from-scratch
- Site: https://aiengineeringfromscratch.com
- Issues: https://github.com/rohitg00/ai-engineering-from-scratch/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-09-5 videosu için hazırlandı: https://www.youtube.com/shorts/uF5qKYBN-Oc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
