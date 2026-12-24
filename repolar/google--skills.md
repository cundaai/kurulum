---
repo: google/skills
url: https://github.com/google/skills
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-22
dogrulama: denenmedi
bolum: 2026-W52-2
ozet: Google'ın kendi ürünleri ve Google Cloud için coding agent'lara kurulan resmî skill koleksiyonu.
---

# google/skills — kurulum ve ilk örnek

> **Bu belge, README'nin 22 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bu repo, Google ürünleri ve teknolojileri için hazırlanmış agent skill'lerini topluyor; çoğu Google Cloud üzerine. README'deki liste Google Cloud'a başlangıç, kimlik doğrulama ve yetkilendirme (IAM), çözüm mimarisi iş akışı, Google Cloud'da agent kurup yayına alma, AlloyDB ile hibrit arama, Pub/Sub ile olay güdümlü yapı, GKE üzerinde yapay zekâ iş yükleri ve kurumsal arama için RAG gibi başlıkları içeriyor. Bir de "Google Skill Finder" skill'i var. Skill'ler `npx skills` aracıyla kuruluyor; kurulumda hangi skill'lerin, hangi agent'lara, proje mi genel mi kapsamda kurulacağını seçiyorsun. Lisansı Apache 2.0.

## Gereksinimler

- Node.js (npm ve `npx` ile gelir; README: `npx` yoksa Node.js'i kur).
- Skill okuyabilen bir coding agent.
- Skill'lerin çoğu için bir Google Cloud hesabı ve projesi.

## Kurulum

```bash
npx skills add google/skills
```

Komut sorduğunda belirli skill'leri ya da hepsini, yapılandırılacak agent'ları ve kurulum kapsamını (proje ya da genel) seç.

Kurulu skill'leri son sürüme güncellemek için (eskimiş skill'leri silme seçeneği de sunar):

```bash
npx skills update
```

## İlk çalıştırma

1. Kurulumda Google Cloud'a başlangıç ("Getting started with Google Cloud") ve kimlik doğrulama (IAM) skill'lerini seç.
2. Agent'ından bu skill'lere dayanarak bir iş iste; örneğin projen için Google Cloud'da hangi servislerin gerektiğini çıkarmasını.
3. Hangi skill'i kullanacağını bilmiyorsan "Google Skill Finder" skill'ini kur.

README adım adım bir "ilk görev" örneği vermiyor; akış README'deki kurulum adımından ve skill listesinden çıkarıldı.

## Bağlantılar

- Repo: https://github.com/google/skills
- skills.sh sayfası: https://skills.sh/google/skills
- Issues: https://github.com/google/skills/issues
- Video: Haftanın Popüler Repoları, 21–23 Aralık 2026 bölümü (listenin 7. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-2 bölümü](../bolumler/2026-W52-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=LA3G4YNf04A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
