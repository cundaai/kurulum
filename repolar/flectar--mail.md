---
repo: flectar/mail
url: https://github.com/flectar/mail
lisans: AGPL-3.0
surum: v0.1.0-beta.1 (2026-12-03)
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: 2026-W50-2
ozet: E-postayı WebView kullanmadan Rust ile gösteren, boşta yaklaşık 20 MB bellek harcayan; e-posta, takvim ve kişileri bir araya getiren açık kaynak masaüstü ve mobil e-posta istemcisi.
---

# Flectar Mail — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulumun ayrıntıları reponun kendi belgesinden: docs/install.md (README oraya yönlendiriyor).

## Ne işe yarar

Flectar Mail, e-posta, takvim ve kişileri tek yerde toplayan, Rust ile yazılmış yerel (native) bir e-posta istemcisidir. Tarayıcı motoru taşımadığı için anında açılır; README'ye göre boşta yaklaşık 20 MB özel bellek kullanır (aynı posta kutusuyla Thunderbird'ün yaklaşık on ikide biri). E-postayı WebView'da açmaz: HTML ve CSS'i Rust ile yazılmış Blitz motoru, e-postadaki script'leri çalıştırmadan çizer. Uzak görseller sen izin verene kadar engellenir, böylece takip pikselleri okuduğunu bildiremez. Veri yerelde durur, bağlantı yokken de kullanılır. Gmail, Outlook ve Microsoft 365 ile IMAP, POP3, SMTP, JMAP, CalDAV ve CardDAV destekler. Sekmeler, konuşma görünümü, profiller, OpenPGP ve Thunderbird gibi istemcilerden içe aktarma var. Windows, macOS, Linux, Android ve iOS'ta çalışır. Lisansı AGPL-3.0.

## Gereksinimler

README'ye göre uygulama geliştirme aşamasında ve henüz kararlı değil; GitHub Releases'teki sürümler ön sürüm.

- Linux x64 ve arm64: Secret Service anahtarlığı gerekir (GNOME Keyring, KWallet ya da Secret Service'i açık KeePassXC). Debian paketi Debian 12+ ya da Ubuntu 22.04+ ister (install belgesi).
- Windows x64 ve arm64: imzasız ön sürümler.
- macOS 14+ (Apple silicon ya da Intel): ad-hoc imzalı, notarize edilmemiş.
- Android 8.0+ (arm64): imzalı APK.
- iOS 17+ (iPhone ve iPad): imzasız `.ipa`; AltStore, SideStore ya da Sideloadly ve Apple kimliğinle yüklenir.
- Kaynaktan derlemek için Rust araç zinciri (https://rustup.rs/).

## Kurulum

Dosyalar GitHub Releases'te: https://github.com/flectar/mail/releases/latest

- Linux: AppImage, Debian/Ubuntu `.deb`, Fedora/openSUSE/RHEL 10 `.rpm` ya da Flatpak paketi (Flathub'da değil).
- Windows: kurulum `.exe` ya da ZIP.
- macOS: DMG ya da uygulama ZIP'i. Uygulamayı Applications klasörüne taşıyıp oradan aç; başka yerdeki kopya bildirim göstermeyebilir (install belgesi).

Linux'ta indirdiğin paketi kurmak için install belgesindeki komutlar (x64 dosyaları; arm64 aynı yolla kurulur, hangisi gerektiğini `uname -m` söyler):

```bash
sudo apt install ./flectar-mail-<version>-linux-x64.deb
sudo dnf install ./flectar-mail-<version>-linux-x64.rpm
sudo zypper install ./flectar-mail-<version>-linux-x64.rpm
flatpak install --user ./flectar-mail-<version>-linux-x64.flatpak
flatpak run com.flectar.mail
```

Fedora ve Enterprise Linux'ta güncellemeleri sistemle birlikte almak için RPM deposu (install belgesi; ilk kurulumda deponun imza anahtarının parmak izini belgedekiyle karşılaştır):

```bash
sudo curl -fsSLo /etc/yum.repos.d/flectar-mail.repo https://flectar.github.io/mail/rpm/flectar-mail.repo
sudo dnf install flectar-mail
```

Kaynaktan derlemek için Rust araç zincirini kur, sonra (README ve install belgesi):

```bash
cargo run --bin flectar-mail
```

## İlk çalıştırma

1. Uygulamayı aç; karşılama ekranı hesap eklemeni ister.
2. Ücretsiz ve hemen çalışan yol: bir IMAP, POP3 ya da JMAP hesabı bağla.
3. Gmail ve Outlook ile oturum açma, OAuth anahtarı olmayan sürümlerde kapalı. Karşılama ekranındaki **Sign-in settings** dişlisinden kendi Google ya da Microsoft uygulama kaydını ekleyerek açabilirsin. Google uygulamasında Gmail API açık olmalı; takvim için CalDAV API ve Google Calendar API, kişiler için Google Contacts CardDAV API gerekir (install belgesi).
4. Bir mesaj düzgün görünmezse bu beklenen bir durum: README, HTML e-posta gösteriminin uygulamanın en deneysel kısmı olduğunu söylüyor; issues sayfasına bildirmeni istiyor.

## Sık takılınan yerler

- Gmail ile hazır oturum açma neden yok: README'ye göre Google OAuth doğrulaması her yıl bir CASA güvenlik değerlendirmesi istiyor; topluluk projesi olduğu için bunun tamamlanması sponsor desteğine bağlı. O zamana dek kendi OAuth kaydın ya da IMAP kullanılır.
- Linux'ta hesap eklerken anahtarlık hatası: parolalar ve token'lar yalnız sistem anahtarlığında tutulur; Secret Service sağlayıcısı yoksa hesap ekleme, eksik olanı söyleyen bir hatayla durur (install belgesi).
- Windows ve macOS'ta güvenlik uyarıları beklenir (imzasız ya da notarize edilmemiş sürümler); güncellemeler elle kurulur (install belgesi).
- Flatpak sürümünde tepsi simgesi yok; arka planda çalışmak için Settings → General → System integration altındaki "Keep running in the background" seçeneği kullanılır (install belgesi).

## Bağlantılar

- Repo: https://github.com/flectar/mail
- Site: https://flectar.com
- Kurulum belgesi: https://github.com/flectar/mail/blob/main/docs/install.md · Özellikler: https://github.com/flectar/mail/blob/main/docs/features.md · Ölçüm yöntemi: https://github.com/flectar/mail/blob/main/docs/performance.md
- Sürümler: https://github.com/flectar/mail/releases (son sürüm v0.1.0-beta.1, 3 Aralık 2026)
- Issues: https://github.com/flectar/mail/issues · Discord: https://discord.gg/Jk5TUhwdUx · Çeviri: https://translate.flectar.com/
- Video: Haftanın Popüler Repoları, 7–9 Aralık 2026 Çarşamba bölümü (listenin 5. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-2 bölümü](../bolumler/2026-W50-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=67TdTcGYh8s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
