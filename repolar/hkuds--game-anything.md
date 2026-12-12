---
repo: HKUDS/Game-Anything
url: https://github.com/HKUDS/Game-Anything
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: trend-short/t2026-12-11-1
ozet: Öğrenmek istediğin konuyu coding agent'ınla tarayıcıda oynanan bir oyuna çeviren açık kaynak araç.
---

# Game-Anything — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Game-Anything, öğrenmek istediğin konuyu tarayıcıda oynanan bir oyuna çevirir. Konuyu coding agent'ına yazarsın; bilgi oyunun kurallarına gömülür, kazanmak için öğrendiğini uygulaman gerekir. README'deki örnekler: sıralama algoritmaları için depo oyunu, müzik teorisi için sokak grubu, mahkeme kanıtları için duruşma oyunu. GameHub'da on alanda 16 hazır oyun var. Lisansı MIT.

## Gereksinimler

- Node.js 20.10 ya da üstü.
- Git. Windows'ta kurulum script'i Git Bash ya da WSL'den çalıştırılır.
- Oyun yaptırmak için bir coding agent: Codex, Claude Code, WorkBuddy, Gemini CLI, Antigravity CLI, Cursor, OpenCode, DeepSeek Harness, GitHub Copilot ya da nanobot. Otomatik inceleme her araçta yok; tablo README'de.
- Yalnız hazır oyunları oynamak için kurulum gerekmez: https://agx.cool/#/gamehub

## Kurulum

Kaynaktan kurulum:

```sh
git clone https://github.com/HKUDS/Game-Anything.git game-anything
cd game-anything
npm install
node harness/cli/ga.mjs --help
```

Sonra çalışma klasörüne kurulum. Var olan bir klasörü kullanmak için `workspace` değerine `$(mktemp -d)` yerine onun yolunu yaz:

```sh
workspace=$(mktemp -d)
bash scripts/install.sh "$workspace"
cd "$workspace"
```

Kurulum script'i `ga` komutunu ve skill'leri klasöre koyar, agent'ın ekran görüntüsü alabilmesi için Chromium da indirir.

## İlk çalıştırma

Kendi konunla: klasörü coding agent'ında aç ve şunu söyle: “Use `ga-start` to make a game about …”.

Hazır şablonla (README'nin fırın vardiyası örneği):

```sh
npx --no-install ga init first-game \
  --id first-game --title "First Game" \
  --template room-management
```

Önizlemeyi başlat:

```sh
npx --no-install ga serve first-game
```

Yazdırdığı adresi tarayıcıda aç. Dil için adresin sonuna `?lang=en` ya da `?lang=zh-CN` eklenebilir; README Türkçe seçeneğinden söz etmiyor.

## Sık takılınan yerler

- Chromium inmezse çalışma klasöründe şunu çalıştır:

```sh
npx --no-install playwright install chromium
```

- `ga` komutu bulunamazsa: README'de `ga`, çalışma klasöründeki `npx --no-install ga` komutunun kısaltmasıdır; kaynak klasöründe `node harness/cli/ga.mjs` kullanılır.

## Bağlantılar

- Repo: https://github.com/HKUDS/Game-Anything
- Site: https://agx.cool · GameHub: https://agx.cool/#/gamehub
- Agent kurulumları: https://github.com/HKUDS/Game-Anything/blob/main/integrations/HOSTS.md
- Issues: https://github.com/HKUDS/Game-Anything/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-11-1 videosu için hazırlandı: https://www.youtube.com/shorts/ys1cDMUO6LE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
