---
repo: erkamyaman/sleepytoken
url: https://github.com/erkamyaman/sleepytoken
lisans: MIT
surum: v1.1.0 (2026-12-14)
readme_tarihi: 2026-12-24
dogrulama: denenmedi
bolum: trend-short/t2026-12-26-3
ozet: Yapay zekâ aboneliklerinde artan kullanım hakkını gece, notlarındaki fikirleri coding agent'lara yaptırarak harcayan komut satırı aracı.
---

# sleepytoken — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

sleepytoken, yenilenince boşa gidecek yapay zekâ kullanım hakkını gece işe çevirir. Notlarını, agent oturumlarını, TODO satırlarını ve issue'ları okur, fikirleri sıralar, o gecenin işlerini bir agent'a seçtirir. Her fikir için önce bir SPEC.md yazılır, sonra agent'lar aynı anda çalışır; biri sınırına ulaşınca işi öbürü NOTES.md üzerinden devralır. Bilgisayarında kurulu agent'ları, var olan oturumlarınla kullanır. Lisansı MIT.

## Gereksinimler

- macOS, Linux ya da Windows.
- `PATH` üzerinde kurulu en az bir agent: Claude Code, Codex, Gemini CLI, Antigravity CLI, Grok CLI, Cursor, Copilot CLI, OpenCode ve README'deki öbürleri.
- Kurulum için Homebrew, npm ya da cargo; yoksa sürümler sayfasındaki hazır dosyalar.
- Gece boyunca fişe takılı ve kapağı açık bir bilgisayar.

## Kurulum

```sh
brew install sleepytoken   # or: npm install -g sleepytoken, cargo install sleepytoken
```

macOS, Linux ve Windows için hazır dosyalar: https://github.com/erkamyaman/sleepytoken/releases

## İlk çalıştırma

Hangi agent'ların olduğunu, fikir listesini gör ve geceyi başlat:

```sh
sleepytoken status             # which agents you have, and how much is left
sleepytoken ideas              # what it would pick from, ranked
sleepytoken run --until 07:30  # go to sleep
```

Belirli bir iş vermek ya da bir fikri sonraki geceye ayırmak için:

```sh
sleepytoken run "research how every coding agent reports its usage limits" --until 08:00
sleepytoken pin "a menu bar app that shows tokens left"   # queue it for the next night
```

Sabah:

```sh
sleepytoken report    # what got done, and where
sleepytoken replay    # the whole night in 20 seconds
```

Çalışmayı tarayıcıdan izlemek için (yalnız bu bilgisayardan açılır):

```sh
sleepytoken serve     # http://127.0.0.1:7317, opened in your browser
```

## Sık takılınan yerler

- **Önce Safety bölümünü oku.** Agent'lara push, yayınlama ve mesaj gönderme yasağı prompt ile verilir; README çoğu agent için bunun bir engel değil, yalnız bir yönerge olduğunu açıkça yazıyor. Gemini CLI ve Cursor hiçbir şey engellenmeden çalışır.
- Claude Code için `sandbox = true` ayarı shell komutlarını Claude Code'un sandbox'ında çalıştırır; README bunun da tam bir sınır olmadığını yazıyor.
- Fikirler bilgisayarında taranır; seçimi yapan agent'a kısa parçalar gider. Anahtar, token, parola ve e-posta adresleri önce `[redacted]` ile değiştirilir. Dışarıda tutmak istediğin not dosyaları için `sources.exclude` var; agent oturumlarını kapsamaz.

## Bağlantılar

- Repo: https://github.com/erkamyaman/sleepytoken
- Güvenlik: https://github.com/erkamyaman/sleepytoken#safety
- Sürümler: https://github.com/erkamyaman/sleepytoken/releases
- Issues: https://github.com/erkamyaman/sleepytoken/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-26-3 videosu için hazırlandı: https://www.youtube.com/shorts/a0_7Y97uBHc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
