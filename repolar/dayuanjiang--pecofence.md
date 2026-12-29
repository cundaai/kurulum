---
repo: DayuanJiang/PecoFence
url: https://github.com/DayuanJiang/PecoFence
lisans: Apache-2.0
surum: v0.5.7 (2026-12-25)
readme_tarihi: 2026-12-23
dogrulama: denenmedi
bolum: 2026-W52
ozet: Windows masaüstündeki simgeleri cam görünümlü kutulara toplayan ve yeni dosyaları kurallarla yerleştiren açık kaynak uygulama.
---

# PecoFence — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

PecoFence, Windows 10 ve 11 masaüstündeki dosya ve kısayolları "fence" denen cam görünümlü kutularda toplar. Stardock Fences'in açık kaynak alternatifi. Kutuları sekme gibi birleştirebilir, klasörleri canlı gösterebilir, dosya türüne ya da adına göre kural yazabilirsin; yeni dosyalar kendi kutusuna düşer, dosyanın asıl yeri değişmez. Ctrl + Alt + Space kutuları açık pencerenin üstüne getirir ve arama yapar. İçindeki `pecofence-cli` ile Claude Code, Codex ya da Cursor düzeni senin yerine ayarlayabilir. Lisansı Apache 2.0.

## Gereksinimler

- Windows 10 1809 ya da üstü (Microsoft Store sürümü için 2004 ya da üstü) veya Windows 11 22H2 ya da üstü.
- Ayarlar penceresi için Microsoft Edge WebView2 Runtime. Windows 11'de hazır gelir.

## Kurulum

Microsoft Store: https://apps.microsoft.com/detail/9MV6WG3XNWSX (Microsoft imzalı, kendiliğinden güncellenir, SmartScreen uyarısı çıkmaz).

winget ile (taşınabilir sürüm):

```powershell
winget install DayuanJiang.PecoFence
```

Elle: Releases sayfasından `pecofence-v<version>-x64-setup.exe` kurulum dosyasını ya da `pecofence-v<version>-x64-portable.zip` dosyasını indir. ZIP'in tamamını bir klasöre çıkarıp `pecofence.exe` dosyasını çalıştır.

## İlk çalıştırma

1. İlk açılışta dört kutu gelir: Programs, Folders, Files and documents ve Desktop (adlar seçtiğin dilde).
2. Ctrl + Alt + Space ile kutuları öne getir, yazarak ara; Enter açar, Esc geri döner.
3. Komut satırıyla PDF'ler için bir kutu ve kural (README örneğinden):

```powershell
pecofence-cli config export "$env:USERPROFILE\pecofence-before-ai.json"
pecofence-cli snapshot save before-cleanup
pecofence-cli fence create --title Docs
pecofence-cli rule add --name PDFs --ext pdf --to Docs --index 0
pecofence-cli rule apply
```

İlk iki satır ayarları yedekler. Store sürümü `pecofence-cli` komutunu PATH'e ekler; ZIP sürümünde `pecofence-cli.exe` dosyasının yolu yazılır.

## Sık takılınan yerler

- ZIP ve kurulum dosyası imzasız. SmartScreen çıkarsa README **More info → Run anyway** diyor; bunu istemiyorsan Store sürümünü kur.
- Ayarlar açılmıyorsa Windows 10'da WebView2 Runtime'ı Microsoft'tan kur.
- Uygulamadan çıkınca Windows'un kendi masaüstü simgeleri geri gelir.
- Ayarlar `%APPDATA%\PecoFence\config.json` dosyasında; `--portable` ile programın yanındaki klasörde tutulur.

## Bağlantılar

- Repo: https://github.com/DayuanJiang/PecoFence
- Site: https://pecofence.jiang.jp
- Kullanım kılavuzu: https://pecofence.jiang.jp/manual/
- Komut satırı: https://github.com/DayuanJiang/PecoFence/blob/main/docs/CLI.md
- Sürümler: https://github.com/DayuanJiang/PecoFence/releases

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52 bölümü](../bolumler/2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=6VXiO5Xqcy4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
