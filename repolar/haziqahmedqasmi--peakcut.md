---
repo: haziqahmedqasmi/PeakCut
url: https://github.com/haziqahmedqasmi/PeakCut
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: trend-short/t2026-12-10-4
ozet: Uzun videoları ve canlı yayınları kendi yapay zekâ anahtarınla altyazılı 9:16 dikey kliplere çeviren, kendi bilgisayarında çalışan açık kaynak araç.
---

# PeakCut — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

PeakCut, uzun videoları ve canlı yayınları paylaşmaya hazır, altyazılı dikey kliplere çevirir. Bir YouTube, Twitch ya da Kick bağlantısı yapıştırırsın (ya da dosya yüklersin); PeakCut klibe değer anları bulur, 9:16 keser, sözcük sözcük altyazı ve bir açılış cümlesi (hook) ekler, istersen bağlı hesaplarına gönderir. Bir yayıncının canlı yayınını kaydedip yayın sürerken öne çıkan anları da kesebilir. Bu repo açık kaynak sürüm: kendi bilgisayarında ya da sunucunda, kendi yapay zekâ anahtarınla çalıştırırsın. README ayrıca kurulum gerektirmeyen, yapay zekânın dahil olduğu barındırılan bir sürüm (peakcut.live) olduğunu söylüyor; README'ye göre resmî siteler yalnız peakcut.live ve peakcut.haziqqasmi.com. Lisansı MIT.

## Gereksinimler

- Python 3.10 ya da üstü.
- `ffmpeg`. Windows'ta `winget install Gyan.FFmpeg`, Mac'te `brew install ffmpeg`, Linux'ta `sudo apt install ffmpeg`. PeakCut onu kendisi bulur, yoksa panelde söyler.
- Bir yapay zekâ hizmeti anahtarı (`<API_ANAHTARI>`); hangi hizmetlerin desteklendiği README'nin "Choose your AI" bölümünde.
- İlk başlatmada konuşma modeli için yaklaşık 480 MB indirme (bir kez).
- Sunucuya kurmak için Docker (README'nin DEPLOY.md dosyası: uygulama, PostgreSQL ve HTTPS için Caddy).

## Kurulum

README, PeakCut'ı yeri değişmeyecek kısa bir klasöre koymanı istiyor: Windows'ta `C:\peakcut`, Mac ya da Linux'ta `~/peakcut`. Geçici bir klasöre ya da bir yapay zekâ asistanının çalışma alanına koyma; Windows'ta derin bir klasörde (tam yol 260 karakteri aşınca) konuşma modeli yüklenmiyor.

Windows'ta (README'den olduğu gibi; `<this repository>` yerine repo adresini yaz):

```bash
git clone <this repository> C:\peakcut
```

```bash
cd C:\peakcut
```

Mac ya da Linux'ta:

```bash
git clone <this repository> ~/peakcut
```

```bash
cd ~/peakcut
```

Bağımlılıklar:

```bash
pip install -r requirements.txt
```

Tek sunucuya Docker ile kurmak için (DEPLOY.md):

```bash
docker compose up -d --build
```

## İlk çalıştırma

1. Sunucuyu başlat:

```bash
python -m studio.server
```

2. İlk başlatma konuşma modelini kendisi indirir (yaklaşık 480 MB, bir kez).
3. http://127.0.0.1:8765 adresini aç. Oturum açma yok, doğrudan panel açılır.
4. Kenar çubuğunun altındaki **AI** kartından AI sayfasını aç, yapay zekâ hizmetini seç, anahtarını yapıştır ve **Save and test**'e bas.
5. Bir YouTube, Twitch ya da Kick bağlantısı yapıştır ya da dosya yükle; PeakCut klipleri çıkarır.

## Sık takılınan yerler

- Windows'ta klasör yolu çok uzunsa (260 karakteri aşarsa) konuşma modeli yüklenmez; README kısa bir klasör (`C:\peakcut`) öneriyor.
- Bir yapay zekâ asistanı kurulumu senin yerine yaparsa önce klasörü sana sormalı (README: AGENTS.md bunu söylüyor).

## Bağlantılar

- Repo: https://github.com/haziqahmedqasmi/PeakCut
- Barındırılan sürüm: https://peakcut.live
- Issues: https://github.com/haziqahmedqasmi/PeakCut/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-10-4 videosu için hazırlandı: https://www.youtube.com/shorts/_AogH1VG_wc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
