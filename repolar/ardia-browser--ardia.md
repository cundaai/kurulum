---
repo: ardia-browser/ardia
url: https://github.com/ardia-browser/ardia
lisans: GPL-3.0
surum: v0.2.49 (2026-11-27)
readme_tarihi: 2026-11-27
dogrulama: denenmedi
bolum: 2026-W48
ozet: Arc'ın kenar çubuğunu ve Dia'nın görünümünü gerçek Chromium üzerinde sunan, reklam ve takipçi engelleyicisi içinde gelen ücretsiz ve açık kaynak Mac tarayıcısı.
---

# ardia — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Ardia, Mac için ücretsiz ve açık kaynak bir tarayıcı: Arc'taki kenar çubuğu düzenini ve Dia'nın cilasını gerçek Chromium (158) üzerinde birleştirir. WebKit ya da Electron değil; her pencere Chrome'un kendi framework'ü, bu yüzden siteler, eklentiler ve DevTools Chrome'daki gibi davranır. Google'ın arka plan servisleri çıkarılmış, tam uBlock Origin (çerez uyarıları dahil) içinde geliyor; çökme raporları isteğe bağlı.

README'deki öne çıkanlar: adres çubuğunu kenar çubuğuna taşıyıp sayfayı pencerenin en üstüne kadar uzatma, bir pencerede üç bölmeye kadar yan yana sayfa, sekme değişince köşede süzülen video, Chrome Web Store eklentileri, her profil için ayrı giriş, geçmiş ve renk, Chrome, Safari, Firefox, Arc, Dia ve diğerlerinden içe aktarma (Arc'ın space'leri ve temaları dahil), kendi iCloud Drive'ın üzerinden uçtan uca şifreli eşitleme, `⌘L` komut çubuğu ve kullanılmayan sekmeleri uyutma. Dağıtılan hâli GPL-3.0; Ardia'nın kendi kaynak dosyaları Apache-2.0.

## Gereksinimler

- macOS 14 Sonoma ya da üstü, Apple Silicon. Intel Mac desteklenmiyor (README'deki tablo).
- Kendin derlemek için README: Xcode 26+, CocoaPods, Node 24 (`.nvmrc` içinde sabit), pnpm 12. Hazır motor yaklaşık 110 MB'lık tek seferlik indirme, yalnız Apple Silicon.
- Telefon için iPhone'da TestFlight sürümü, Android'de APK var.
- Linux masaüstü sürümü x86-64, Wayland ya da X11 için; ayrıntısı `docs/linux-port.md` belgesinde.

## Kurulum

Kolay yol: README'deki "Download Ardia 0.2.49 for Mac" bağlantısından 136 MB'lık DMG'yi indir ve uygulamayı Applications klasörüne sürükle (Apple tarafından notarize edilmiş). Homebrew ile:

```bash
brew install ardia-browser/tap/ardia
```

Her günün düzeltmelerini içeren nightly sürüm için: `brew install ardia-browser/tap/ardia@nightly`.

Linux'ta Releases sayfasındaki paketlerden biri (README'den): `sudo apt install ./Ardia-<version>-linux-x64.deb`, `sudo dnf install ./Ardia-<version>-linux-x64.rpm` ya da `flatpak install --user ./Ardia-<version>-linux-x64.flatpak`; AppImage, tarball ve Arch kaynak paketi (`makepkg -si`) de var. Ayrıntılar: docs/linux-port.md › Installing on Linux.

Mac'te kaynaktan derlemek için (repo klasöründe, README'nin "Run it" bölümü; README klonlama komutunu ayrıca yazmıyor):

```bash
pnpm install
```

```bash
pnpm pods
```

Bir terminalde Metro'yu başlat:

```bash
pnpm dev
```

Başka bir terminalde Debug uygulamasını derleyip aç (kendi verisiyle, `~/Library/Application Support/Ardia Dev` ya da `ARDIA_DATA_DIR`):

```bash
pnpm macos
```

## İlk çalıştırma

Ardia'yı açtığında Chrome, Safari, Firefox, Arc, Dia ve diğer tarayıcılardan yer imlerini, geçmişi, parolaları ve girişleri içe aktarabilirsin. Sonra README'deki kısayollarla dene: `⌘T` yeni sekme, `⌘L` komut çubuğu (sekme, geçmiş ve yer imi arar, hesap yapar), `⌘S` kenar çubuğu, `⌘W` kapat, `⇧⌘T` kapananı geri aç, `⌘1–⌘9` sekme seç. Bir sekmeyi sayfanın üstüne sürükleyince bölünmüş görünüm açılır; bir sekmeyi başka bir sekmenin üstüne bırakınca grup olurlar. `⌥⌘N` kenar çubuğu olmayan küçük bir pencere açar, `⌥⌘K` dokunmadığın sekmeleri "Recently Cleaned" altına toplar. Eklentiler için Chrome Web Store'daki **Add to Ardia** düğmesi yeterli.

## Sık takılınan yerler

- Netflix ve DRM'li yayınlar Chromium'da değil WebKit'te açılır; Widevine desteği Google'ı bekliyor. Passkey desteği kısmi (README'deki tablo).
- Kendi derlediğin sürümde passkey'ler ve kayıtlı kartlar çalışmaz; bunlar projenin takım kimliğiyle imzalanmış sürüm ister (README).
- `main` dalının motoru son sürümünkünden yeniyse hazır motor bulunmayabilir; README bir sürüm etiketinden (örneğin `v0.2.30`) çalışmayı ya da `packages/ardiacore/scripts/fetch-engine.sh --nearest` ile en yakın hazır motoru kullanmayı öneriyor.
- Motoru (`engine/` altındakileri) değiştirmek kaynaktan Chromium derlemesi ister; ilk derleme yaklaşık iki saat sürer (`docs/engine-build.md`).

## Bağlantılar

- Repo: https://github.com/ardia-browser/ardia
- Site: https://ardia.dev · yenilikler: https://ardia.dev/release-notes · nightly: https://ardia.dev/nightly
- Telefon: iPhone (TestFlight) https://testflight.apple.com/join/yXHasDmr · Android APK Releases sayfasında
- Belgeler: docs/linux-port.md · docs/engine-build.md · docs/dia-feature-parity.md · docs/releasing.md
- Sürümler: https://github.com/ardia-browser/ardia/releases (son sürüm v0.2.49, 27 Kasım 2026)
- Issues: https://github.com/ardia-browser/ardia/issues · Discord: https://discord.gg/TdhuXrbcA6
- Video: Haftanın Popüler Repoları, 23–29 Kasım 2026 bölümü (listenin 5. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W48 bölümü](../bolumler/2026-W48.md) videosu için hazırlandı: https://www.youtube.com/watch?v=qD5hwLwbUyM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
