---
repo: NYLLON-SOFTWARE/SignuDoc
url: https://github.com/NYLLON-SOFTWARE/SignuDoc
lisans: MIT
surum: v0.9.5 (2026-11-30)
readme_tarihi: 2026-11-20
dogrulama: denenmedi
bolum: 2026-W49-2
ozet: PDF yükleyip imza alanları yerleştirdiğin, imza bağlantıları gönderdiğin ve mühürlü kopyayı denetim sertifikasıyla sakladığın, kendi Vercel hesabında çalışan açık kaynak e-imza uygulaması.
---

# SignuDoc — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

SignuDoc, kendi kurumun için, kendi Vercel hesabında çalışan bir e-imza uygulaması. PDF yüklersin, alanları yerleştirirsin, imza bağlantılarını gönderirsin; imzalanmış, mühürlü kopya denetim sertifikasıyla birlikte sende kalır. GitHub açıklamasına göre DocuSign ile bağlantısı yok.

README'deki öne çıkanlar: koltuk başına ücret ve zarf kotası yok; ne kadar gönderebileceğin barındırma planlarına bağlı (ücretsiz Vercel, Neon ve Resend planları README'ye göre ayda yaklaşık 250 belge taşıyor). PDF'ler senin adına açılan özel bir Vercel Blob deposunda, geri kalan her şey Neon Postgres veritabanında durur. Her biten PDF ve denetim sertifikası, PDF okuyucuların değişikliği denetleyebildiği PAdES mühürü taşır; denetim kaydı hash zinciriyle tutulur ve kopyası olan herkes kurulumun herkese açık Verify sayfasında doğrulayabilir. İlk hesap yöneticidir; kimin hesap açabileceği, belgelerin ne kadar saklanacağı ve imzalayanın veri dışa aktarma ya da silme isteği yönetici ayarlarındadır. Yalnız imzalayan kişilerin hesap açması gerekmez. Lisansı MIT.

## Gereksinimler

- Yayına almak için: GitHub ve Vercel hesabı; Vercel'in kurulum sırasında açtığı ücretsiz Resend (e-posta), Neon (Postgres) ve Vercel Blob (dosya deposu).
- Gönderen adresi için kendi alan adın (DNS kayıtlarını ekleyebileceğin).
- Bilgisayarında denemek için: Node.js 24 ve Docker.

## Kurulum

**Vercel'e kurulum (README'nin ana yolu).** README'ye göre Vercel'de yazacak bir şey ya da açılacak terminal yok:

1. README'deki **Deploy to Vercel** düğmesine tıkla ve Vercel'e gir. SignuDoc'u GitHub hesabına kopyalar ve siteyi o kopyadan derler.
2. Vercel'in açmayı teklif ettiği üç şeyi ekle, her biri ücretsiz planda: Resend, Neon Postgres veritabanı ve özel Vercel Blob deposu.
3. **Deploy**'a tıkla. Derleme veritabanı tablolarını kendisi kurar.
4. Yeni siteni aç: kurumunun adını, yardım için yazılacak e-posta adresini gir ve ilk hesabı (yönetici) oluştur.
5. Gönderen adresini ayarla: Settings → Organization altında kendi alan adından bir adres gir; site eklenecek DNS kayıtlarını listeler ve kontrol eder.

**Bilgisayarında deneme.** Repoyu klonladığın klasörde:

```bash
npm install
cp .env.example .env
npm run db:start   # Postgres in Docker, with the schema applied
npm run dev        # SignuDoc at http://localhost:3000
```

Bu kipte dosyalar diskte kalır, e-postalar gönderilmez, `.data/outbox` klasörüne yazılır; dış hesap gerekmez. Ayrıntı reponun `docs/development.md` belgesinde.

## İlk çalıştırma

README'ye göre 5. adım bitene kadar e-posta yalnız Resend hesabındaki adrese gider; bu yüzden ürünü hemen denemenin yolu bir belgeyi kendine göndermek. Bir PDF yükle, imza alanlarını yerleştir, imza bağlantısını kendi adresine gönder ve imzala. Biten belgenin mühürlü kopyasını ve denetim sertifikasını indir, sonra kurulumunun Verify sayfasında doğrula. Yerel denemede bağlantılı e-postayı `.data/outbox` klasöründe bulursun.

README tıklama tıklama bir ilk belge örneği vermiyor; bu akış README'nin özellik anlatımından çıkarıldı.

## Sık takılınan yerler

- Vercel "One or more integration resources failed to provision" deyip durursa kopyanda sorun yok: Resend alan adını hâlâ kontrol ediyordur. Bir iki dakika bekle, sayfayı yenile ve **Redeploy**'a tıkla (README; ayrıntı `docs/self-hosting.md` içinde "If the first deployment fails").
- Yeni sürümler: Settings → SignuDoc → **Check for updates** yeni sürümü ve içeriğini gösterir; kopyandaki bir workflow GitHub reponda sürümle bir pull request açar, birleştirince Vercel günceller (README).
- Yöneticinin sildiği biten belge 14 gün sonra silinir; o sürede gönderene e-posta gider ve herhangi bir yönetici iptal edebilir (README).

## Bağlantılar

- Repo: https://github.com/NYLLON-SOFTWARE/SignuDoc
- Kendi sunucunda barındırma rehberi: https://github.com/NYLLON-SOFTWARE/SignuDoc/blob/main/docs/self-hosting.md (kendi alan adın, yeni kurulumu sıkılaştırma, güncel tutma, AB'de çalıştırma)
- Geliştirme: https://github.com/NYLLON-SOFTWARE/SignuDoc/blob/main/docs/development.md
- Sürümler: https://github.com/NYLLON-SOFTWARE/SignuDoc/releases (son sürüm v0.9.5, 30 Kasım 2026)
- Issues: https://github.com/NYLLON-SOFTWARE/SignuDoc/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 2 Aralık 2026 Çarşamba bölümü (listenin 4. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-2 bölümü](../bolumler/2026-W49-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=tqC0qDgWUKs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
