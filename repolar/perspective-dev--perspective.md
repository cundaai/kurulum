---
repo: perspective-dev/perspective
url: https://github.com/perspective-dev/perspective
lisans: Apache-2.0
surum: v5.10.0 (2026-11-23)
readme_tarihi: 2026-09-24
dogrulama: denenmedi
bolum: 2026-W49-2
ozet: Büyük ve canlı akan veri setleri için tarayıcıda WebAssembly ya da sunucuda Python, Node.js ve Rust ile çalışan açık kaynak veri tablosu, pivot tablo ve grafik bileşeni.
---

# perspective — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Eylül 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Perspective, büyük, gerçek zamanlı ve akan veri setleri için bir veri tablosu (data grid), pivot tablo ve grafik bileşeni. Kullanıcının sürükle-bırak ile ayarlayabildiği raporlar, dashboard'lar, notebook'lar ve uygulama içi analiz ekranları kurmak için kullanılır. Altında C++ ile yazılmış, WebAssembly'ye derlenen hızlı bir akış sorgu motoru var: tablolar artımlı güncellenir, görünümler canlı akar; Apache Arrow, CSV ve JSON okuyup yazar. Arayüz bir Custom Element (web bileşeni) olarak gelir: kaydırmalı ve düzenlenebilir tablo, 15'ten fazla grafik türüyle WebGL grafik motoru, harita, tema desteği ve React bağlamaları. Aynı istemci API'si motora aynı süreçte, Web Worker'da ya da WebSocket üzerinden uzaktan bağlanır; Python (aiohttp, Starlette, Tornado), Node.js ve Rust sunucu bağlamaları var. DuckDB, ClickHouse, PostgreSQL ve Polars'ı veri kopyalamadan doğrudan sorgulayan "virtual server"lar ve JupyterLab için bir widget da sunar. OpenJS Foundation projesi; lisansı Apache-2.0.

## Gereksinimler

- Tarayıcıda kullanmak için modern bir tarayıcı ve bir JavaScript projesi (npm paketleri `@perspective-dev/...`).
- Python tarafı ya da Jupyter widget'ı için Python ortamı (PyPI paketi `perspective-python`).
- Rust tarafı için Rust araç zinciri (crates.io paketi `perspective`).
- README sürüm ya da sistem gereksinimi yazmıyor; ayrıntılar User Guide'da.

## Kurulum

README kurulum komutu vermiyor. Paketlerin adları README'deki rozetlerde ve API belgelerinin listesinde geçiyor:

- JavaScript: `@perspective-dev/client` (motor ve istemci, tarayıcı ve Node.js), `@perspective-dev/viewer` (web bileşeni), `@perspective-dev/react` (React bileşeni).
- Python: `perspective-python` (PyPI); içinde `perspective.widget` (Jupyter) ve aiohttp, Starlette, Tornado handler'ları var.
- Rust: `perspective` (crates.io).

Hangi paketin hangi komutla ve hangi derleyici ayarıyla (WebAssembly dosyalarının yüklenmesi gibi) kurulacağı README'de değil, projenin User Guide sayfasında anlatılıyor: https://perspective-dev.github.io/guide/ . Bu belgede komut uydurmadık; kurulumu oradan izle.

## İlk çalıştırma

README adım adım bir ilk örnek vermiyor. Kurmadan önce ne yaptığını görmek için README'nin Examples tablosundaki canlı örnekleri tarayıcıda açabilirsin: Superstore, Workspace, Webcam, Raycasting, Market, NYPD, Movies, Evictions, Fractal. Hepsi proje sitesinde çalışıyor (örneğin https://perspective-dev.github.io/?project=superstore). Örnekte sütunları sürükleyip gruplama, pivot ve grafik türünü değiştirerek bileşenin nasıl davrandığını görürsün.

Kendi projende ilk adım için User Guide'daki JavaScript, Python ya da Jupyter başlangıç bölümünü izle; Python'da notebook içinde deneme için `perspective.widget` belgesi iyi bir başlangıç.

## Bağlantılar

- Repo: https://github.com/perspective-dev/perspective
- Proje sitesi: https://perspective-dev.github.io/
- User Guide (kurulum dahil): https://perspective-dev.github.io/guide/
- JavaScript API: React https://perspective-dev.github.io/react/index.html · Viewer https://perspective-dev.github.io/viewer/modules/perspective-viewer.html
- Python API: https://perspective-dev.github.io/python/index.html · Jupyter widget: https://perspective-dev.github.io/python/perspective/widget.html
- Rust API: https://docs.rs/perspective/latest/perspective/
- Paketler: https://www.npmjs.com/package/@perspective-dev/client · https://pypi.python.org/pypi/perspective-python · https://crates.io/crates/perspective
- Sürümler: https://github.com/perspective-dev/perspective/releases (son sürüm v5.10.0, 23 Kasım 2026)
- Issues: https://github.com/perspective-dev/perspective/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 2 Aralık 2026 Çarşamba bölümü (listenin 10. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-2 bölümü](../bolumler/2026-W49-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=tqC0qDgWUKs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
