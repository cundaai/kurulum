---
repo: SWE-agent/mini-swe-agent
url: https://github.com/SWE-agent/mini-swe-agent
lisans: MIT
surum: v2.4.6 (2026-07-23)
readme_tarihi: 2026-06-13
dogrulama: denenmedi
bolum: 2026-W49-3
ozet: SWE-bench ekibinin yaklaşık 100 satırlık, yalnız bash kullanan coding agent'ı; komut satırından GitHub issue'su çözer ya da kod görevlerinde yardım eder.
---

# mini-swe-agent — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Haziran 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

mini-swe-agent, SWE-bench ve SWE-agent'ı yapan Princeton ve Stanford ekibinin "agent'ımız 100 kat daha basit olsa da neredeyse aynı işi görür mü?" sorusuna cevabı. Agent sınıfı yaklaşık 100 satır Python; bash dışında tool'u yok, model tool-calling arayüzünü bile kullanmak zorunda değil, bu yüzden her modelle çalışır. Her adım `subprocess.run` ile bağımsız çalışır ve geçmiş tamamen doğrusal tutulur; hata ayıklamak ve sandbox içinde (docker/podman, singularity/apptainer, bubblewrap, contree) çalıştırmak kolaylaşır. Modellere litellm, openrouter, portkey ve benzerleri üzerinden bağlanır. README'ye göre SWE-bench verified'da %74'ün üzerinde puan alıyor. Komut satırı aracı (`mini`), toplu çalıştırma (batch inference), trajectory tarayıcısı ve Python bağlamaları var. Lisansı MIT.

README'nin uyarısı: bu, mini-swe-agent'ın 2. sürümü; 1. sürümden geçiyorsan migration guide'a, eski sürüm için `v1` dalına bak.

## Gereksinimler

- Python ve `pip`. README sürüm vermiyor; paket tanımı (`pyproject.toml`) Python 3.10 ve üstünü istiyor.
- Kurmadan denemek için `uv` ya da `pipx` (README'nin ilk seçeneği bunları `pip` ile kuruyor).
- Bir dil modeli erişimi: README model ayarını anlatmıyor; belgelerdeki hızlı başlangıca göre `mini` ilk çalıştırmada model ayar sihirbazını açıyor ve model adında sağlayıcı yazılmalı (ör. `anthropic/...`). API anahtarını kendi sağlayıcından alırsın; örnek anahtar kullanma.

## Kurulum

README üç yol veriyor.

**1. yol:** Yalnız komut satırı aracını denemek (paket isimsiz bir sanal ortama kurulur):

```bash
pip install uv && uvx mini-swe-agent
# or
pip install pipx && pipx ensurepath && pipx run mini-swe-agent
```

**2. yol:** Komut satırı aracını ve Python bağlamalarını bulunduğun ortama kurmak:

```bash
pip install mini-swe-agent
mini  # run the CLI
```

**3. yol:** Kaynaktan kurulum (geliştirici kurulumu):

```bash
git clone https://github.com/SWE-agent/mini-swe-agent.git
cd mini-swe-agent && pip install -e .
mini  # run the CLI
```

## İlk çalıştırma

1. Kurduktan sonra komut satırı aracını başlat:

```bash
mini  # run the CLI
```

2. Belgelerdeki hızlı başlangıca göre ilk çalıştırmada model ayar sihirbazı açılır; burada modeli ve API anahtarını (`<API_ANAHTARI>`) girersin. Sihirbazı kaçırdıysan belgeler `mini-extra config setup` komutunu gösteriyor.
3. Görevi yaz. Belgelerdeki örnek prompt'lardan biri: "Implement a Sudoku solver in python in the `sudoku` folder. Make sure the codebase is modular and well tested with pytest."

Python'dan kullanmak için README'deki kısa örnek (model adını kendin verirsin):

```python
agent = DefaultAgent(
    LitellmModel(model_name=...),
    LocalEnvironment(),
)
agent.run("Write a sudoku game")
```

README adım adım bir ilk görev anlatmıyor; 2. ve 3. adımlar README'nin bağlantı verdiği hızlı başlangıç belgesinden alındı.

## Bağlantılar

- Repo: https://github.com/SWE-agent/mini-swe-agent
- Belgeler: https://mini-swe-agent.com/latest/ (hızlı başlangıç: https://mini-swe-agent.com/latest/quickstart/, `mini` kullanımı, global ve yaml ayarları, cookbook, SSS)
- v2'ye geçiş rehberi: https://mini-swe-agent.com/latest/advanced/v2_migration/
- PyPI: https://pypi.org/project/mini-swe-agent/
- Sürümler: https://github.com/SWE-agent/mini-swe-agent/releases (son sürüm v2.4.6, 23 Temmuz 2026)
- Issues: https://github.com/SWE-agent/mini-swe-agent/issues
- Video: Haftanın Popüler Repoları, 2–4 Aralık 2026 Cuma bölümü (listenin 5. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-3 bölümü](../bolumler/2026-W49-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=_J1YrJsOimE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
