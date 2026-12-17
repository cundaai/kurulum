---
repo: google-research/harness2
url: https://github.com/google-research/harness2
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-10-14
dogrulama: denenmedi
bolum: trend-short/t2026-12-16-8
ozet: Model ağırlıklarına dokunmadan yapay zekâ agent'larının çevresindeki sistemi (prompt, araç, hafıza, orkestrasyon) görev sırasında deneyerek iyileştiren Google Research'ün açık kaynak araştırma framework'ü.
---

# harness2 — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

README'ye göre "harness", bir modelin agent gibi çalışmasını sağlayan çevre sistemdir: prompt'lar, araçlar, hafıza, skill'ler, orkestrasyon. Harness² (repo adı harness2) bu sistemi iyileştirmek için bir framework'tür ve model ağırlıklarını sabit tutar. İki düzeyde çalışır: görev düzeyinde değişiklik önerir, aynı görevde etkisini dener ve işe yarayanları birleştirerek harness'ı o görev için iyileştirir; üst düzeyde ise benimsenen harness'ları ve kanıtlı dersleri saklayıp sonraki görevlere taşır. README, üç profesyonel benchmark'ta (JobBench, LAB, WorkBuddy-Bench) temel harness'a göre iyileşme ölçtüklerini yazıyor. Bu bir araştırma kodu; günlük kullanıma hazır bir uygulama değil. Lisansı Apache-2.0.

## Gereksinimler

- Linux, Python 3.12 ve uv (README).
- Yerel demo için model anahtarı gerekmez.
- Modelli benchmark'lar için ayrıca Node.js 20 ya da yenisi, Google Cloud CLI ve benchmark bağımlılıkları; LAB için Pandoc ve Poppler, WorkBuddy-Bench için Docker. Modeller Vertex AI üzerinden ayarlanır. README'ye göre modelli çalıştırmalar API maliyeti doğurur.

## Kurulum

Repoyu klonla ve kök klasöründe README'deki komutları çalıştır:

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
```

Modelli benchmark'lar için ayarları kopyala, `.env` dosyasına kendi Vertex AI projeni ve model kimliklerini yaz, sonra oturum aç:

```bash
cp .env.example .env
# Edit .env with your Vertex AI project and model IDs.
gcloud auth application-default login
```

Model ayarları, başka kimlik doğrulama yolları ve Codex executor için reponun `docs/SETUP.md` belgesine bak.

## İlk çalıştırma

1. Anahtarsız yerel demo (README'ye göre iki recursion kipini gerçek Python çalıştırmalarıyla dener):

```bash
harness2-demo --output runs/demo --k 2
```

2. Modelli küçük bir deneme: README'deki örnek LAB benchmark'ını kurar, tek görev çalıştırır, sonucu değerlendirir ve raporlar.

```bash
harness2-setup lab
harness2-check --bench lab
harness2 --bench lab --k 1 --mode parallel \
  --only-domains antitrust-competition --max-tasks 1
harness2-judge --bench lab --k 1 --mode parallel
harness2-report --bench lab --k 1 --mode parallel
```

   Model çağırmadan görev seçimini görmek için `harness2` komutuna `--dry-run` ekle.

## Sık takılınan yerler

- Değerlendirme (`harness2-judge`) ve rapor (`harness2-report`) komutları, iyileştirme çalıştırmasıyla aynı benchmark, executor, alt küme, `--k`, `--mode` ve seed ile çalıştırılmalı (README).
- Her komutta tek benchmark seçilir; WorkBuddy kurulumdan sonraki her komutta `--subset office`, `--subset web` ya da `--subset code` alır (README).
- Maliyet: README küçük bir görev seçimiyle başlamayı öneriyor.

## Bağlantılar

- Repo: https://github.com/google-research/harness2
- Kurulum rehberi: https://github.com/google-research/harness2/blob/main/docs/SETUP.md
- Benchmark rehberleri: https://github.com/google-research/harness2/blob/main/docs/BENCHMARKS.md
- Issues: https://github.com/google-research/harness2/issues
- Lisans: Apache-2.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-16-8 videosu için hazırlandı: https://www.youtube.com/shorts/gY5vUZPBwA4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
