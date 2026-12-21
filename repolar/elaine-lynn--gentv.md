---
repo: Elaine-Lynn/GenTV
url: https://github.com/Elaine-Lynn/GenTV
lisans: MIT
surum: v3.7.35 (2026-12-17)
readme_tarihi: 2026-12-15
dogrulama: denenmedi
bolum: trend-short/t2026-12-20-1
ozet: Android TV ve Google TV'nin reklamlı ana ekranını reklamsız bir ana ekranla değiştiren, telefondan kurulup yönetilen açık kaynak launcher.
---

# GenTV — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Ana README Çince; adımlar reponun İngilizce README'sinden (README.en.md) alındı.

## Ne işe yarar

GenTV, Android TV ve Google TV için reklamsız bir ana ekran (launcher) ve ona eşlik eden bir Android telefon uygulaması (GenTV Remote). Açılış afişleri, "senin için önerilenler" vitrinleri ve rozetler yerine yalnız kullandığın uygulamalar, giriş kaynakları ve seçtiğin hareketli duvar kâğıdı kalır. Telefon uygulaması GenTV'yi televizyona kurar, depolamayı ve önbelleği gösterir, seçtiğin ön yüklü uygulamaları kapatır ya da kaldırır, kumanda ve klavye olarak çalışır. README'ye göre bilgisayar, root ya da hesap gerekmez; GenTV hiçbir şeyi kaldırmaz, her değişiklik kaydedilir ve geri alınabilir. Lisansı MIT.

README'nin kendi tablosuna göre yapamadıkları: televizyonun yazılımının ana ekrandan önce oynattığı açılış reklamlarını kaldıramaz; uygulama içi ve video reklamlarının hepsini engelleyemez; Samsung Tizen, LG webOS ve Hisense VIDAA televizyonlarda çalışmaz.

## Gereksinimler

- Android TV ya da Google TV 8.0 veya üstü çalıştıran bir televizyon, TV kutusu ya da projeksiyon cihazı (README: Sony, Philips, TCL, Xiaomi, Redmi, Hisense, Skyworth / Coocaa, Nvidia, Chromecast with Google TV gibi). Bazı yazılımlar uygulama kurmayı, ana ekranı değiştirmeyi ya da giriş kontrolünü engelleyebilir; modelin için reponun cihaz dizinine bak (docs/devices/README.md).
- Önerilen yol için Android 8.0 (API 26) veya üstü bir Android telefon, televizyonla aynı Wi-Fi ya da yerel ağda. iPhone uygulaması yok: iPhone'la "AI asistanıyla kurulum" ya da USB yolunu kullan.
- Televizyonda ADB hata ayıklamanın açık ve izin verilmiş olması (aşağıda).
- USB yolu için yalnız bir USB bellek; AI asistanı yolu için bilgisayarında komut çalıştırabilen bir asistan (README: Claude Code, Codex ya da Gemini CLI).

## Kurulum

README üç yol veriyor. Önce televizyonda ADB hata ayıklamayı aç (README'nin tablosundan):

- Çoğu Android TV / Google TV (Sony, Philips, TCL Google TV, TV kutuları): Settings → System (ya da Device Preferences) → About → **Android TV OS build** satırına 7 kez bas. Sonra Developer options'ta **USB debugging** ve varsa **Network debugging** seçeneğini aç.
- Yalnız "Wireless debugging" gösteren Android 11 ve üstü: Developer options → Wireless debugging → **Pair device with pairing code**; kodu GenTV Remote'a gir.
- Xiaomi, Redmi, TCL, Hisense, Skyworth / Coocaa ve öbür Çin pazarı televizyonlar: menü adları markaya göre değişir; About ya da Security altında "ADB debugging" ya da "Developer options" ara. Bazı yazılımlar bunu gizler ya da kaldırır. Markaya göre notlar: docs/devices/adb-by-brand.md.

Televizyon hata ayıklamaya izin isteyince **Always allow** seç. İşin bitince hata ayıklamayı yeniden kapat.

**1. Telefondan (önerilen):**

1. Telefona **GenTV Remote** uygulamasını kur: https://www.gentv.me/ ya da GitHub Releases sayfasından `gentv-mobile-*.apk`.
2. Televizyonda geliştirici seçeneklerini ve ağ ya da kablosuz hata ayıklamayı aç (yukarıda).
3. GenTV Remote'u aç, televizyonu seç ve televizyondaki eşleştirme ya da hata ayıklama sorusunu onayla.
4. **Install GenTV desktop** seçeneğine dokun; GenTV televizyonda açılır.

**2. AI asistanıyla:** Bilgisayarında komut çalıştırabilen bir asistana README'deki isteği olduğu gibi ver (`<TV IP>` yerine televizyonunun IP adresini yaz):

```text
Help me install GenTV from https://github.com/Elaine-Lynn/GenTV on my Android TV.
TV IP address: <TV IP>
Read docs/getting-started.md first, including "Instructions for an AI assistant".
Check my local tools, then use a compatible TV APK or build a Debug APK from source.
Install and open it over authorised ADB and verify the result.
Then make GenTV the default Home. Record the current Home first and keep the original launcher and my apps so I can switch back.
Remind me when I need to approve a prompt on the TV.
```

Eşleştirme ve kurulum sorularını televizyonda sen onaylarsın. Ayrıntılı adımlar docs/getting-started.md içinde; asistanların kuralları AGENTS.md'de.

**3. USB bellekle:** GitHub Releases'tan **TV APK'sını** (`gentv-tv-*.apk`, paket `com.gentv.tv`; telefon APK'sı değil) USB belleğe kopyala, televizyonun dosya yöneticisinde aç ve kuruluma izin ver. Bu yolda telefondan temizlik ve DNS süzgeci yok; bazı televizyonlar USB'den kurulumu engeller.

İndirdiğin dosyayı doğrulamak için: resmî sürümler tek bir sertifikayla imzalı (SHA-256 parmak izi README'de yazılı) ve her sürümde `SHA256SUMS.txt` var; denetim komutları docs/getting-started.md'nin "verify a download" bölümünde.

## İlk çalıştırma

1. GenTV televizyonda açıldıktan sonra kumandayla içinde gezinebildiğini denetle.
2. Telefon uygulamasında **Yes, make GenTV my home screen** seçeneğine dokun. Uygulama önceki ana ekranı kaydeder, özgün launcher'ı açık bırakarak GenTV'ye geçer ve Home tuşunu denetler. Yalnız denemek istersen **Just preview it, keep my home screen** seç: GenTV kurulur, ana ekran değişmez.
3. Sonra telefonu temizlik, kumanda, klavye ve ana ekran düzenleme için kullan: simge biçimi (TV afişi, yuvarlak köşeli kare, daire), satırda 4–8 uygulama, sıralama, klasör ve hareketli duvar kâğıdı. Aynı ağdaki telefondan gönderdiğin fotoğraf ya da video da duvar kâğıdı olabilir.

USB ile kurduysan GenTV'yi televizyonun Home ayarlarından seç.

## Sık takılınan yerler

- Xiaomi, TCL ve öbür Çin pazarı televizyonlarda yazılım çoğu zaman açılışta ya da Home tuşunda eski ana ekrana döner. README'ye göre telefon uygulaması bu durumda yalnız geçişi engelleyeni kapatan bir uyumluluk adımı önerir (docs/tv-care.md). Özgün launcher'ı elle kapatma: README bazı televizyonlarda bunun açılışta yalnız ADB ile düzelen siyah ekran bırakabileceğini söylüyor.
- Ön yüklü uygulama temizliğinde önce yedek al ve her seferinde birkaç uygulama değiştir; tamamen kaldırılan bir kullanıcı uygulaması yeniden kurulmalı. Kapatılan uygulamalar telefondan yeniden açılabilir.
- Açılış reklamları kalır: onları ana ekrandan önce televizyonun yazılımı oynatır.
- Kaldırmak için: televizyon ayarlarında özgün Home'u seç ve açıldığını denetle, istersen masaüstü profilini dışa aktar, sonra GenTV'yi televizyonun uygulama ayarlarından kaldır ve ADB hata ayıklamayı kapat.
- Hesap yok; anonim kullanım istatistikleri varsayılanda kapalı. Kaynaktan derlenen sürümler resmî servise hiç bağlanmaz (PRIVACY.md).

## Bağlantılar

- Repo: https://github.com/Elaine-Lynn/GenTV (İngilizce README: README.en.md)
- Site: https://www.gentv.me
- Sürümler: https://github.com/Elaine-Lynn/GenTV/releases (son sürüm v3.7.35, 17 Aralık 2026)
- Kurulum rehberi: https://github.com/Elaine-Lynn/GenTV/blob/main/docs/getting-started.md
- Markaya göre ADB: https://github.com/Elaine-Lynn/GenTV/blob/main/docs/devices/adb-by-brand.md
- Geliştirici belgeleri: CONTRIBUTING.md ve AGENTS.md (repoda)
- Issues: https://github.com/Elaine-Lynn/GenTV/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-20-1 videosu için hazırlandı: https://www.youtube.com/shorts/koakBgDPiPQ. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
