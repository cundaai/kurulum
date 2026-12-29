---
repo: librosa/librosa
url: https://github.com/librosa/librosa
lisans: ISC
surum: 1.1.0 (2026-12-14)
readme_tarihi: 2026-08-11
dogrulama: denenmedi
bolum: trend-short/t2026-12-28-3
ozet: Ses ve müzik kayıtlarında tempo, vuruş ve spektrogram gibi analizler yapan Python kütüphanesi.
---

# librosa — kurulum ve ilk örnek

> **Bu belge, README'nin 11 Ağustos 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

librosa, ses ve müzik sinyallerini işleyen bir Python kütüphanesidir. Müzikten bilgi çıkaran sistemler (music information retrieval) için temel algoritmaları ve araçları verir. Belgelerindeki başlangıç dersleri ses dosyası yüklemeyi, frekans analizini, temel frekansı, armoniyi, nota başlangıçlarını, ritmi ve tınıyı sırayla anlatır. Lisansı ISC.

## Gereksinimler

- Python ve `pip`, ya da conda. README en düşük Python sürümünü yazmıyor; PyPI sayfasına bak.

## Kurulum

PyPI'dan:

```
pip install librosa
```

conda ile:

```
conda install -c conda-forge librosa
```

## İlk çalıştırma

README bir kullanım örneği vermiyor; yalnız sürümün atıf bağlantısını yazdıran kısa bir parça var. Kurulumun çalıştığını bununla görebilirsin:

```python
import librosa
librosa.cite()
```

Tempo ve vuruş bulma için reponun "Rhythm analysis" dersine bak. Ders örnek bir kayıtla başlıyor:

```python
y, sr = librosa.loadx("sweetwaltz", duration=20.0)
```

Aynı ders nota başlangıçlarının gücünü çıkarır, sonra tempoyu ve vuruş yerlerini tahmin eder.

## Sık takılınan yerler

- İsteğe bağlı bağımlılıklar ve ileri kurulum README'de değil, belgelerdeki kurulum sayfasında.
- 1.x sürümüne geçiyorsan önce değişiklik listesini oku.
- Akademik çalışmada kullanacaksan README, kullandığın sürümü ve yöntemlerin özgün makalelerini kaynak göstermeni istiyor.

## Bağlantılar

- Repo: https://github.com/librosa/librosa
- Belgeler: https://librosa.org/doc/
- Dersler: https://librosa.org/doc/latest/auto_tutorials
- Değişiklik listesi: https://librosa.org/doc/latest/changelog.html
- PyPI: https://pypi.python.org/pypi/librosa

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-28-3 videosu için hazırlandı: https://www.youtube.com/shorts/1xM2k8k5D38. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
