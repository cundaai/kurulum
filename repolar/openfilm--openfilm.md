---
repo: openfilm/openfilm
url: https://github.com/openfilm/openfilm
lisans: MIT
surum: v0.5.8 (2026-12-18)
readme_tarihi: 2026-12-18
dogrulama: denenmedi
bolum: trend-short/t2026-12-20-3
ozet: Coding agent'ını klip verip isteğini yazdığın bir video kurgu agent'ına çeviren, ilk kurguyu zaman çizelgesinde düzeltmeye izin veren açık kaynak araç.
---

# OpenFilm — kurulum ve ilk örnek

> **Bu belge, README'nin 18 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenFilm açık kaynak bir AI video agent'ı. Birkaç klip verip ne tutmak istediğini yazarsın, agent ilk kurguyu çıkarır. Sonra küçük resim şeridinin üstünde bir anı işaretleyip, bir aralık seçip ya da başlığın çevresine kutu çizip değişiklik istersin ("Move this to the top left." gibi) ya da kurguyu Studio'da kendin düzeltirsin: son kesimi bir vuruşa çekmek, tek bir altyazıyı düzenlemek gibi. Sonuç MP4 olarak dışa aktarılır. Masaüstü uygulamasıyla ya da Claude Code, Codex gibi kendi coding agent'ına skill / plugin olarak eklenerek çalışır. Lisansı MIT.

## Gereksinimler

- Masaüstü uygulaması: Apple silicon Mac, Windows ya da Linux. Intel Mac için son sürüm 0.5.6 (README).
- Kendi coding agent'ınla kullanmak için: Node.js 22.2 veya üstü ve FFmpeg.
- README'ye göre masaüstü uygulaması yerelde kurgu ve dışa aktarma araçlarını ücretsiz ve OpenFilm hesabı olmadan içerir. Yerleşik OpenFilm agent'ı için oturum açmak gerekir; bulut modelleri ve medya üretimi kredi kullanabilir, doğrudan bağladığın servisler seni kendi planına göre ücretlendirir.

## Kurulum

**Masaüstü uygulaması:** https://openfilm.dev/ adresinden indir. Yerleşik agent için oturum aç ya da **Settings → Agents** altında Claude Code veya Codex bağla.

**Kendi coding agent'ın (skill):**

```bash
npx skills add openfilm/openfilm
```

Agent'ın skill desteklemiyorsa ondan `npx openfilm` çalıştırmasını ve agent el kitabını (plugins/film/skills/film/SKILL.md) izlemesini iste.

**Agent plugin'i olarak — Codex:**

```bash
codex plugin marketplace add openfilm/openfilm
codex plugin add openfilm@openfilm
```

**Claude Code:** `/plugin marketplace add openfilm/openfilm`, ardından `/plugin install openfilm`.

## İlk çalıştırma

1. Agent'ını bir proje klasöründe aç, kliplerini ekle ve filmi iste. README'nin örnek isteği:

```text
Make a 15-second film from these three clips. Put “Saturday” over the opening shot, keep the original sound, and hold the last shot for three seconds.
```

2. `film.html` dosyasının bulunduğu klasörde şu komutları kullan (README'deki tablo):

```bash
npx openfilm open
```

   Yerel Studio düzenleyicisini tarayıcıda açar (kip değiştirme yalnız masaüstünde).

```bash
npx openfilm film look 4.5
```

   Filmi denetler ve 4,5. saniyedeki kareyi çizer.

```bash
npx openfilm film render
```

   `film.html` dosyasının yanına bir MP4 yazar.

3. Masaüstü uygulamasında: yeni bir projeye klipleri bırak ve isteği gönder (yalnız dosyaları da gönderebilirsin), sonra küçük resim şeridinde bir an işaretle ya da aralık seç ve değişiklik iste; MP4'ü oradan dışa aktarabilirsin.

Render ayarları ve medya komutları için CLI başvuru sayfasına bak: https://openfilm.dev/docs/cli/

## Sık takılınan yerler

- README'ye göre Chat ve Studio kipleri arasında geçiş 0.6.0 masaüstü önizlemesiyle geliyor; şu anki kararlı sürümde kip düğmesi yok. Yeni kullanıcılar Chat'te başlayacak, mevcut kullanıcılar kendileri geçene dek Studio'da kalacak.
- Intel Mac'te 0.5.6'dan yeni sürüm yok.

## Bağlantılar

- Repo: https://github.com/openfilm/openfilm
- Site ve indirme: https://openfilm.dev
- CLI başvurusu: https://openfilm.dev/docs/cli/
- Agent el kitabı: https://github.com/openfilm/openfilm/blob/main/plugins/film/skills/film/SKILL.md
- Sürümler: https://github.com/openfilm/openfilm/releases (son sürüm v0.5.8, 18 Aralık 2026)
- Issues: https://github.com/openfilm/openfilm/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-20-3 videosu için hazırlandı: https://www.youtube.com/shorts/a8bA3ucPiv0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
