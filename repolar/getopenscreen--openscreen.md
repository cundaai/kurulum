---
repo: getopenscreen/openscreen
url: https://github.com/getopenscreen/openscreen
lisans: MIT
surum: v2.5.0 (2026-12-11)
readme_tarihi: 2026-12-02
dogrulama: denenmedi
bolum: trend-short/t2026-12-19-1
ozet: Ekran kaydını alıp yakınlaştırma, kamera ve altyazıyla paylaşmaya hazır ürün tanıtım videosuna çeviren açık kaynak masaüstü uygulaması.
---

# OpenScreen — kurulum ve ilk örnek

> **Bu belge, README'nin 2 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenScreen, ekranını kaydedip sonucu X, Reddit, YouTube, bir belge sayfası ya da tanıtım sayfası için hazır ürün tanıtım videosuna çeviren bir masaüstü uygulaması. README'ye göre belirli bir pencereyi ya da bütün ekranı kaydeder; mikrofon ve sistem sesini alır; kamerayı resim içinde resim olarak köşeye koyar; imleci izleyen otomatik ya da elle yakınlaştırma yapar; seslendirme için altyazıyı internete göndermeden bilgisayarda çıkarır. README kişisel ve ticari kullanım için tamamen ücretsiz olduğunu, hiçbir özelliğin ücretli sürüme ayrılmadığını yazıyor. Proje aktif geliştirmede: README, `.openscreen` proje biçiminde ve CLI'da zaman zaman uyumu bozan değişiklikler olabileceğini söylüyor. Lisansı MIT.

## Gereksinimler

README'deki sistem gereksinimleri:

- Windows: 1903 ve üstü (build 18362), en az Intel 8. nesil ya da AMD Ryzen 2000; önerilen Windows 11 ve Intel 12. nesil ya da Ryzen 4000.
- macOS: 13 (Ventura) ve üstü (kayıt için ScreenCaptureKit gerekiyor).
- Linux: X11'de ek bir şey gerekmez; Wayland'de kayıt için `xdg-desktop-portal` ve PipeWire, sistem sesi için PipeWire gerekir. Bunlar yoksa kayıt, daha az özellikle tarayıcı üzerinden yapılır.
- RAM: en az 8 GB, önerilen 16 GB.

## Kurulum

macOS (Homebrew):

```bash
brew install --cask openscreen
```

Ya da Releases sayfasından `.dmg` dosyasını indirip OpenScreen'i Applications klasörüne sürükle. README'ye göre 1.9.0 ve sonraki sürümler Apple tarafından imzalı ve onaylı, Gatekeeper engellemez.

Windows için önerilen yol Microsoft Store; terminalden:

```powershell
winget install --source msstore OpenScreen
```

Store'a erişemiyorsan Releases sayfasındaki `.exe` kurucusu da var (x64 ve ARM64 ayrı; ARM64 cihazda ARM64 sürümünü al). Bu kurucu imzalı değil, Windows SmartScreen uyarı gösterir; README "More info" → "Run anyway" yolunu ve dosyayı yalnız Releases sayfasından indirmeyi söylüyor.

Linux için Releases sayfasındaki paketlerden dağıtımına uyanı:

```bash
sudo apt install ./Openscreen-Linux-*.deb
```

```bash
sudo dnf install ./Openscreen-Linux-*.rpm
```

```bash
sudo pacman -U Openscreen-Linux-*.pacman
```

```bash
chmod +x Openscreen-Linux-*.AppImage
./Openscreen-Linux-*.AppImage
```

Nix ile kurmadan denemek için `nix run github:getopenscreen/openscreen`, kullanıcı profiline kurmak için `nix profile install github:getopenscreen/openscreen`. NixOS ve Home Manager modülleri README'de anlatılıyor (`programs.openscreen.enable = true;`).

## İlk çalıştırma

1. macOS'ta ilk açılışta System Settings > Privacy & Security bölümünden iki izni ver: Screen Recording ve Accessibility. README'ye göre ikisi verilmeden kayıt başlamaz. Linux'ta masaüstü ortamına göre ekran kaydı izni gerekebilir.
2. Kaydedeceğin pencereyi ya da bütün ekranı seç, mikrofon ve sistem sesini istediğin gibi aç.
3. Kaydı bitirince düzenleyicide yakınlaştırmaları, kamera kutusunu, arka planı ve altyazıyı ayarlayıp dışa aktar.

README adım adım bir "ilk video" örneği vermiyor; 2. ve 3. adımlar README'deki özellik listesinden çıkarıldı. Ayrıntılı kullanım için sitedeki belgelere bak.

## Sık takılınan yerler

- macOS 15 ve sonrası ekran kaydı iznini belli aralıklarla yeniden sorar; README bunun macOS'tan geldiğini, kurulumda sorun olmadığını söylüyor. Soruldukça yeniden izin ver.
- 1.9.0'dan eski bir sürümden geçiyorsan eski izinler yeni sürüme taşınmaz. Kayıt başlamıyorsa System Settings > Privacy & Security altında OpenScreen'in Screen Recording ve Accessibility kayıtlarını sil, uygulamayı yeniden aç ve izinleri yeniden ver.
- macOS'ta neyin kaydedileceğini seçtiğin anda uygulama kapanıyorsa, son pencere kapanınca uygulamaları kapatan bir yardımcı araç (README'nin örneği Vorssaint'in "Quit on close" seçeneği) sebep olabilir; OpenScreen'i o aracın istisnalarına ekle.
- Windows 10'da OpenScreen 2.0.0'ın kayıt çubuğu tıklanmıyorsa README şunu öneriyor, sonra uygulamayı tepsi simgesinden kapatıp yeniden aç (çubuk bu durumda kayıtta görünebilir):

```powershell
setx OPENSCREEN_DISABLE_CONTENT_PROTECTION 1
```

- AppImage "sandbox" hatasıyla açılmıyorsa:

```bash
./Openscreen-Linux-*.AppImage --no-sandbox
```

- Linux'ta sistem sesi PipeWire ister (Ubuntu 22.04+ ve Fedora 34+ öntanımlı); yalnız PulseAudio olan eski kurulumlarda sistem sesi alınamayabilir, mikrofon yine çalışır. Wayland'de tıklama efektleri için fareye okuma erişimi gerekir (udev kuralı ya da `input` grubu; sitedeki "Mouse clicks on Wayland" bölümü).

## Bağlantılar

- Repo: https://github.com/getopenscreen/openscreen
- Site ve belgeler: https://getopenscreen.com/ · sistem gereksinimleri: https://getopenscreen.com/docs/installation#system-requirements · SSS: https://getopenscreen.com/docs/faq
- Sürümler: https://github.com/getopenscreen/openscreen/releases (son sürüm v2.5.0, 11 Aralık 2026)
- Microsoft Store: https://apps.microsoft.com/detail/9MXQ1HQJL5G5
- Issues: https://github.com/getopenscreen/openscreen/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-19-1 videosu için hazırlandı: https://www.youtube.com/shorts/rR5xYwAN1zk. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
