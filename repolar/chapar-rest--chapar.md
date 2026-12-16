---
repo: chapar-rest/chapar
url: https://github.com/chapar-rest/chapar
lisans: BSD-3-Clause
surum: v0.14.1 (2026-11-24)
readme_tarihi: 2026-11-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-15-2
ozet: REST, gRPC, WebSocket ve GraphQL için Go ile yazılmış, hesap ve bulut gerektirmeyen yerel API istemcisi.
---

# chapar — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Chapar, GitHub açıklamasında kendini "A local-first Postman alternative written in Go: no Electron, no account, no cloud" diye tanıtıyor. README'ye göre REST, gRPC, GraphQL ve WebSocket için hızlı, yerel bir API istemcisi; başka uygulamaların trafiğini incelemek için yerleşik bir proxy'si de var. Go ile yazılmış, arayüzünü tarayıcı motoru olmadan çiziyor; macOS, Linux ve Windows'ta aynı şekilde çalışıyor. İsteklerin, ortam ayarların ve çerezlerin makinende düz dosya olarak durur: hesap yok, bulut eşitlemesi yok.

README'deki özellik listesine göre çalışma alanları, ortam değişkenleri (gizli değerler işletim sisteminin anahtar zincirindeki bir anahtarla şifrelenir), yerleşik git, Postman koleksiyonu, OpenAPI ve curl içe aktarma, istek öncesi ve sonrası Python script'leri de var. Sırada MQTT desteği var.

Ayrıca `chapar-cli` adında bir komut satırı aracı var: test senaryolarını uygulama olmadan, CI'da ya da ekransız bir makinede çalıştırır.

## Gereksinimler

- macOS, Linux ya da Windows (README: sürümler sayfasında her işletim sistemi için paket var).
- macOS'ta Homebrew ile kurmak istersen Homebrew.
- Kaynaktan derlemek istersen Go.

## Kurulum

macOS'ta Homebrew ile (README'nin önerdiği yol):

```bash
brew install --cask chapar
```

Güncellemek için:

```bash
brew upgrade --cask chapar
```

Diğer yollar README'de şöyle: sürümler sayfasından işletim sistemine uygun paketi indirmek (https://github.com/chapar-rest/chapar/releases), macOS'ta App Store, Arch tabanlı dağıtımlarda AUR:

```bash
yay -S chapar-bin
```

README'nin notu: AUR paketini topluluktan bir katkıcı sürdürüyor, son sürümle aynı olmayabilir.

Komut satırı aracı `chapar-cli` (Linux ve macOS):

```bash
curl -fsSL https://github.com/chapar-rest/chapar/releases/latest/download/install-cli.sh | sh

# or with Homebrew
brew install chapar-rest/chapar/chapar-cli
```

Bir betiği doğrudan `sh`'e vermeden önce içeriğini okumak iyi bir alışkanlıktır: adresi tarayıcıda açıp bakabilirsin. Windows'ta README'ye göre sürümler sayfasından `chapar-cli-windows-*.zip` indirilir.

Kaynaktan derlemek için:

```bash
git clone https://github.com/chapar-rest/chapar.git
cd chapar
go build -o chapar .
go build -o chapar-cli ./cmd/chapar-cli   # the command-line runner
```

## İlk çalıştırma

1. Uygulamayı aç ve bir istek oluştur. README'nin ekran görüntüleri, bütün özellikleri denemek için kullanılabilen ücretsiz bir deneme sunucusunu gösteriyor: `mocks.chapar.rest`.
2. Test senaryolarını komut satırından çalıştırmak için README'deki örnekler:

```bash
chapar-cli test --workspace path/to/workspace --env staging --report junit=results.xml
chapar-cli test smoke.chapar-test.yaml --os-env API_ --var base=https://staging.example.com
```

README'ye göre `chapar-cli test -h` bütün seçenekleri listeler; bütün senaryolar geçerse 0, biri geçmezse 1, hatalı seçenek ya da dosyada 2 ile çıkar.

## Sık takılınan yerler

- App Store sürümü korumalı alanda (sandbox) çalışır. Daha önce indirilen ya da kendi derlediğin sürümü kullandıysan verini oraya taşıman gerekir; README'deki komut:

```bash
cp -r $HOME/.config/chapar $HOME/Library/Containers/rest.chapar.app/Data/.config
```

- Bulut eşitlemesi yok: isteklerini ekiple paylaşmak istersen çalışma alanı dosyalarını kendin paylaşırsın (README, depoya eklenmiş bir çalışma alanını `chapar-cli` ile çalıştırmayı gösteriyor).
- Bağımlılıklar repoda hazır gelir; README güncellerken `go mod vendor` yerine `make vendor` kullanılmasını söylüyor.

## Bağlantılar

- Repo: https://github.com/chapar-rest/chapar
- README: https://github.com/chapar-rest/chapar#readme
- Sürümler: https://github.com/chapar-rest/chapar/releases
- Sorunlar: https://github.com/chapar-rest/chapar/issues
- Site: https://chapar.rest
- Lisans: BSD-3-Clause (https://github.com/chapar-rest/chapar/blob/main/LICENSE)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-15-2 videosu için hazırlandı: https://www.youtube.com/shorts/AyT7-GxeZuo. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
