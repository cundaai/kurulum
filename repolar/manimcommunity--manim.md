---
repo: ManimCommunity/manim
url: https://github.com/ManimCommunity/manim
lisans: MIT
surum: v0.22.1 (2026-10-27)
readme_tarihi: 2026-02-22
dogrulama: denenmedi
bolum: trend-short/t2026-12-14-3
ozet: Matematik anlatan videoların animasyonlarını Python koduyla, kesin ve tekrarlanabilir biçimde üreten, topluluğun geliştirdiği framework.
---

# Manim (Community Edition) — kurulum ve ilk örnek

> **Bu belge, README'nin 22 Şubat 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Manim, açıklayıcı matematik videoları için bir animasyon motorudur: animasyonları programla, kesin biçimde üretirsin; 3Blue1Brown videolarındaki gibi. Bu repo topluluk sürümüdür (ManimCE): Grant Sanderson'ın 3b1b/manim reposundan ayrılmış, topluluk tarafından geliştirilir. README sürekli geliştirme, daha iyi belgeler ve daha etkin bir topluluk için bu sürümü öneriyor. Lisansı MIT.

## Gereksinimler

- Python (repo Python ile yazılmış).
- README'ye göre Manim kullanmadan önce kurulması gereken birkaç bağımlılık var; liste işletim sistemine göre belgelerde: https://docs.manim.community/en/stable/installation.html
- Önemli: bu adımlar yalnız topluluk sürümü içindir. 3b1b/manim ile bu sürümün kurulum adımlarını karıştırmak sorun çıkarır (README'deki uyarı).

## Kurulum

README yerel kurulum komutunu kendisi vermiyor; işletim sistemine göre belgelere yönlendiriyor: https://docs.manim.community/en/stable/installation.html

Kurmadan denemek için çevrim içi Jupyter ortamı: https://try.manim.community/

Docker isteyenler için topluluğun bakımını yaptığı `manimcommunity/manim` imajı var (https://hub.docker.com/r/manimcommunity/manim); kullanım adımları belgelerde: https://docs.manim.community/en/stable/installation/docker.html

## İlk çalıştırma

README'deki örnek sahneyi `example.py` adıyla kaydet:

```python
from manim import *


class SquareToCircle(Scene):
    def construct(self):
        circle = Circle()
        square = Square()
        square.flip(RIGHT)
        square.rotate(-3 * TAU / 8)
        circle.set_fill(PINK, opacity=0.5)

        self.play(Create(square))
        self.play(Transform(square, circle))
        self.play(FadeOut(square))
```

Sonra terminalde çalıştır:

```sh
manim -p -ql example.py SquareToCircle
```

Bilgisayarının video oynatıcısı açılır ve bir karenin daireye dönüştüğü kısa sahneyi oynatır. Daha fazla örnek repodaki `example_scenes` klasöründe ve resmî galeride. JupyterLab ya da klasik Jupyter defterlerinde `%%manim` IPython magic komutuyla da kullanılabilir.

## Sık takılınan yerler

- Topluluk sürümüyle 3b1b/manim farklı projelerdir; hangisini kuracağına karar vermeden önce belgelerdeki "Why are there different versions of Manim" sayfasını oku: https://docs.manim.community/en/stable/faq/installation.html#why-are-there-different-versions-of-manim

## Bağlantılar

- Repo: https://github.com/ManimCommunity/manim
- Site: https://www.manim.community
- Belgeler: https://docs.manim.community/en/stable/
- Örnek galerisi: https://docs.manim.community/en/stable/examples.html
- Sürümler: https://github.com/ManimCommunity/manim/releases (son sürüm v0.22.1, 27 Ekim 2026)
- Issues: https://github.com/ManimCommunity/manim/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-14-3 videosu için hazırlandı: https://www.youtube.com/shorts/pf_CnfJ7XHw. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
