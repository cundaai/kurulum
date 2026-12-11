---
repo: mxhm11cr/WSM
url: https://github.com/mxhm11cr/WSM
lisans: Apache-2.0
surum: v0.2.6 (2026-12-06)
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: trend-short/t2026-12-10-3
ozet: Arka planda sanal bir macOS çalıştırıp Mac uygulamalarını Windows masaüstünde kendi pencerelerinde açan, henüz geliştirme aşamasındaki araç.
---

# WSM — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

WSM (Windows Subsystem for macOS), WSL'den esinlenen bir araç: arka planda sanal bir macOS çalıştırır ve desteklenen Mac uygulamalarını Windows uygulamalarının yanında kendi pencerelerinde gösterir. Uygulama pencereleri Windows görev çubuğuna bağlanır; Başlat menüsü ve masaüstü kısayolları, ortak pano ve Windows sürücülerine erişim vardır. Boşta kalınca çalışma ortamı duraklayıp gerektiğinde devam edebilir. README'de Xcode, iOS Simulator, GarageBand ve Safari örnekleri var. README'ye göre proje **henüz geliştirme aşamasında, tam kararlı değil**; donanım ve uygulama uyumluluğu değişkenlik gösteriyor. WSM bağımsız bir proje; Apple ya da Microsoft ile bağı yok. Lisansı Apache-2.0.

## Gereksinimler

- Windows 10 (21H2 ya da üstü) veya Windows 11, Intel/AMD x64; Windows 11 ARM64 aynı kurulum dosyasıyla x64 öykünmesi üzerinden çalışır (README'ye göre birkaç kat daha yavaş).
- x64 donanım hızlandırması için: firmware'de sanallaştırma açık, Windows Hypervisor Platform kurulu ve çalışır durumda.
- En az 6 GB RAM; Xcode için bilgisayarda en az 8 GB, iOS Simulator için en az 16 GB RAM (macOS'a en az 8 GB ve tercihen 6 ya da daha çok vCPU ayrılarak, WSM Settings'ten).
- Vulkan destekli GPU; SSD ve macOS için yeterli boş disk önerilir (README'ye göre kurulumdan sonra temiz çalışma ortamı yaklaşık 20 GB).
- İlk kurulum için internet bağlantısı: paket macOS disk görüntüsü içermez, kurulum macOS'u Apple'dan indirir.

## Kurulum

README kurulumu komut satırıyla anlatmıyor: kurulum indirilen bir Windows kurulum dosyasıyla yapılıyor. README'deki adımlar:

1. [WSM-Setup-0.2.6.exe](https://github.com/mxhm11cr/WSM/releases/download/v0.2.6/WSM-Setup-0.2.6.exe) dosyasını indir.
2. Kurulum dosyasını çalıştır ve WSM'in kurulacağı yeri seç.
3. WSM'i aç ve macOS çalışma ortamını hazırlamak için kurulum sihirbazını izle.
4. Desteklenen bir uygulama ekle ya da kütüphaneden yerleşik bir uygulama seç; WSM'den ya da kısayolundan başlat.

README'ye göre donanım hızlandırmalı bir x64 PC'de, SSD üzerinde ilk kurulum macOS indirme ve kurulumu dahil yaklaşık 40–60 dakika sürer; yavaş disklerde ve ARM64'te çok daha uzun sürebilir.

Güncellemek için: Mac belgelerini kaydet, sistem tepsisinden WSM'den çık ve yeni kurulum dosyasını aynı kurulumun üzerine çalıştır; mevcut çalışma ortamı diski korunur, macOS yeniden indirilmez.

Kaynaktan derleme C++20, CMake, MSVC ve WebView2 SDK ister; README'nin "Building from source" bölümüne bak.

## İlk çalıştırma

Kurulum bittikten sonra WSM kütüphanesinden bir uygulama ekle ya da Dosya Gezgini'nden desteklenen bir Mac kurulum dosyasını aç. Uygulama kendi penceresinde açılır ve görev çubuğunda görünür. Tam kapatmadan sonraki ilk açılış, çalışma ortamı zaten açıkken uygulama başlatmaktan daha uzun sürer. README adım adım bir örnek uygulama kurulumu anlatmıyor; README'deki videolar (Xcode, iOS Simulator, GarageBand, Safari, App Library) akışı gösteriyor.

## Sık takılınan yerler

- AMD ve ARM64 desteği README'ye göre Intel bir PC'de geliştirici tarafından denendi; gerçek AMD ve ARM64 donanımda kapsam genişletiliyor. Platforma özgü bir sorun bildirirken WSM tanılama raporunu ekle.
- Yeni issue açmadan önce mevcut issue'ları ara; README bunu özellikle istiyor.

## Bağlantılar

- Repo: https://github.com/mxhm11cr/WSM
- Sürümler: https://github.com/mxhm11cr/WSM/releases
- Issues: https://github.com/mxhm11cr/WSM/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-10-3 videosu için hazırlandı: https://www.youtube.com/shorts/Jep4G6EN0NE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
