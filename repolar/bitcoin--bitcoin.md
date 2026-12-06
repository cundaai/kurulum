---
repo: bitcoin/bitcoin
url: https://github.com/bitcoin/bitcoin
lisans: MIT
surum: v32.1 (2026-10-28)
readme_tarihi: 2025-06-19
dogrulama: denenmedi
bolum: trend-short/t2026-12-06-8
ozet: Bitcoin ağına bağlanıp blokları ve işlemleri tam doğrulayan, cüzdan ve isteğe bağlı grafik arayüz içeren Bitcoin Core yazılımının geliştirme reposu.
---

# bitcoin — kurulum ve ilk örnek

> **Bu belge, README'nin 19 Haziran 2025 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bitcoin Core, Bitcoin'in peer-to-peer ağına bağlanıp blokları ve işlemleri indiren ve baştan sona doğrulayan yazılım. İçinde bir cüzdan ve isteğe bağlı olarak derlenen bir grafik arayüz de var. Bu repo, README'nin deyişiyle Bitcoin Core'un "integration/staging tree"si, yani geliştirme ağacı: `master` dalı düzenli derlenip test ediliyor ama tamamen kararlı olduğu garanti edilmiyor; kararlı sürümler release dallarından etiketlerle çıkıyor. Grafik arayüzün geliştirmesi ayrı bir repoda (bitcoin-core/gui) yürüyor. Lisansı MIT.

## Gereksinimler

- Hazır sürüm için: işletim sistemine uygun Bitcoin Core indirmesi (bitcoincore.org).
- Kaynaktan derlemek için: README derleme ayrıntısını vermiyor, `doc/` klasöründeki `build-*.md` belgelerini gösteriyor; gereksinimler orada platforma göre yazılı.
- Tam doğrulama yapan bir düğüm blokların tamamını indirir; disk ve bant genişliği ihtiyacı için resmî belgelere bak (README bu konuda rakam vermiyor).

## Kurulum

README kurulum adımı anlatmıyor. Yönlendirdiği iki yol:

- Hemen kullanılabilir hazır sürüm: https://bitcoincore.org/en/download/
- Kaynaktan derleme: reponun `doc/` klasöründeki `build-*.md` belgeleri (her platform için ayrı dosya).

## İlk çalıştırma

README ilk çalıştırma örneği vermiyor. Hazır sürümü kurduktan sonra yazılım ağa bağlanıp blok zincirini indirmeye ve doğrulamaya başlar; ayrıntılı kullanım için `doc/` klasöründeki belgelere ve bitcoincore.org'a bak.

Geliştirmeye katkı vermek istiyorsan README, akışın `CONTRIBUTING.md`'de, geliştirici ipuçlarının `doc/developer-notes.md`'de olduğunu söylüyor; README'ye göre en büyük darboğaz test ve kod incelemesi, başkalarının pull request'lerini test ederek yardım istiyor.

## Bağlantılar

- Repo: https://github.com/bitcoin/bitcoin
- Site ve indirme: https://bitcoincore.org · https://bitcoincore.org/en/download/
- Sürümler: https://github.com/bitcoin/bitcoin/releases (son sürüm v32.1, 28 Ekim 2026)
- Grafik arayüz reposu: https://github.com/bitcoin-core/gui
- Issues: https://github.com/bitcoin/bitcoin/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-06-8 videosu için hazırlandı: https://www.youtube.com/shorts/ubU94_woKC0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
