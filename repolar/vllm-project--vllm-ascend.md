---
repo: vllm-project/vllm-ascend
url: https://github.com/vllm-project/vllm-ascend
lisans: Apache-2.0
surum: v0.30.0.post2 (2026-12-08)
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-18-6
ozet: Model sunma motoru vLLM'i Huawei Ascend donanımında (Atlas serisi) çalıştıran, topluluğun geliştirdiği donanım plugin'i.
---

# vllm-ascend — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

vLLM Ascend, büyük dil modellerini sunmak için kullanılan vLLM'in Huawei Ascend donanımında çalışmasını sağlayan bir plugin. Topluluk tarafından geliştiriliyor ve vLLM projesinin GitHub hesabında duruyor. README'nin haber listesine göre son sürüm Aralık 2026'da çıkan v0.30.0.post2; önceki sürümlerde Ascend üzerinde büyük ölçekli Expert Parallelism (EP) dağıtımı da anlatılıyor. Bu plugin yalnız Ascend donanımı olanlar içindir; NVIDIA ekran kartında ya da sıradan bir bilgisayarda işe yaramaz.

## Gereksinimler

README'nin "Prerequisites" bölümünden:

- Donanım: Atlas 800I A2 serisi, Atlas 800I A3 serisi, Atlas 300I Duo, 950PR ve 950DT ürünleri.
- İşletim sistemi: Linux.
- Yazılım: Python 3.12; CANN 9.2.1 (Ascend HDK sürümü için CANN sürüm notlarına bak); PyTorch 2.13.0+cpu ve TorchNPU 2.13.0.post1+dev20261216; vllm-ascend ile aynı sürümde vLLM.

## Kurulum

README kurulum komutlarını kendisi yazmıyor; sürüm başına resmî belgelere yönlendiriyor. Önerilen sürüm ve belgeleri:

- v0.30.0.post2 (son kararlı sürüm) ve v0.30.0: QuickStart https://docs.vllm.ai/projects/ascend/en/v0.30.0/quick_start.html · Installation https://docs.vllm.ai/projects/ascend/en/v0.30.0/installation.html
- v0.23.0: QuickStart https://docs.vllm.ai/projects/ascend/en/v0.23.0/quick_start.html · Installation https://docs.vllm.ai/projects/ascend/en/v0.23.0/installation.html

Kurulumdan önce CANN, PyTorch ve TorchNPU sürümlerinin yukarıdaki listeyle birebir aynı olduğundan emin ol; vLLM ile vllm-ascend'in sürümleri de aynı olmalı.

## İlk çalıştırma

README bir ilk çalıştırma örneği vermiyor; ilk model sunma adımları yukarıdaki QuickStart belgesinde.

## Bağlantılar

- Repo: https://github.com/vllm-project/vllm-ascend
- Belgeler: https://docs.vllm.ai/projects/ascend
- Blog: https://vllm-ascend.github.io/blog/
- Sürümler: https://github.com/vllm-project/vllm-ascend/releases (son sürüm v0.30.0.post2, 8 Aralık 2026)
- Issues: https://github.com/vllm-project/vllm-ascend/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-18-6 videosu için hazırlandı: https://www.youtube.com/shorts/dFfOZvSHBdg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
