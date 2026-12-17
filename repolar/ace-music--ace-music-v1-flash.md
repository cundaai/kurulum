---
repo: ACE-Music/ACE-Music-V1-Flash
url: https://github.com/ACE-Music/ACE-Music-V1-Flash
lisans: Apache-2.0
surum: v0.2.2 (2026-12-15)
readme_tarihi: 2026-12-16
dogrulama: denenmedi
bolum: trend-short/t2026-12-16-3
ozet: Yazdığın tariften ve isteğe bağlı sözlerden kendi bilgisayarında baştan sona şarkı üreten, şarkıyı üretilirken çalan açık kaynak müzik modeli ve uygulaması.
---

# ACE-Music-V1-Flash — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Gereksinimlerin ayrıntısı reponun kendi `docs/INSTALL.md` belgesinde.

## Ne işe yarar

ACE Music V1 Flash, ACE Music v1'in yerel çalışmak için eğitilmiş sürümüdür. README'ye göre tek bir tariften (ve isteğe bağlı sözlerden) 10 dakikaya kadar, 48 kHz stereo, 30 dilde sözlü ya da enstrümantal şarkı üretir. Şarkıyı çalındığından hızlı ürettiği için daha yazılırken dinlemeye başlarsın. Önce melodi ve akorları ABC notasyonunda yazıp senin değişikliklerini izleyebilir, verdiğin bir şarkının cover'ını yapabilir. Apple silicon, NVIDIA, AMD, Vulkan ya da CPU üzerinde çalışır. Kurmak istemeyenler için acemusic.ai'de çevrimiçi sürümü var. Lisansı Apache-2.0.

## Gereksinimler

- macOS (Apple silicon), Windows ya da Linux (x86-64).
- README'ye göre yaklaşık 13 GB disk ve en az 8 GB GPU belleği (`docs/INSTALL.md` her makinenin ihtiyacını ayrıntılı veriyor).
- İlk açılışta modeller indirilir; internet bağlantısı gerekir.

## Kurulum

**Uygulama ile:** son sürüm sayfasında (https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest) macOS için `.dmg`, Windows için kurulum `.exe` ya da `.msi`, Linux için `.deb`, `.rpm` ya da `.AppImage` var. İlk açılışta GPU'na uygun ayar seçilir ve modeller indirilir; uygulama sonra kendini günceller.

macOS "ACE Music is damaged" derse: uygulama henüz Apple tarafından imzalanmamış. README'ye göre uygulamayı Applications klasörüne taşı, Terminal'de şunu çalıştır ve yeniden aç:

```sh
xattr -cr "/Applications/ACE Music.app"
```

**Terminalden:** README'ye göre tek satır programı, Python ortamını ve GPU'na uygun modelleri kurar.

macOS (Apple silicon) ve Linux (x86-64):

```sh
curl -fsSL https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.ps1 | iex
```

## İlk çalıştırma

1. Hazır örnekleri listele (README'ye göre 30 dilde 200 örnek):

```sh
acemusic examples
```

2. Bir örnekten ya da kendi tarifinden şarkı üret (README'deki örnekler):

```sh
acemusic run --example 009 -o duet.flac
acemusic run "your description of the song" --lyrics-file lyrics.txt -o song.flac
```

3. İlk çalıştırma arka planda bir servis başlatır. Tarayıcıda http://127.0.0.1:23765 adresini aç: şarkı geldikçe çalar, notalarını gösterir ve her sürümü saklar.

Diğer komutlar (README'deki tablo): `acemusic list` ve `acemusic show SONG` kütüphaneyi gösterir; `acemusic retake SONG --at 30` ilk 30 saniyeyi tutup gerisini yeniden yazar; `acemusic export SONG -o song.mp3` FLAC, MP3 ya da WAV olarak kaydeder; `acemusic service start` / `stop` modelleri arka planda yükler ya da bırakır; `acemusic profile` bilgisayarını ölçer.

## Sık takılınan yerler

- macOS'ta "damaged" uyarısı: yukarıdaki `xattr -cr` komutu (README).
- Model değiştirmek için Compose'un yanındaki modele tıklayıp servisin yeniden başlamasını onaylarsın; tarif, sözler ve seed yerinde kalır. Komut satırında sabitlenen model kilitli kalır (README).
- Play bar'daki ses ayarı dışa aktarılan dosyayı değiştirmez (README).
- Coding agent'lar için hazır skill var: `npx skills add ACE-Music/ACE-Music-V1-Flash`; Claude Code'da `/plugin marketplace add ACE-Music/ACE-Music-V1-Flash`, sonra `/plugin install acemusic@acemusic` (README).

## Bağlantılar

- Repo: https://github.com/ACE-Music/ACE-Music-V1-Flash
- Kurulum belgesi: https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/docs/INSTALL.md
- Sürümler: https://github.com/ACE-Music/ACE-Music-V1-Flash/releases
- Issues: https://github.com/ACE-Music/ACE-Music-V1-Flash/issues
- Çevrimiçi deneme: https://acemusic.ai
- Lisans: Apache-2.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-16-3 videosu için hazırlandı: https://www.youtube.com/shorts/-5RiEIUpjco. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
