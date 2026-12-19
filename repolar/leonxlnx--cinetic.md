---
repo: Leonxlnx/cinetic
url: https://github.com/Leonxlnx/cinetic
lisans: MIT
surum: v3.0.0 (2026-12-16)
readme_tarihi: 2026-12-16
dogrulama: denenmedi
bolum: 2026-W51-3
ozet: Coding agent'ına kısa bir istek vererek ürün tanıtım filmi ve hareketli grafik ürettiren, filmle birlikte düzenlenebilir kodunu da veren bir skill.
---

# cinetic — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

İlk adımların ayrıntıları reponun kendi belgesinden: docs/studio.md ("Studio field guide").

## Ne işe yarar

Cinetic v3, coding agent'lar için bir hareketli tasarım (motion design) skill'i. Agent'ına bir ürün lansmanı, özellik tanıtımı, güncelleme ya da açıklayıcı video için kısa bir istek (brief) verirsin; Cinetic Studio agent'ın senaryoyu yazmasına, görselleri canlandırmasına, müziğe göre kurgulamasına ve dışa aktarılan dosyayı denetlemesine yardım eder. Sonunda hem filmi hem de onu değiştirebileceğin kodu alırsın. Varsayılan biçim 1920 × 1080, 60 kare/sn; başka boyut ya da süreyi istekte yazarsın. Studio, kendi kullandığın render aracıyla da çalışır; içinde yazı animasyonu, sekiz geçiş efekti, müzik seçme ve karşılaştırma, kurgu temposu ölçme gibi yerel araçlar var. Eski Cinetic 2 skill'i ve Remotion kiti mevcut projeler için duruyor. Lisansı MIT; Studio'nun ses kataloğundaki kayıtların her biri kendi lisansına tabi.

## Gereksinimler

- Skill yükleyebilen bir coding agent: README Codex CLI ve Claude Code için hazır plugin veriyor; öbür agent'larda skill klasörü elle kopyalanabilir.
- Tek başına skill kurulumu için Node.js (`npx skills add …` komutu).
- Yerel render araçları için Python 3.10+ ve libx264 ile ffprobe içeren FFmpeg. İsteğe bağlı Python paketleri: `numpy`, `scipy`, `skia-python`, `uharfbuzz`, `opencv-python-headless` (studio belgesine göre bunları proje ortamına kur). Yalın bir Ubuntu makinesinde ayrıca `libgl1 libegl1 libfontconfig1` ve yerel bir sans yazı tipi gerekiyor (studio belgesi).

## Kurulum

README "birini seç" diyor; üç yoldan yalnız biriyle kur.

Tek başına skill (terminalde):

```sh
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

Ya da reponun `skills/cinetic-studio` klasörünü agent'ının skills klasörüne kopyala. v3 sürüm sayfasında aynı klasör ZIP ve `.skill` dosyası olarak da var. Klasörün adını ve içeriğini değiştirme.

Codex CLI plugin'i (terminalde):

```sh
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic
```

Claude Code plugin'i (Claude Code'un içinde, komutları tek tek gönder):

```text
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic
```

İki plugin de Studio'yu ve Cinetic 2 Remotion kitini içerir. Yeni filmler için agent'ından Cinetic Studio'yu kullanmasını iste; mevcut projeler `cinetic` ile devam edebilir.

Yerel render araçlarının tamamı için, film projesinin Python ortamında:

```sh
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
```

## İlk çalıştırma

1. Agent'ına bir istek ver. README'deki örnek isteklerden biri (agent'a olduğu gibi yazılır):

```text
Use $cinetic-studio to explain why we don’t see a solar eclipse every month. Show me what the Moon’s shadow does. Make the answer clear without sound.
```

   Türkçesi: güneş tutulmasının neden her ay olmadığını, Ay'ın gölgesinin ne yaptığını sessiz bir filmle anlatmasını istiyorsun. Studio referans olmadan başlayabilir; elinde örnek bir video varsa agent'a hangi anı incelemesi gerektiğini söyle.
2. Efektleri kendi gözünle görmek için (reponun bir kopyasında, isteğe bağlı Python paketleri kuruluyken) sessiz bir test videosu ve bir efekt sayfası üret; komutlar çıktıları bulunduğun klasördeki `out/` altına yazar:

```sh
python skills/cinetic-studio/scripts/fx_preview.py --sheet out/FX.png --movie out/FX.mp4
python skills/cinetic-studio/scripts/tempo.py out/FX.mp4 --out out/pace.json --tail 1
```

   `tempo.py` kurgudaki en durgun ve en hareketli bölümleri bulur; README bunu ilk kaba kurgunda denemeni öneriyor.
3. Hazır örnekle oynamak için README'nin önerisi: `examples/jump` örneğinde `ink = "Cobalt"` değerini `ink = "Coral"` yap, renk paletini görmek için tek bir kare render et, sonra filmi izle.
4. Studio araçlarının ne yaptığını görmek için studio belgesindeki ilk komutlar:

```sh
python skills/cinetic-studio/scripts/sound.py suggest music --prefer "harp winds cinematic" --shortlist 4
python skills/cinetic-studio/scripts/listen.py --help
python skills/cinetic-studio/scripts/study.py --help
python skills/cinetic-studio/scripts/review.py --help
```

## Sık takılınan yerler

- Skill klasörünü elle kopyalarken klasör adı ve içeriği olduğu gibi kalmalı (README).
- Studio klasörü müzik ya da marka dosyası içermez, yalnız kaynak önerir. Kullandığın her kaydın lisansına bak ve gereken künyeyi filme ekle (README ve studio belgesi).
- Studio belgesindeki komutlar reponun bir kopyasından çalıştırılmayı varsayar; kendi filminde Studio klasörünün yolunu ver ve çıktıyı ayrı bir proje klasöründe tut.

## Bağlantılar

- Repo: https://github.com/Leonxlnx/cinetic
- Studio rehberi: https://github.com/Leonxlnx/cinetic/blob/main/docs/studio.md
- Skill dosyası: https://github.com/Leonxlnx/cinetic/blob/main/skills/cinetic-studio/SKILL.md
- Kendi render aracınla kullanım: https://github.com/Leonxlnx/cinetic/blob/main/skills/cinetic-studio/references/tools.md
- Sürümler: https://github.com/Leonxlnx/cinetic/releases (son sürüm v3.0.0, 16 Aralık 2026)
- Issues: https://github.com/Leonxlnx/cinetic/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-3 bölümü](../bolumler/2026-W51-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=8n7nA_wZIxs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
