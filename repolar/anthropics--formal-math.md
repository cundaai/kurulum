---
repo: anthropics/formal-math
url: https://github.com/anthropics/formal-math
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-02
dogrulama: denenmedi
bolum: 2026-W49
ozet: Anthropic'in yayımladığı, Lean 4 ile makinede denetlenmiş matematik ve bilgisayar bilimi ispatlarının toplandığı repo.
---

# formal-math — kurulum ve ilk örnek

> **Bu belge, README'nin 2 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

formal-math, Anthropic'in yayımladığı Lean 4 formalizasyonlarını (bilgisayarın adım adım denetlediği ispatları) bir araya getirir. Bu bir uygulama ya da kütüphane değil; her alt klasör kendi başına bir Lake projesi. README'deki tabloya göre projeler:

- `zeta23/`: Riemann zeta fonksiyonunun sıfırlarının üçte ikisinden fazlasının basit olduğu ve kritik doğru üzerinde bulunduğu (Alpöge–Furman makalesi).
- `3sum-apsp/`: 3SUM, (min,+) çarpımı ve APSP için word RAM üzerinde yeni üst sınırlar (Alman–Vassilevska Williams makalesi).
- `eth/`: Exponential Time Hypothesis'i çürüten bir sonuç (makalesi klasörde, yazar Claude).
- `vp-vnp/`: VP ≠ VNP sonucu (makalesi klasörde, yazar Claude).
- `lattices/`: lattice problemleri ve lattice tabanlı kriptografi üzerine dört makalenin ana teoremleri (makaleleri klasörde, yazar Claude).
- `isp-hilbert-spaces/`: ayrılabilir karmaşık Hilbert uzayında invariant subspace probleminin olumsuz cevabı (makalesi klasörde, yazar Claude).

Projeler Palomar kayıt sisteminin şablonuna göre düzenlenmiş: kök klasörde `Challenge.lean` (teoremlerin ifadesi), `Solution.lean` (ispat), `comparator.json` ve `formalization.yaml`. Lisansı Apache-2.0.

## Gereksinimler

Ana README bir gereksinim listesi vermiyor. README'den çıkanlar:

- Lean 4 ve Lake (Lean'in derleme aracı). Her proje kendi Lean sürümünü `lean-toolchain` dosyasıyla sabitler; README'deki tabloya göre sürümler `leanprover/lean4:v4.33.0-rc2` ile `v4.34.1` arasında.
- Mathlib: her projede ayrı sürüme sabit (tabloda `v4.33.0-rc2`, `v4.33.1`, `v4.34.1` ya da belirli commit'ler).
- Ayrıntılı gereksinimler her alt klasörün kendi README'sinde.

## Kurulum

**Ana README kurulum anlatmıyor.** README'ye göre her alt klasörün kendi README'si ve derleme talimatı var; derleme o alt klasörün içinden yapılır ("build from inside the subdirectory"). Bu yüzden ana README'den aktarılacak bir kurulum komutu yok.

Yapılacak:

1. Repoyu bilgisayarına al (GitHub sayfasındaki Code düğmesi).
2. İncelemek istediğin projenin klasörüne gir (örneğin `zeta23/`) ve o klasörün README'sindeki talimatı izle.
3. README'ye göre bir projenin geçmesi için, sabitlenmiş Lean sürümüyle `lake build` komutunun hatasız bitmesi ve güvenilen ifade dosyaları (`Challenge.lean`, `Challenge/<Topic>.lean`) dışında hiç `sorry` kalmaması gerekir.

Lean 4 ve Lake'in kendi kurulumu için Lean'in resmî belgelerine bak: https://lean-lang.org

## İlk çalıştırma

README'nin verdiği tek yerel komut, bir projenin Palomar kabul denetimini çalıştırmak için. Proje klasöründe (README'deki biçimiyle):

```bash
cd <project> && bash ../.github/scripts/comparator-check.sh
```

README'ye göre bu denetim `leanprover/comparator`, sürümü eşleşen `lean4export`, bağımsız `nanoda` çekirdeği ve `landrun` sandbox'ını kullanır; projenin tanımladığı her comparator yapılandırması için `Your solution is okay!` yazdırırsa proje kabul edilir. Bu araçların nasıl kurulacağını ana README anlatmıyor; ayrıntılar `.github/scripts/comparator-check.sh` dosyasında ve Palomar kayıt sisteminin belgelerinde.

Okumak için en kolay başlangıç: bir projenin `Challenge.lean` dosyası (kanıtlanan teoremlerin ifadesi) ve klasördeki makale (`paper.pdf`).

## Sık takılınan yerler

- Derlemeyi repo kökünden değil, projenin kendi klasöründen yap; her projenin Lean ve Mathlib sürümü farklı (README).
- `lattices/` şimdilik Palomar'a gönderilmiyor: `formalization.yaml` dosyası yok ve CI onu yalnız elle başlatılan çalıştırmada, kendi araç sürümleriyle (`.github/pins/lattices.env`) denetliyor (README).

## Bağlantılar

- Repo: https://github.com/anthropics/formal-math
- Palomar kayıt sistemi: https://palomar-registry.org/ · https://github.com/PalomarRegistry
- Comparator aracı: https://github.com/leanprover/comparator
- Lean: https://lean-lang.org
- Sürümler: repoda sürüm etiketi yok
- Issues: https://github.com/anthropics/formal-math/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 6 Aralık 2026 bölümü (listenin 2. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49 bölümü](../bolumler/2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Y82whhqAo7k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
