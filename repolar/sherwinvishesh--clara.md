---
repo: sherwinvishesh/clara
url: https://github.com/sherwinvishesh/clara
lisans: Apache-2.0
surum: v1.1.0 (2026-12-13)
readme_tarihi: 2026-12-01
dogrulama: denenmedi
bolum: trend-short/t2026-12-18-3
ozet: Coding agent'larla çalışan yazılım ekipleri için panosu repo içinde Markdown dosyaları olan, agent'ların MCP ile kullandığı proje yönetimi aracı.
---

# Clara — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Clara, coding agent'larla çalışan yazılım ekipleri için bir proje yönetimi aracı. Pano, reponun içindeki Markdown dosyalarından oluşan bir klasör; README'ye göre sunucu, veritabanı ya da hesap yok. İnsanlar CLI ya da web panosunu kullanır; agent'lar aynı panoyu MCP ile kullanır, iş kartlarını üstlenir, her biri kendi git worktree'sinde çalışır ve işini incelemeye teslim eder. Panonun denetimleri teslim edilen commit'te geçmek zorunda ve bir insan onaylar: agent kendi işini "bitti"ye taşıyamaz. Panonun yanında agent'ların tuttuğu, kartlara ve kod dosyalarına bağlı bir proje wiki'si de var.

## Gereksinimler

- Node 22 ya da üstü (kendi reponda kullanmak için).
- Kartları agent'a çalıştırmak için kurulu bir coding agent (README'nin örneklerinde Claude Code; `setup` komutu codex, cursor ve diğerlerini de sayıyor).
- Deneme için hiçbir şey gerekmiyor: README'ye göre demo anahtar, agent ya da model istemiyor ve makineden dışarı bir şey çıkmıyor.

## Kurulum

On saniyelik deneme (geçici bir klasörde sahte agent'larla çalışan bir pano açar, Ctrl-C ile kapanır):

```sh
npx clara-ipm demo
```

Kendi repona kurmak için:

```sh
npm install --save-dev clara-ipm
npx clara init           # makes .clara/ and asks what it needs
npx clara add "Send sign-in links" --points 3
npx clara serve          # the web board on 127.0.0.1
```

Paketin adı `clara-ipm`; tek program iki adla (`clara` ve `clara-ipm`) kurulur. README'nin uyarısı: Clara kurulmadan önce `npx clara-ipm …` yaz, çünkü npm'de `clara` başka bir paketin adı.

## İlk çalıştırma

Günlük akış (Clara projede kuruluyken her komutun önüne `npx` koy):

```sh
clara trust                   # once: lets Clara run the checks it found, such as npm test
clara serve                   # the board on 127.0.0.1: Home, Sprint, Brain and the rest
clara start APP-1             # a Claude Code chat on APP-1 in its own worktree
clara start APP-1 --headless  # or let it run to the end without you
clara work                    # or start every ready ticket
clara review                  # what's waiting for you
clara approve APP-1           # lands it: merges into main, or opens a pull request
clara request-changes APP-1 "what to fix"
```

İşi agent'ına bırakmak istersen bir kez `npx clara-ipm setup claude` çalıştır (ya da codex, cursor…), sonra agent'a Clara'yı kullanmasını söyle; panoyu kurar, kartları planlar ve çalışır. `clara serve --open` panoyu tarayıcıda gösterir. README'ye göre bitmiş işi onaylamak sana kalan tek adım.

## Bağlantılar

- Repo: https://github.com/sherwinvishesh/clara
- Site ve belgeler: https://sherwinvishesh.github.io/clara/ (MCP araçları: https://sherwinvishesh.github.io/clara/docs/MCP.html)
- npm: https://www.npmjs.com/package/clara-ipm
- Sürümler: https://github.com/sherwinvishesh/clara/releases (son sürüm v1.1.0, 13 Aralık 2026)
- Issues: https://github.com/sherwinvishesh/clara/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-18-3 videosu için hazırlandı: https://www.youtube.com/shorts/Ss2-k9Whq4o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
