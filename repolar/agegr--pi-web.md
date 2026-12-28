---
repo: agegr/pi-web
url: https://github.com/agegr/pi-web
lisans: MIT
surum: v0.25.0 (2026-12-24)
readme_tarihi: 2026-12-22
dogrulama: denenmedi
bolum: trend-short/t2026-12-27-7
ozet: Pi coding agent'ını tarayıcıdan kullandıran yerel web arayüzü.
---

# Pi Web — kurulum ve ilk örnek

> **Bu belge, README'nin 22 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Pi Web, pi coding agent'ı için tarayıcıda çalışan yerel bir arayüzdür. Pi ile aynı ayar ve oturum dosyalarını kullanır: konuşmaları projeye göre görür, kaldığın yerden sürdürür, eski bir mesajdan yeni oturum ya da branch açarsın. Dosyalara, Git diff'lerine, bağlam kullanımına ve maliyete aynı ekrandan bakılır; sağlayıcı girişi, modeller, plugin ve skill'ler de buradan yönetilir. Lisansı MIT.

## Gereksinimler

- Masaüstü uygulaması için macOS 13.5 ya da üstü, veya Windows 10 / 11.
- npm ile çalıştırmak için Node.js 22.19.0 ya da üstü (`node --version` ile bak).
- Bir model sağlayıcısında hesap ya da API anahtarı; Pi Web içinden girilir.

## Kurulum

Masaüstü uygulaması: Releases sayfasından Mac (Apple silicon ya da Intel) veya Windows (x64 ya da Arm64) zip dosyasını indir. Mac'te Pi Web'i Applications klasörüne taşı; Windows'ta zip'i kalıcı bir klasöre çıkarıp **Pi Web.exe** dosyasını çalıştır.

Kurmadan, npm ile:

```bash
npx @agegr/pi-web@latest
```

`pi-web` komutunu kalıcı kurmak için:

```bash
npm install -g @agegr/pi-web@latest
pi-web
```

Docker için reponun `docs/docker.md` belgesine bak.

## İlk çalıştırma

1. `pi-web` çalışınca tarayıcı açılır. Açılmazsa http://127.0.0.1:30141 adresine git.
2. Sağlayıcı girişini ya da API anahtarını ve modeli Pi Web'in içinden ayarla.
3. Proje klasörünü seçip yeni bir oturum başlat.

Başka port ve tarayıcı açmadan başlatma örneği:

```bash
pi-web -p 8080 --no-open
```

Çalışan sunucular için `pi-web status`, durdurmak için `pi-web stop`. Güncellemek için önce `pi-web stop`, sonra `pi-web update`.

## Sık takılınan yerler

- Mac'te ilk açılışta System Settings → Privacy & Security bölümünden **Open Anyway** seçilir. Windows'ta SmartScreen uyarısında **More info**, sonra **Run anyway**.
- Pi Web'e ulaşabilen herkes agent üzerinden bilgisayarında komut çalıştırabilir. Başka cihazlara açacaksan uzun, rastgele bir parola koy ve yalnız güvendiğin ağda kullan. Parola bağlantıyı şifrelemez; internet üzerinden HTTPS reverse proxy ya da VPN gerekir.
- Arayüz dilleri arasında Türkçe README'de geçmiyor; dil Settings → General → Language altından değişir.

## Bağlantılar

- Repo: https://github.com/agegr/pi-web
- Tarayıcı demosu: https://agegr.github.io/pi-web/
- Pi coding agent: https://github.com/earendil-works/pi
- Sürümler: https://github.com/agegr/pi-web/releases
- Issues: https://github.com/agegr/pi-web/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-27-7 videosu için hazırlandı: https://www.youtube.com/shorts/3DuZDT5AtDg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
