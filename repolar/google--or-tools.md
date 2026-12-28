---
repo: google/or-tools
url: https://github.com/google/or-tools
lisans: Apache-2.0
surum: v9.15 (2026-01-12)
readme_tarihi: 2026-06-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-27-6
ozet: Rota, çizelgeleme ve yerleştirme gibi problemlerde en iyi çözümü arayan Google'ın açık kaynak optimizasyon paketi.
---

# OR-Tools — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Haziran 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README kurulum komutu vermiyor, Google'ın belge sitesine yönlendiriyor. Aşağıdaki Python komutları o sitedeki kurulum sayfalarından (27 Aralık 2026'da bakıldı).

## Ne işe yarar

OR-Tools, çok sayıda olası çözüm içinden en iyisini arayan bir optimizasyon paketidir. Araç rotası, iş çizelgesi, kutu yerleştirme, atama ve ağ akışı gibi problemlerde kullanılır. İçinde CP-SAT kısıt çözücüsü, Glop ve PDLP doğrusal çözücüleri, gezgin satıcı ve araç rotalama algoritmaları var. C++ ile yazılmış; Python, C# ve Java ile de kullanılır. Lisansı Apache-2.0.

## Gereksinimler

- README'de denendiği yazan 64 bit sistemler: Ubuntu 18.04 LTS ve üstü, Xcode 9.x ile macOS Mojave, Visual Studio 2022 ile Windows.
- Python ile kullanmak için Python ve pip. Reponun örnek klasörü yeni projelerde Python 3.10 ya da üstünü öneriyor.
- Windows'ta Visual C++ Redistributable for Visual Studio 2022 (kurulum sayfası).

## Kurulum

macOS ve Linux:

```bash
python3 -m pip install ortools
```

Windows:

```bash
python -m pip install ortools
```

C++, C#, Java ve kaynaktan derleme (CMake ya da Bazel) için belge sitesindeki kurulum sayfasına bak.

## İlk çalıştırma

README ilk adım olarak "Get started" rehberini öneriyor. Rehberdeki `basic_example.py` programı iki değişkenli küçük bir doğrusal problemi çözer:

1. https://developers.google.com/optimization/introduction/python sayfasındaki tam programı `program.py` adıyla kaydet.
2. Dosyanın bulunduğu klasörde çalıştır:

```bash
python program.py
```

Rehbere göre sonuç `x = 1.0` ve `y = 1.0`.

Rota, çizelgeleme ve yerleştirme için hazır programlar reponun `examples` klasöründe.

## Sık takılınan yerler

- Önce problem türünü belirle (doğrusal, tam sayılı, kısıt, rota); her tür için ayrı çözücü ve ayrı rehber sayfası var.
- README Makefile desteğinin artık olmadığını söylüyor; aynı sayfada duran "Make (legacy)" başlığı yerine CMake ya da Bazel belgesini kullan.

## Bağlantılar

- Repo: https://github.com/google/or-tools
- Belgeler: https://developers.google.com/optimization/
- Kurulum: https://developers.google.com/optimization/introduction/installing
- Örnekler: https://github.com/google/or-tools/tree/main/examples
- Sürümler: https://github.com/google/or-tools/releases
- Issues: https://github.com/google/or-tools/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-27-6 videosu için hazırlandı: https://www.youtube.com/shorts/HXeXkcio39g. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
