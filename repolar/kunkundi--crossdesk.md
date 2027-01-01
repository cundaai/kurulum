---
repo: kunkundi/crossdesk
url: https://github.com/kunkundi/crossdesk
lisans: GPL-3.0
surum: v1.7.14-1-20261228 (2026-12-28)
readme_tarihi: 2026-12-30
dogrulama: denenmedi
bolum: trend-short/t2026-12-31-1
ozet: Windows, macOS ve Linux bilgisayarları başka bir bilgisayardan, telefondan ya da tarayıcıdan yönetmeyi sağlayan açık kaynak uzak masaüstü programı.
---

# CrossDesk — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

CrossDesk, bir bilgisayarı uzaktan görüp yönetmeni sağlar. Yönetilecek bilgisayar 9 haneli bir kimlik (ID) ve şifre gösterir; başka bir bilgisayardan, iOS ya da Android uygulamasından veya tarayıcıdan bu bilgilerle bağlanırsın. README'ye göre çift bölmeli dosya aktarımı, metin panosu, monitör değiştirme, uzaktan ses, birden çok bilgisayarı aynı ekranda gösteren DeskHub ve aynı ağdaki cihazlar için doğrudan IP ile bağlanma var. Kendi sunucunda da çalıştırılabilir. Lisansı GPL-3.0.

README geliştirme dalını anlatıyor; indirdiğin sürümde hangi özelliklerin olduğunu sürüm notlarından denetle.

## Gereksinimler

Yönetilecek bilgisayar (host) için:

- Windows 10 ve üstü (x64 ya da x86)
- macOS 13.0 ve üstü (Intel ya da Apple Silicon)
- Linux: Ubuntu 20.04 ve üstü (amd64 ya da arm64)

Yalnız yönetmek için: iOS / iPadOS uygulaması, Android 8.0 ve üstü (arm64) ya da WebRTC destekleyen bir tarayıcı. Telefon ve tarayıcı yönetilen taraf olamaz.

## Kurulum

1. İşletim sistemine ve işlemcine uygun paketi [GitHub Releases](https://github.com/kunkundi/crossdesk/releases) sayfasından ya da [siteden](https://www.crossdesk.cn/) indir: Windows'ta kurulum dosyası ya da taşınabilir paket, macOS'ta `.pkg`, Linux'ta `.deb`.
2. Linux'ta var olan bir masaüstü için `crossdesk-linux-…deb`, ayrı bir Xfce masaüstü gereken sunucu için `crossdesk-virtual-desktop-xfce-…deb` seçilir; ikisinden yalnız biri kurulur.
3. iPhone ve iPad için uygulama [App Store](https://apps.apple.com/app/id6828859211)'da; Android'de imzalı APK kurulur.
4. Yöneten tarafta bir şey kurmak istemiyorsan [Web Client](https://web.crossdesk.cn/) tarayıcıda açılır.

Terminalden bağlanan ayrı bir istemci de var (README'de "development" olarak geçiyor; Node.js 22 ya da üstü ister):

```sh
npm install -g @chunkdash/crossdesk-cli@latest
crossdesk-cli doctor --json
crossdesk-cli 123456789
```

`123456789` yerine yönetilecek bilgisayarın 9 haneli kimliğini yaz; şifre ayrıca sorulur. Bağlantı salt okunur ve sessiz kipte başlar.

Kaynaktan derlemek için Git, Xmake 3.1.1 ya da üstü ve platformunun derleme araçları gerekir:

```bash
git clone --recurse-submodules https://github.com/kunkundi/crossdesk.git
cd crossdesk
```

Sonraki adımlar platforma göre değişir: [derleme rehberi](https://github.com/kunkundi/crossdesk/blob/dev/docs/BUILD_EN.md).

## İlk çalıştırma

1. Yönetilecek bilgisayarda CrossDesk'i aç, kimlik (ID) kipini seç, sunucuya bağlandığını gösteren durumu bekle. Kimlik ve şifre **Local Desktop** altında yazar.
2. Öbür cihazda 9 haneli kimliği girip **Connect** düğmesine bas.
3. Yönetilecek bilgisayarın şifresini gir. Şifre sabitse **Remember password** seçilebilir; sonraki bağlantılar **Recent Connections** altından açılır.

Aynı yerel ağda kimlik yerine IP ile bağlanmak için: yönetilecek bilgisayarda sol üstten **IP mode** seçilir, görünen adres ve port öbür cihaza yazılır (varsayılan port `52888`).

Dosya göndermek için oturum araç çubuğundaki klasör düğmesini aç; iki bilgisayarın klasörleri yan yana gelir, dosyalar aralarında sürüklenir.

## Sık takılınan yerler

- macOS'ta ilk açılışta Screen Recording ve Accessibility izinleri istenir; ekranın görünmesi ve klavye ile farenin çalışması bunlara bağlıdır.
- Yalnız tanıdığın cihazların bağlanmasını istiyorsan **Settings → General → Privacy → Manage trusted devices** altında cihaz ekleyip **Only allow trusted devices** seçeneğini aç. Bu kısıtlama varsayılan olarak kapalıdır.
- Birine geçici erişim vereceksen **Fixed password → Temporary password** ile süreli bir şifre üret. Süre dolunca yeni bağlantı engellenir, açık oturum sürer.
- IP ile bağlantıda yerel ağ ya da VPN, cihazlar arasında TCP ve UDP trafiğine izin vermelidir.
- Ağın proxy istiyorsa **Settings → General → Network** altından ayarlanır.

## Bağlantılar

- Repo: https://github.com/kunkundi/crossdesk
- Sürümler: https://github.com/kunkundi/crossdesk/releases
- Kullanım rehberi: https://github.com/kunkundi/crossdesk/blob/dev/docs/USER_GUIDE_EN.md
- Sık sorulanlar: https://github.com/kunkundi/crossdesk/blob/dev/docs/FAQ.md
- Issues: https://github.com/kunkundi/crossdesk/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-31-1 videosu için hazırlandı: https://www.youtube.com/shorts/DzJXz6T9ug4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
