---
repo: constantterm/gln
url: https://github.com/constantterm/gln
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-29
dogrulama: denenmedi
bolum: trend-short/t2027-01-01-7
ozet: Langlands karşılıklılığı ve Riemann hipotezi gibi problemler için ispat iddiaları içeren, Lean ile yazılmış imzasız repo.
---

# gln — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

gln, Lean ile yazılmış bir matematik ispatı kütüphanesi. Kısa README'si, sayı cisimleri üzerinde GL(n) için Langlands karşılıklılığı, Ramanujan, Selberg, büyük Riemann hipotezi ve başka sonuçların `Challenge.lean` dosyasında bulunduğunu söylüyor. Yazarı belirtilmemiş ("anonymous"). Lisansı Apache-2.0.

**Bu sonuçlar matematikçilerce incelenip kabul edilmiş değil.** MIT'den Andrew V. Sutherland'ın bağımsız denetim sayfasında 31 Aralık 2026 itibarıyla 8 denetimin 6'sı geçti, 2'si sonuç vermedi, reddedilen yok. Aynı sayfa şunu da belirtiyor: denetlenen cümlelerin, adlarının söylediği şeyi gerçekten söyleyip söylemediği ayrı bir soru ve bu denetimler onu cevaplamıyor.

## Gereksinimler

- README gereksinim yazmıyor.
- Repodaki `lean-toolchain` dosyası `leanprover/lean4:v4.34.1` sürümünü gösteriyor; kütüphane Mathlib'e dayanıyor.
- Kütüphane çok büyük: denetim sayfasına göre 129.496 Lean dosyası, yaklaşık 18 milyon satır.

## Kurulum

README kurulum anlatmıyor ve komut içermiyor; bu yüzden buraya komut yazmadık. Repoda Lean projelerinin olağan dosyaları (`lakefile.toml`, `lake-manifest.json`, `lean-toolchain`) var. Lean'in kendi kurulum belgesi aşağıdaki bağlantılarda.

## İlk çalıştırma

README bir çalıştırma örneği vermiyor. İncelemek için sıra önerisi:

1. README'yi oku; hangi sonuçların iddia edildiğini tek paragrafta sayıyor.
2. `Challenge.lean` dosyasını tarayıcıda aç; iddia edilen cümleler burada.
3. Denetimin durumuna ve kütüphaneyi derlemeden denetleme dosyalarına MIT sayfasından bak.

## Bağlantılar

- Repo: https://github.com/constantterm/gln
- İddia edilen cümleler: https://github.com/constantterm/gln/blob/main/Challenge.lean
- Bağımsız denetim sayfası (MIT): https://math.mit.edu/~drew/gln/
- Lean kurulumu: https://lean-lang.org/install/
- Issues: https://github.com/constantterm/gln/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-01-7 videosu için hazırlandı: https://www.youtube.com/shorts/uYCoURW9fjY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
