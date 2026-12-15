---
repo: InukaAsith/TwinDesk
url: https://github.com/InukaAsith/TwinDesk
lisans: GPL-3.0
surum: v3.3.4 (2026-12-08)
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: 2026-W50
ozet: Mac, Windows, Linux bilgisayarlarını ve telefonu tek masa gibi çalıştıran; fare, klavye, ekran, dosya, pano ve aramaları hesapsız ve bulutsuz paylaştıran açık kaynak uygulama.
---

# TwinDesk — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

TwinDesk, birden çok bilgisayarı ve telefonu tek bir masa gibi kullandırır. Fareyi Mac'in ekranının kenarından itince PC'ye geçer, klavye de onunla gider. Birinde kopyalayıp öbüründe yapıştırırsın, dosyayı ekran kenarından sürükleyip bırakırsın. Öbür bilgisayarın uygulamalarını kendi pencerelerinde açabilir, tableti ikinci ekran yapabilir, telefonun aramalarını ve mesajlarını bilgisayardan cevaplayabilir, telefon kamerasını görüntülü görüşmede kullanabilirsin. ReZume özelliği başka cihaza geçtiğinde açık sekmeyi, videoyu ya da belgeyi oraya taşır.

Mac, Windows, Linux, Android, iPhone, iPad ve tarayıcıyla çalışır; iPhone ya da tarayıcı uygulama kurmadan `twindesk.local` adresine girerek katılabilir. Aynı Wi-Fi, USB kablosu, Tailscale ya da ortak ağ hiç yoksa Bluetooth ve doğrudan Wi-Fi bağlantısı kullanır. README'ye göre hesap, bulut ve telemetri yok; cihazlar yalnız birbirleriyle, uçtan uca şifreli konuşur. Lisansı GPL-3.0.

## Gereksinimler

- macOS 13 Ventura ya da üstü (Apple Silicon ya da Intel).
- Windows 10 ya da 11 (x64 ya da ARM64).
- Linux: X11 ya da Wayland, x86_64 ya da ARM.
- Android 10 ya da üstü (telefon, tablet, TV); kablosuz hata ayıklama (wireless debugging) üzerinden çalışan özellikler için Android 11.
- iPhone ve iPad: iOS 16 ya da üstü. App Store'da yok; ya uygulamasız TwinDesk Web, ya da AltStore/SideStore ile kendi Apple ID'nle imzalayarak kurulum.
- Her cihaza TwinDesk kurulur (iPhone'da TwinDesk Web kullanıyorsan gerekmez).
- Kaynaktan derlemek için Node.js 18+ ve yerel input hattı için Rust.

## Kurulum

En kolay yol, README'deki Download tablosundan cihazına uygun dosyayı Releases sayfasından indirmek (macOS `.dmg`, Windows kurulum `.exe` ya da Portable, Linux `.deb`, AppImage, Arch paketi, Android `.apk`, iPhone `.ipa`): https://github.com/InukaAsith/TwinDesk/releases

macOS'ta Homebrew ile:

```sh
brew install --cask inukaasith/twindesk/twindesk
```

Debian, Ubuntu, Mint ve Pop!_OS'ta APT deposuyla (`apt upgrade` ile güncel kalır):

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://inukaasith.github.io/twindesk-apt/twindesk.gpg | sudo tee /etc/apt/keyrings/twindesk.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/twindesk.gpg] https://inukaasith.github.io/twindesk-apt stable main" | sudo tee /etc/apt/sources.list.d/twindesk.list
sudo apt update && sudo apt install twindesk
```

NixOS'ta doğrudan çalıştırma: `nix run github:InukaAsith/TwinDesk`.

Android'de `.apk` dosyasını aç; Android "bilinmeyen uygulamalar" iznini sorar. Bildirim, mesaj ve Accessibility özelliklerini içeren **full app**'i README, bilgisayarın kablosuz hata ayıklama üzerinden kurmasını öneriyor.

iPhone ve iPad'de uygulama kurmadan: bilgisayardaki TwinDesk'te **TwinDesk Web**'i aç, aynı Wi-Fi'deki iPhone'da Safari'ye `twindesk.local` yaz (ya da QR kodu kamerayla okut) ve kodu bir kez gir. Uygulama istersen AltStore ya da SideStore'a şu kaynağı ekle: `https://raw.githubusercontent.com/InukaAsith/TwinDesk/main/altstore.json`. Ücretsiz Apple ID ile böyle kurulan uygulamalar 7 günde bir yenilenmelidir; AltStore ve SideStore bunu arka planda yapar.

Kaynaktan derleme (macOS, README'deki komutlar):

```sh
xcode-select --install          # Swift compiler for the helper
rustup target add aarch64-apple-darwin x86_64-apple-darwin
cd mac
npm install
npm run build:helper
npm start                       # run from source
npm run dist && npm run dmg     # build TwinDesk.app and TwinDesk-<version>-<arch>.dmg in mac/dist/
```

Windows (`windows` klasörü) ve Linux (`linux` klasörü) için derleme adımları README'nin "Build and run" bölümünde.

## İlk çalıştırma

README'nin "Get started" adımları:

1. TwinDesk'i her bilgisayara ve telefona indir (iPhone'da TwinDesk Web ile bu adımı atlayabilirsin).
2. İki cihazda da aç. Aynı ağda, Bluetooth'ta ya da telefon için USB kablosunda birbirlerini bulurlar.
3. Bir kez eşleştir: kodu karşılaştır ya da QR kodu okut (USB kablosunda yalnız Allow'a tıkla). Sonra kendiliğinden bağlanırlar.
4. İstediğin özellikleri aç. README'ye göre her özellik kapalı başlar ve açılana kadar yüklenmez.

macOS'ta ilk açılışta TwinDesk **Screen Recording**, **Accessibility** ve **Input Monitoring** izinlerini ister (bir kez; sonra General sayfası her iznin durumunu gösterir). Android telefonun ekranını, uygulamalarını ve kamerasını pencerelerde görmek için TwinDesk bir kez kablosuz hata ayıklamayı açmanda yol gösterir; dosya, pano, arama ve fotoğraflar onsuz çalışır.

## Sık takılınan yerler

- **İlk açılışta uyarı:** README'ye göre uygulamaların ücretli Apple Developer ID'si ya da Windows imza sertifikası yok, bu yüzden macOS ve Windows açmadan önce bir kez sorar. Aynı README'nin "Code signing policy" bölümü ise yalnız reponun GitHub Actions'ında derlenen Windows kurulum dosyalarının SignPath ile imzalandığını yazıyor.
- macOS'ta `.dmg` ile: uyarıda **Done**'a tıkla (Move to Bin değil), sonra System Settings › Privacy & Security bölümünde **Open Anyway**. "TwinDesk is damaged" derse README'nin komutu:

```sh
xattr -dr com.apple.quarantine /Applications/TwinDesk.app
```

- Windows'ta SmartScreen çıkarsa **More info › Run anyway**. Windows 11'de **Smart App Control** açıksa imzasız uygulamalar düğmesiz engellenir; README'ye göre onu kapatmak tek yol ve birçok Windows 11 sürümünde Windows'u yeniden kurmadan geri açılamıyor. Bu ayarı kapatmadan önce iyi düşün.
- Android 13 ve üstünde elle kurulan full app'te bildirim erişimi ve Accessibility gri görünebilir: Settings › Apps › TwinDesk › ⋮ › **Allow restricted settings**.
- Linux Wayland'da fare ve klavye için Setup ekranı bir kez yönetici izni ister ve yardımcı programın setgid `input` kopyasını kurar (README: `/dev/input` okumak yazılan her tuşu okumak demektir); General › Input access › Remove geri alır. Ardından bir kez oturumu kapatıp açmak gerekir.
- Linux'ta firewalld gelen UDP'yi engellerse hızlı input hattı açılmaz (README).
- Eşleştirdiğin her cihazı güncelle; yeni bir özellik iki tarafta da varsa açılır (README).
- Gizlilik: README'ye göre tek internet isteği GitHub sürümlerine yapılan güncelleme denetimi ve kapatılabilir.
- Açık sorunlar arasında Wayland'da 3.0.0'dan 3.3.x'e güncellemeden sonra farenin kenardan geçmemesi (#499) ve dosya aktarımının yarıda kesilmesi (#496) var; ayrıntı issues sayfasında.

## Bağlantılar

- Repo: https://github.com/InukaAsith/TwinDesk
- Site: https://twin-desk.vercel.app
- Sürümler: https://github.com/InukaAsith/TwinDesk/releases (son sürüm v3.3.4, 8 Aralık 2026)
- Kullanım kılavuzu: https://github.com/InukaAsith/TwinDesk/blob/main/docs/guide/README.md · Sorun giderme: https://github.com/InukaAsith/TwinDesk/blob/main/docs/guide/troubleshooting.md
- Issues: https://github.com/InukaAsith/TwinDesk/issues
- Video: Haftanın Popüler Repoları, 7–13 Aralık 2026 Pazartesi bölümü (listenin 8. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50 bölümü](../bolumler/2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=uBaBwABImDU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
