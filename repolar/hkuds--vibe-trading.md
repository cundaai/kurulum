---
repo: HKUDS/Vibe-Trading
url: https://github.com/HKUDS/Vibe-Trading
lisans: MIT
surum: v0.1.21 (2026-12-18)
readme_tarihi: 2026-12-20
dogrulama: denenmedi
bolum: trend-short/t2026-12-21-5
ozet: Düz cümleyle backtest, hisse karşılaştırması ve işlem geçmişi incelemesi yaptıran; CLI, web arayüzü ve MCP sunucusu olan açık kaynak trading araştırma agent'ı.
---

# Vibe Trading — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Vibe Trading, kendini "kişisel trading agent'ı" olarak tanıtıyor: agent'ına tek komutla kapsamlı trading araştırma yetenekleri ekler. Terminalde düz bir cümleyle backtest istersin (örneğin bir hareketli ortalama kesişim stratejisini al ve tut ile karşılaştırıp en büyük düşüşü raporlamasını); hisseleri karşılaştırır, dışa aktardığın işlem geçmişini inceler, bir hisse için olumlu ve olumsuz görüşleri tartışan bir "yatırım komitesi" çalıştırır. PyPI paketi CLI, API ve MCP sunucusunu birlikte getirir; Docker ile web arayüzü de çalışır. README'ye göre risk raporlarındaki model bir getiri modelidir, hesap değeri ya da tahmin değildir. Bu belge yatırım tavsiyesi değildir. Lisansı MIT.

## Gereksinimler

- Python 3.11–3.14 (terminal kurulumu için).
- Bir model sağlayıcısı ve API anahtarı (kurulum sihirbazında ya da `agent/.env` dosyasında seçilir); yerel model için reponun kurulum rehberine bak.
- Web arayüzü için Docker ve Docker Compose, ayrıca Git.

## Kurulum

**Terminal** (README'den olduğu gibi):

```bash
pip install vibe-trading-ai
vibe-trading init
vibe-trading
```

`vibe-trading init` kurulum sihirbazını açar; orada model sağlayıcını seçersin.

**Web uygulaması** (ön yüz ve API birlikte `http://localhost:8899` adresinde):

```bash
git clone https://github.com/HKUDS/Vibe-Trading.git
cd Vibe-Trading
cp agent/.env.example agent/.env
# Set your provider and API key in agent/.env.
docker compose up --build
```

`agent/.env` içine sağlayıcını ve anahtarını yaz (`<API_ANAHTARI>`).

## İlk çalıştırma

`vibe-trading init` sonrası README'deki örnek komutlar:

```bash
vibe-trading run -p "Backtest a BTC-USDT 20/50 moving-average crossover for 2024. Compare it with buy-and-hold and report maximum drawdown."
vibe-trading alpha bench --zoo gtja191 --universe csi300 --period 2018-2025 --top 20
```

Sonucu **Run Detail** ekranında al ve tut ile karşılaştırabilir, düşüşün arkasındaki işlemlere ve verinin kaynağına bakabilirsin. Öbür örnekler:

```bash
vibe-trading desk run investment_committee '{"target":"TSLA","market":"US"}'
```

Bir konuşmaya sonra dönmek için `vibe-trading resume <session_id>`; işlem geçmişini incelemek için sohbette `/journal`, kurallı bir alternatifle karşılaştırmak için `/shadow`.

## Bağlantılar

- Repo: https://github.com/HKUDS/Vibe-Trading
- Site: https://vibetrading.wiki/
- Kurulum rehberi: https://github.com/HKUDS/Vibe-Trading/blob/main/guides/installation.md
- Sürümler: https://github.com/HKUDS/Vibe-Trading/releases (son sürüm v0.1.21, 18 Aralık 2026)
- Issues: https://github.com/HKUDS/Vibe-Trading/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-21-5 videosu için hazırlandı: https://www.youtube.com/shorts/SoTyCvbcyE0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
