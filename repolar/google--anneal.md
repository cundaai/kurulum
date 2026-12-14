---
repo: google/anneal
url: https://github.com/google/anneal
lisans: Apache-2.0
surum: ci-engine-17bc6931ce5d (2026-12-12)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-13-4
ozet: Rust programlarının (unsafe kod dahil) belirtilen davranışa uyduğunu Lean 4 kanıtlarıyla denetleyen, alfa aşamasındaki formal doğrulama aracı.
---

# Anneal — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Anneal, Rust için bir formal doğrulayıcı. Rust'ın "derleniyorsa çalışır" sözünü güvenli Rust'ın ötesine (unsafe Rust'a) ve bellek güvenliğinin ötesine (başka doğruluk özelliklerine) taşımayı amaçlar. Üç şey ister: programın, programın beklenen davranışının tarifi (specification) ve programın bu tarife uyduğunun kanıtı. Anneal bunları birbirine karşı denetler ve neyin kanıtlandığını, neyin varsayıldığını ve neyin doğru olmadığını gösteren okunur bir makbuz üretir. Kanıtlar Lean 4 ile yazılır. Lisansı Apache-2.0.

## Gereksinimler

- Rust ve Cargo (araç `cargo anneal` komutuyla çalışır).
- Lean 4 araç zinciri; README ayrıntıyı alfa rehberine bırakıyor.
- README'ye göre Linux'ta Lean elaborasyonu `bwrap` ya da Landlock+seccomp ile kum havuzunda çalışır.

## Kurulum

README kurulum adımlarını kendisi anlatmıyor; kurulum ve ilk kullanım için reponun alfa rehberine yönlendiriyor: https://github.com/google/anneal/blob/main/docs/alpha.md

README'de yalnız agent skill'i için kurulum komutu var. Anneal araç zincirini kurmadan paketle gelen `cargo-anneal` `SKILL.md` dosyasını yazdırmak için `cargo anneal skill`, bütün skill'leri listelemek için `cargo anneal skill list`. GitHub CLI'ın deneysel `gh skill` özelliğiyle skill'i bir proje reposuna kurmak için `ANNEAL_REV`'e açık bir sürüm etiketi ya da commit ver:

```sh
gh skill install google/anneal \
  trusted/cargo-anneal/skills/cargo-anneal/SKILL.md \
  --agent codex --scope project --pin "${ANNEAL_REV:?set the source revision}"
```

## İlk çalıştırma

README adım adım bir ilk çalıştırma vermiyor. Yaklaşımı anlatan örnek, sıfıra bölmede panik yapan `strict_div` ile sıfırda tanımsız davranışa yol açan `unsafe fn unchecked_div_exact` karşılaştırması: güvenli kodda tip sistemi bellek güvenliğini garanti eder, unsafe kodda ise koşulu sağladığını kanıtlamak gerekir. İlk projeyi kurmak için alfa rehberini izle.

## Sık takılınan yerler

- README açıkça uyarıyor: Anneal alfa kalitesinde ve hızla gelişiyor; henüz program doğruluğu için güvenilir bir kahin değil, ama hata bulmak için yararlı.

## Bağlantılar

- Repo: https://github.com/google/anneal
- Site: https://anneal.rs
- Alfa rehberi: https://github.com/google/anneal/blob/main/docs/alpha.md
- Skill dizini: https://github.com/google/anneal/tree/main/skills
- Issues: https://github.com/google/anneal/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-13-4 videosu için hazırlandı: https://www.youtube.com/shorts/wEYZ7_bSs2E. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
