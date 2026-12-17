---
repo: openai/openai-cookbook
url: https://github.com/openai/openai-cookbook
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-11-03
dogrulama: denenmedi
bolum: 2026-W51-2
ozet: OpenAI API ile sık yapılan işler için örnek kodlar ve rehberler; çoğu Python ile yazılmış Jupyter defterleri.
---

# openai-cookbook — kurulum ve ilk örnek

> **Bu belge, README'nin 3 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenAI Cookbook, OpenAI API ile sık yapılan işler için örnek kodların ve rehberlerin toplandığı repodur. Örneklerin çoğu Python ile yazılmış Jupyter defterleridir; README'ye göre fikirler her dile uygulanabilir. Aynı içerik cookbook.openai.com sitesinde gezilebilir hâlde. Lisansı MIT.

## Gereksinimler

- Bir OpenAI hesabı ve API anahtarı (README). API kullanımı hesabındaki fiyatlandırmaya tabidir.
- Defterleri çalıştırmak için Python ve Jupyter (ya da defter açabilen bir editör).

## Kurulum

README bir kurulum adımı anlatmıyor; yalnız API anahtarının nasıl verileceğini söylüyor. Repoyu klonla ya da istediğin defteri siteden aç.

README'ye göre `OPENAI_API_KEY` adlı bir ortam değişkenine anahtarını yaz. Ya da repo kökünde bir `.env` dosyası oluştur; defterler onu okur:

```
OPENAI_API_KEY=<API_ANAHTARI>
```

Her defterin kendi bağımlılıkları defterin içinde yazar.

## İlk çalıştırma

1. https://cookbook.openai.com adresinde konuna uygun bir örnek seç.
2. Aynı defteri repoda bul, Jupyter'da aç ve hücreleri sırayla çalıştır.

README tek bir "ilk örnek" vermiyor; başlangıç noktası sitedeki dizindir.

## Bağlantılar

- Repo: https://github.com/openai/openai-cookbook
- Site: https://cookbook.openai.com
- İlgili kaynaklar: https://cookbook.openai.com/related_resources
- Issues: https://github.com/openai/openai-cookbook/issues
- Lisans: MIT

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-2 bölümü](../bolumler/2026-W51-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=e1xgP7voLEc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
