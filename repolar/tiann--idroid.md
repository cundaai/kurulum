---
repo: tiann/iDroid
url: https://github.com/tiann/iDroid
lisans: GPL-3.0
surum: v0.5 (2026-12-11)
readme_tarihi: 2026-12-11
dogrulama: denenmedi
bolum: trend-short/t2026-12-12-2
ozet: Değiştirilmemiş iOS'u Android telefonda, root ya da flash gerektirmeden sıradan bir uygulamanın içinde çalıştıran açık kaynak proje.
---

# iDroid — kurulum ve ilk örnek

> **Bu belge, README'nin 11 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine, KNOWN-ISSUES.md dosyasına ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

iDroid, değiştirilmemiş bir iOS sistemini Android telefonda, ana ekrana ve uygulamalara kadar, sıradan bir uygulamanın içinde çalıştırır. Root ya da flash gerekmez, Android sistemine ve verilerine dokunmaz. İşlemci emülasyonu ve hypervisor yoktur: iOS kodu telefonun arm64 işlemcisinde doğrudan çalışır, Apple'ın XNU çekirdeğinin yerini `ikernel` adlı küçük bir program alır. Desteklenen GPU'larda Metal, Vulkan'a çevrilerek ekran yenileme hızına kadar (en çok 120 FPS) çizilir; öbürlerinde CPU ile çizilir. İnternete Android'in bağlantısı üzerinden çıkar; şifrelenmemiş `.ipa` dosyaları kurulabilir (App Store indirmeleri şifreli olduğu için çalışmaz). README'ye göre proje geliştirme aşamasında: eksikler ve pürüzler beklenmeli. iDroid'in içinde Apple yazılımı yoktur; firmware kurulumda Apple'ın sunucularından cihaza indirilir. Lisansı GPL-3.0.

## Gereksinimler

README'deki tablo (uygulamanın kurulum rehberi cihazı kendisi de denetler):

- İşlemci: LSE atomics destekli arm64
- Kernel: Linux 5.13 ya da üstü (bazı cihazlarda 5.10)
- Bellek: 8 GB RAM
- Boş alan: 50 GB (telefonda hazır bir IPSW dosyası kullanılırsa daha az)
- GPU: isteğe bağlı; desteklenen GPU'larda (Qualcomm Adreno) Vulkan ile donanım çizimi, yoksa CPU ile çizim
- Firmware: iPhone 14 için iOS 27.2.1, kurulumda Apple'ın sunucularından indirilir. Bu Apple'ın yazılımıdır ve Apple'ın lisansına tabidir; README'ye göre bu lisansa uymak kullanıcının sorumluluğundadır.

Güncel cihaz ve GPU uyumluluğu için: KNOWN-ISSUES.md.

## Kurulum

1. Son `iDroid-*.apk` dosyasını Releases sayfasından indir, kur ve aç: https://github.com/tiann/iDroid/releases/latest
2. İlk açılıştaki kurulum rehberini izle (README'deki adımlar):
   - **Check device:** işlemci, kernel, bellek, depolama ve GPU denetlenir.
   - **Allow processes:** Android'in alt süreç ("phantom process") sınırı kaldırılır (Android 13 ve üstünde Developer options, Android 12'de ADB) ve arka planda çalışmaya izin verilir.
   - **Get firmware:** gerekli firmware (~11 GB, kaldığı yerden sürer) Apple'ın sunucularından indirilir ya da telefonda zaten duran bir IPSW dosyası seçilir.
   - **Prepare:** firmware telefonda açılıp hazırlanır (yaklaşık iki dakika).

Telefon yerine Docker: README'ye göre iDroid, `arm64` bir Linux makinede (Linux 5.13+) ya da Apple Silicon Mac'te (OrbStack, Docker Desktop ya da Colima ile) Docker'a en az 8 GB RAM ve ~40 GB boş disk ayrılarak da çalışır:

```sh
docker run --rm -it \
  --platform linux/arm64 \
  --security-opt seccomp=unconfined \
  -p 127.0.0.1:8080:8080 \
  -v idroid-data:/data \
  ghcr.io/tiann/idroid:latest
```

Image'da Apple firmware'i yoktur: ilk açılışta ~11 GB firmware Apple'ın sunucularından `idroid-data` volume'üne indirilir; sonraki çalıştırmalar aynı volume'ü kullanır.

## İlk çalıştırma

- Telefonda: kurulum rehberi bitince **Boot iOS**. İlk açılış, yeni geri yüklenmiş bir iPhone gibi Apple logosunda birkaç dakika sürer. Sonraki açılışlar bir dakikanın altında doğrudan ana ekrana gelir (kilit ekranı yoktur, yan tuş kilitlemez).
- Uygulama kurmak: bir `.ipa` dosyasını iDroid'e paylaş ya da *"Install in iOS"* ile aç; şifrelenmemiş build'ler ana ekrana kurulur.
- Docker'da: sistem açılınca tarayıcıda http://127.0.0.1:8080 adresindeki etkileşimli görüntüleyiciyi aç.

## Sık takılınan yerler

- Hata bildirmeden önce KNOWN-ISSUES.md okunmalı; listede olan sorun için yeni issue açılmaması isteniyor.
- v0.1 ile hazırlanan sistemler v0.2'deki düzeltmeleri almaz: KNOWN-ISSUES.md'ye göre önce v0.1'i kaldır, son sürümü kur ve firmware'i yeniden indirip hazırlat.
- v0.5 ve `main` dalında hâlâ açık olanlardan biri: iOS, Wi-Fi'yi kapalı ve hücresel servisi yok gösterir; internete Android'in bağlantısı üzerinden çıkar (KNOWN-ISSUES.md).
- Log paylaşmak için: sorundan hemen sonra, uygulamayı yeniden açmadan iDroid simgesine uzun bas → **Settings** → **Share logs**; her açılış logun üzerine yazar. ZIP dosyasını bug report'a ekle.
- Uygulamadan başka bir yere geçince iOS arka planda çalışmayı sürdürür; uygulamayı zorla durdurmak ya da kaldırmak iOS'u düzgünce kapatır.

## Bağlantılar

- Repo: https://github.com/tiann/iDroid
- Site ve etkileşimli önizleme: https://idroid.run/
- APK ve sürümler: https://github.com/tiann/iDroid/releases (son sürüm v0.5, 11 Aralık 2026)
- Bilinen sorunlar: https://github.com/tiann/iDroid/blob/main/KNOWN-ISSUES.md
- Kaynaktan derleme: https://github.com/tiann/iDroid/blob/main/docs/building.md · Mimari: https://github.com/tiann/iDroid/blob/main/docs/architecture.md
- Issues: https://github.com/tiann/iDroid/issues · Tartışmalar: https://github.com/tiann/iDroid/discussions
- Video: Haftanın Popüler Repoları, 12 Aralık 2026 tek repoluk Short

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-12-2 videosu için hazırlandı: https://www.youtube.com/shorts/sxL4ZpavNUE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
