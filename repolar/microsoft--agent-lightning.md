---
repo: microsoft/agent-lightning
url: https://github.com/microsoft/agent-lightning
lisans: MIT
surum: v1.0.4 (2026-12-09)
readme_tarihi: 2026-12-18
dogrulama: denenmedi
bolum: trend-short/t2026-12-28-10
ozet: AI agent'ları kodlarını değiştirmeden reinforcement learning ile eğiten Microsoft framework'ü.
---

# Agent Lightning — kurulum ve ilk örnek

> **Bu belge, README'nin 18 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Agent Lightning, AI agent'ların arkasındaki modeli reinforcement learning ile eğiten hafif bir framework'tür. Agent, modele Agent Lightning'in proxy'si üzerinden bağlanır; README'ye göre agent'ta değişiklik gerekmez. Proxy konuşmaları eğitim verisine çevirir. Agent'lar yerelde ya da Kubernetes Job olarak çalışır. Eğitim tarafında `verl` ve vLLM kullanılır. Lisansı MIT.

## Gereksinimler

- NVIDIA ekran kartı ve CUDA 12.9 ya da 13.0 (kurulum belgesi). Hızlı başlangıç örneği bir adet A100 GPU'lu tek makine ister.
- `uv`.
- Linux. Yerel çalıştırma Windows'ta doğrudan desteklenmez; belge WSL gibi bir Linux ortamı öneriyor.
- Varsayılan ayarda kayıtlar için Weights & Biases hesabı.

## Kurulum

README'deki örnek CUDA 13.0 içindir. Önce repoyu bilgisayarına al, sonra klasöründe çalıştır:

```bash
cd <this-repo>
uv sync
bash scripts/setup_verl.sh 0.8.0 cu130
```

Kurulum belgesi ikinci adımdan önce ortamı açıyor:

```bash
source .venv/bin/activate
```

CUDA 12.9 için belgedeki seçenek:

```bash
bash scripts/setup_verl.sh 0.7.1 cu129
```

Script, işlemciye göre 10–30 dakika sürebilir. Sonra Weights & Biases girişi:

```bash
uv run wandb login
```

## İlk çalıştırma

Hızlı başlangıç belgesindeki Calc-X örneği:

1. Veri kümesini belgedeki bağlantıdan indir ve dosyaları `examples/calc_x/data/` altına koy.
2. Bağımlılıkları kur:

```bash
source .venv/bin/activate
uv pip install openai httpx sympy \
  "autogen-agentchat" "autogen-ext[openai]" \
  "mcp>=1.11.0,<2" mcp-server-calculator
```

3. Repo kök klasöründen başlat:

```bash
examples/calc_x/run_local.sh
```

Sonuçlar Weights & Biases'ta görünür; servis log'ları `/tmp/` altındadır.

## Sık takılınan yerler

- Durdurmak için `Ctrl+C` tuşlarına bir kez bas ve bekle; temizlik biraz sürer.
- `verl`, `vllm` ve `torch` sürümleri birbirine bağlıdır. Belge, elle kurmak yerine `setup_verl.sh` script'ini öneriyor.
- Kayıtlar ve agent adımları varsayılan olarak Weights & Biases'a yüklenir; özel veriyle çalışıyorsan önce bunu düşün.
- v1.0 baştan yazıldı. Eski anlatımlar 0.x sürümü içindir; o kod `v0.x` dalında.

## Bağlantılar

- Repo: https://github.com/microsoft/agent-lightning
- Belgeler: https://microsoft.github.io/agent-lightning/stable/
- Kurulum: https://microsoft.github.io/agent-lightning/stable/00-installation/
- Hızlı başlangıç: https://microsoft.github.io/agent-lightning/stable/01-quick-start/
- Teknik rapor: https://arxiv.org/abs/2608.17528

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-28-10 videosu için hazırlandı: https://www.youtube.com/shorts/aCzQV8rBRbA. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
