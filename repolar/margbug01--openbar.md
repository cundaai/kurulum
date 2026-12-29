---
repo: margbug01/OpenBar
url: https://github.com/margbug01/OpenBar
lisans: MIT
surum: v0.20.10 (2026-12-27)
readme_tarihi: 2026-12-27
dogrulama: denenmedi
bolum: trend-short/t2026-12-28-6
ozet: Borsa, kripto ve döviz grafiklerini hesap açmadan gösteren, Go ile yazılmış açık kaynak masaüstü uygulaması.
---

# OpenBar — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenBar, piyasa grafiklerini masaüstünde açan hafif bir uygulamadır. Herkese açık grafikler için hesap, abonelik ya da borsa API anahtarı istemez. 8 grafik türü, 38 hazır gösterge, çizim araçları, Pine Script v5/v6 göstergeleri, fiyat alarmı ve geçmişi mum mum oynatıp sanal işlemle deneme (Bar Replay) var. Lisansı MIT. Bu belge yatırım tavsiyesi değildir.

## Gereksinimler

- macOS 13 ya da üstü (Apple Silicon ya da Intel), Windows 10 / 11 (x64) ya da GTK 4.14+ kurulu x64 Linux.
- Kaynaktan derlemek için Go.

## Kurulum

Hazır dosyalar Releases sayfasında: https://github.com/margbug01/OpenBar/releases/latest

- macOS: `OpenBar-v0.20.10-macos-arm64.dmg` (Apple Silicon) ya da `OpenBar-v0.20.10-macos-amd64.dmg` (Intel). Açmadan önce `OpenBar.app` dosyasını Applications klasörüne sürükle.
- Windows: `OpenBar-v0.20.10-windows-x64.zip` dosyasını yazma iznin olan bir klasöre çıkar (`Program Files` değil), `OpenBar.exe` dosyasını aç.
- Linux: `OpenBar-v0.20.10-linux-amd64.deb` (Debian 13+, Ubuntu 24.04+) ya da `OpenBar-v0.20.10-linux-amd64.rpm` (Fedora, openSUSE).

Linux'ta yalnız kendi kullanıcın için:

```sh
curl -fsSL https://github.com/margbug01/OpenBar/releases/latest/download/install.sh | sh
```

Kaynaktan:

```sh
git clone https://github.com/margbug01/OpenBar
cd OpenBar/work
go test ./...

# Windows (x64)
go build -trimpath -ldflags="-H windowsgui -s -w" -o ../outputs/OpenBar.exe .

# macOS (Apple Silicon; for Intel add -platform darwin/amd64)
go run github.com/egoist/mygo/cmd/mygo@v1.0.0-beta.15 build -skip-dmg

# Linux (x64): needs GTK 4.14+ at run time, no cgo or GTK headers to build
go build -trimpath -ldflags="-s -w" -o ../outputs/openbar .
```

## İlk çalıştırma

1. Uygulamayı aç, `⌘K` (Windows'ta `Ctrl+K`) ile sembol ara.
2. `1`–`9` tuşlarıyla zaman aralığını değiştir.
3. `Alt+A` ile fiyat alarmı kur.
4. Üst çubuktaki Replay düğmesiyle bir mum seçip geçmişi oynat; `Shift+→` ileri, `Shift+←` geri gider.

Arayüz İngilizce ya da Basitleştirilmiş Çince; İspanyolca beta. README Türkçe saymıyor.

## Sık takılınan yerler

- Uygulama ticari sertifikayla imzalı değil, bu yüzden macOS ve Windows ilk açılışta uyarır. README, Windows Defender uyarı verirse önce dosyanın SHA-256 değerini Releases sayfasındakiyle karşılaştırmanı istiyor; değerler farklıysa çalıştırma.
- Bazı veriler gecikmelidir: CME vadeli işlemler 10 dakika, Avrupa borsaları 15 dakika, Kore ve Tokyo hisseleri 20 dakika.
- Uygulama isteğe bağlı olarak borsa hesabına bağlanıp gerçek işlem de yapabilir. Yalnız grafik için buna gerek yok; Bar Replay işlemleri sanaldır.
- Grafikler yüklenmiyorsa tarayıcıda `https://data-api.binance.vision/api/v3/ping` adresinin açıldığını denetle.

## Bağlantılar

- Repo: https://github.com/margbug01/OpenBar
- Site: https://margbug01.github.io/OpenBar/
- Sürümler: https://github.com/margbug01/OpenBar/releases
- Issues: https://github.com/margbug01/OpenBar/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-28-6 videosu için hazırlandı: https://www.youtube.com/shorts/k9Kzje56YB4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
