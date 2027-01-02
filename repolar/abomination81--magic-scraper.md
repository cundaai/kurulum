---
repo: Abomination81/magic-scraper
url: https://github.com/Abomination81/magic-scraper
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-24
dogrulama: denenmedi
bolum: trend-short/t2027-01-01-4
ozet: Web sayfalarını, API'leri ve belgeleri JSON ve CSV dosyasına çeviren, yerelde çalışan Python aracı.
---

# magic-scraper — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Magic Scraper, web sayfalarından, API'lerden ve belgelerden bilgi toplayıp JSON ve CSV dosyası yazar. Birden çok sayfayı gezer, eksik alanları bildirir ve yarıda kalan işi sürdürür. Ürün sayfalarında her alanın (ad, fiyat, stok) nereden okunduğunu gösterir. Terminalden ya da MCP ile bir yapay zekâ asistanından kullanılır. Lisansı MIT.

README'nin uyarısı: yalnız okuma iznin olan kaynaklarda kullan.

## Gereksinimler

- Python 3.11 ya da üstü
- Git
- Dinamik (JavaScript ile çizilen) sayfalar için ayrıca Chromium

## Kurulum

```sh
git clone https://github.com/Abomination81/magic-scraper.git
cd magic-scraper
python3 -m venv .venv
source .venv/bin/activate
python -m pip install .
```

Windows'ta PowerShell'de sanal ortamı `py -3.12 -m venv .venv` ile oluştur, `.venv\Scripts\Activate.ps1` ile etkinleştir.

## İlk çalıştırma

Ağ bağlantısı kullanmayan, kayıtlı bir ürün sayfasını okuyan örnek:

```sh
python -m examples.offline_demo
```

Alıştırma sitesinden en çok iki sayfa toplayan örnek; sonuç `runs/quotes` klasörüne JSON ve CSV olarak yazılır:

```sh
magic-scraper scrape https://quotes.toscrape.com/ \
  --render off --max-pages 2 \
  --row '.quote' --field 'quote=.text' --field 'author=.author' \
  --next-selector 'li.next a' --required author --out runs/quotes
```

MCP istemcisine eklemek:

```json
{
  "mcpServers": {
    "magic-scraper": {
      "command": "magic-scraper-mcp",
      "args": ["--compact"]
    }
  }
}
```

## Sık takılınan yerler

- Sonucu tam saymadan önce `stop`, `coverage` ve `warnings` alanlarına bak; `page_limit`, sayfa sınırına gelindiği için durduğunu gösterir.
- Bir site HTTP 200 dönse de giriş ekranı, istek sınırı ya da başka bir ürün gösterebilir.
- MCP istemcisi sanal ortamın dışında çalışıyorsa `magic-scraper-mcp` için tam dosya yolunu yaz.

## Bağlantılar

- Repo: https://github.com/Abomination81/magic-scraper
- Site: https://abomination81.com/magic-scraper/
- CLI kılavuzu: https://github.com/Abomination81/magic-scraper/blob/main/docs/CLI.md
- Güvenlik notları: https://github.com/Abomination81/magic-scraper/blob/main/SECURITY.md
- Issues: https://github.com/Abomination81/magic-scraper/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-01-4 videosu için hazırlandı: https://www.youtube.com/shorts/bPx01CYvhi8. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
