---
repo: atharvamhaske/viral-hook-launch
url: https://github.com/atharvamhaske/viral-hook-launch
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-27
dogrulama: denenmedi
bolum: trend-short/t2026-12-28-2
ozet: Bir web sitesinin adresinden logo, renk ve yazı tipini okuyup 7 saniyelik tanıtım videosu üreten agent skill'i.
---

# viral-hook-launch — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Viral Hook Launch, agent'ına verdiğin tek bir web adresinden 7 saniyelik tanıtım videosu hazırlayan bir skill'dir. Siteden adı, logoyu, marka rengini, yazı tiplerini, başlığı ve ekran görüntülerini okur. Logo ortada sabit dururken çevresinde otuz sahne değişir. Çıktı 1920x1080, 60 fps bir MP4 dosyasıdır. Kodun lisansı MIT.

## Gereksinimler

- Skill destekleyen bir coding agent (README örneği `~/.claude/skills` klasörünü veriyor).
- Agent'sız kullanım için Node 22.18 ya da üstü.
- `ffmpeg` yalnız denetim sayfası (`npm run sheet`) için gerekir.

## Kurulum

```bash
npx skills add atharvamhaske/viral-hook-launch
```

Ya da repodaki `skills/viral-hook-launch` klasörünü agent'ının skills klasörüne kopyala.

## İlk çalıştırma

Agent'ına şunu yaz (adresi kendi sitenle değiştir):

```text
make a viral hook launch video for https://your-site.com
```

Video `out/hook.mp4` dosyasına yazılır.

Agent kullanmadan:

```bash
cp -R skills/viral-hook-launch/film my-hook && cd my-hook
npm install
npm run brand -- https://your-site.com
# edit the words in src/brand.json
npm run render
npm run sheet
```

## Sık takılınan yerler

- Alışılmadık sitelerde logo ya da rengi yanlış tahmin edebilir. Bulduğu her şey `src/brand.json` içinde; oradan düzelt.
- Video sessiz çıkar. Kullanım hakkı sende olan bir ses dosyasını kendin eklersin.
- İlk saniyede açık ve koyu kareler hızla değişir. Bu, ışık parlamalarına duyarlı kişilere zarar verebilir; README paylaşırken bunu belirtmeni istiyor.
- README yalnız sahibi olduğun ya da çalıştığın ürünler için video yapmanı istiyor. Logo, yazı tipi ve ekran görüntüleri sahiplerine aittir.
- Altyapıdaki Remotion bireyler ve küçük şirketler için ücretsizdir; büyük şirketlerin lisans alması gerekir.

## Bağlantılar

- Repo: https://github.com/atharvamhaske/viral-hook-launch
- Örnek videolar: https://viralhooklaunch.lol
- Remotion lisansı: https://www.remotion.dev/license
- Issues: https://github.com/atharvamhaske/viral-hook-launch/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-28-2 videosu için hazırlandı: https://www.youtube.com/shorts/2KhMyu2J_00. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
