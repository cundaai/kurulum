---
repo: upscayl/upscayl
url: https://github.com/upscayl/upscayl
lisans: AGPL-3.0
surum: v2.15.0 (2024-12-25)
readme_tarihi: 2026-03-27
dogrulama: denenmedi
bolum: trend-short/t2027-01-02-3
ozet: Düşük çözünürlüklü görselleri yapay zekâ modelleriyle büyüten ücretsiz ve açık kaynak masaüstü uygulaması.
---

# upscayl — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Mart 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Upscayl, küçük ve düşük çözünürlüklü görselleri yapay zekâ modelleriyle (Real-ESRGAN) büyüten bir masaüstü uygulaması. Linux, macOS ve Windows'ta çalışır. README'ye göre ayrıntıları tahmin ederek tamamlar: kaybolan gerçek ayrıntıyı geri getirmez, bulanık ya da odağı kaçmış fotoğrafı düzeltmez. Lisansı AGPL-3.0.

## Gereksinimler

- Vulkan destekli ekran kartı. README, tümleşik ekran kartlarının çoğunda çalışmadığını yazıyor.
- macOS 12 ve üstü, Windows 10 ve üstü ya da bir Linux dağıtımı.

## Kurulum

İndirme yeri: https://github.com/upscayl/upscayl/releases/latest ya da https://upscayl.org

**Windows:** `upscayl-x.x.x-win.exe` dosyasını indir, çift tıkla ve kurulum adımlarını izle.

**macOS:** `upscayl-x.x.x-mac.dmg` dosyasını indir, çift tıkla ve Upscayl simgesini Applications klasörüne sürükle. İlk açılışta Finder'da uygulamaya sağ tıklayıp "Open" de, çıkan pencerede yeniden "Open" seç. Homebrew ile:

```sh
brew install --cask upscayl
```

**Linux:** Dağıtımının uygulama mağazasında Flatpak ya da Snap olarak bulunabilir. Kurulumsuz kullanım için `upscayl-x.x.x-linux.AppImage` dosyasını indir, sağ tık → Permissions → "allow file to execute" seçeneğini işaretle ve çift tıkla. RPM, DEB ve ZIP dosyaları da var.

Kaynaktan çalıştırmak için (Node.js gerekir):

```sh
git clone https://github.com/upscayl/upscayl
cd upscayl

# INSTALL DEPENDENCIES
npm install

# RUN THE DEVELOPMENT SERVER LOCALLY
## YOUR LOGS WILL NOW APPEAR IN THE TERMINAL
npm run start
```

## İlk çalıştırma

README uygulama içindeki adımları anlatmıyor; kullanım rehberi https://docs.upscayl.org adresinde. Genel akış:

1. Uygulamayı aç ve büyütmek istediğin görseli seç.
2. Bir model seç ve çıktının kaydedileceği klasörü belirle.
3. İşlemi başlat; bitince sonucu asıl görselle karşılaştır.

README'nin önce ve sonra örnekleri: https://github.com/upscayl/upscayl/blob/main/COMPARISONS.MD

## Sık takılınan yerler

- Windows SmartScreen uyarı verirse README "More Info" ve ardından "Run Anyway" seçmeni söylüyor; dosyayı yalnız yukarıdaki resmî adreslerden indirdiysen böyle yap.
- Sonuçta belirgin fark yoksa görsel bulanık ya da odak dışı olabilir; README, Upscayl'ın bunun için doğru araç olmadığını yazıyor.
- Toplu işlemi yarıda kesince görseller yanlış ölçekte kalabilir; README işlemin bitmesini beklemeni öneriyor.
- Ekran kartın çalışmıyorsa uyumluluk listesine bak: https://github.com/upscayl/upscayl/wiki/Compatibility-List

## Bağlantılar

- Repo: https://github.com/upscayl/upscayl
- Site: https://upscayl.org · Belgeler: https://docs.upscayl.org
- Sürümler: https://github.com/upscayl/upscayl/releases
- Sorun giderme: https://github.com/upscayl/upscayl/wiki/Troubleshooting
- Ek modeller: https://github.com/upscayl/custom-models
- Issues: https://github.com/upscayl/upscayl/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-02-3 videosu için hazırlandı (video henüz yayında değil). Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
