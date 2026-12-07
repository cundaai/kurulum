---
repo: NdoleStudio/httpsms
url: https://github.com/NdoleStudio/httpsms
lisans: AGPL-3.0
surum: v1.2.1 (2026-08-23)
readme_tarihi: 2026-11-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-06-3
ozet: Android telefonu basit bir HTTP API ile SMS gönderip alan bir SMS gateway'e çeviren açık kaynak servis.
---

# httpsms — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Kasım 2026 tarihli hâline göre yazıldı; hazır hizmetle başlama ve ilk SMS adımları projenin belgelerinden (https://docs.httpsms.com, 7 Aralık 2026) alındı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

httpSMS, Android telefonunu bir SMS gateway olarak kullanmanı sağlayan bir servis. Basit bir HTTP API'a istek atıyorsun, servis telefonuna bildirim gönderiyor ve telefon SMS'i yolluyor. Telefona gelen SMS'ler de senin webhook endpoint'ine iletilebiliyor. README'de uçtan uca şifreleme, mesaj süresi dolması ve yük altında geri basınç (back pressure) gibi özellikler listeleniyor. Hazır bulut hizmeti (httpsms.com) var; README ayrıca Docker ile kendi sunucunda barındırmayı adım adım anlatıyor. Backend Go ile yazılmış, lisansı AGPL-3.0.

**Ücretsiz kullanım sınırı:** hazır hizmette (httpsms.com) ücretsiz plan ayda 200 SMS'e kadar gönderim ve alımı kapsıyor; daha fazlası ücretli planlarda. Bu bilgi README'de yok; sitenin fiyat bölümünden 6 Aralık 2026'da okundu ve değişebilir. Kendi sunucunda barındırma adımları aşağıda.

## Gereksinimler

- Android telefon ve httpSMS Android uygulaması.
- Hazır hizmeti kullanacaksan: https://httpsms.com hesabı ve hızlı başlangıç rehberi (https://docs.httpsms.com).
- Kendi sunucunda barındıracaksan (README):
  - Bir Firebase projesi (Cloud Messaging ile telefona bildirim; Email/Password oturum açma açık; service account dosyası `firebase-credentials.json`; Android için `google-services.json`).
  - Bir SMTP e-posta sunucusu (geliştirme için README mailtrap'i örnek veriyor).
  - Cloudflare Turnstile site anahtarı ve gizli anahtarı (mesaj arama sayfası için).
  - Docker ve Docker Compose; Android uygulamasını derlemek için Android Studio.

## Kurulum

Hazır hizmet için sunucu kurulumu yok: README hızlı başlangıç olarak https://docs.httpsms.com adresini gösteriyor. Projenin belgelerine göre (Getting Started ve Phone API Keys sayfaları):

1. https://httpsms.com üzerinde bir hesap aç.
2. Android uygulamasını telefona kur: https://github.com/NdoleStudio/httpsms/releases/latest/download/HttpSms.apk
3. https://httpsms.com/phone-api-keys sayfasında `CREATE API KEY` ile bir telefon API anahtarı oluştur, `VIEW` ile aç; anahtarla birlikte çıkan QR kodunu uygulamayla okutup oturum aç.
4. Programından yapacağın API istekleri için hesap ayarlarındaki API anahtarını kullan: https://httpsms.com/settings (telefon API anahtarı yalnız Android uygulamasında çalışır).

Docker ile kendi sunucunda (README'nin "Self Host Setup - Docker" adımları):

1. Firebase, SMTP ve Cloudflare Turnstile ayarlarını yukarıdaki gibi hazırla.
2. Kodu indir:

```bash
git clone https://github.com/NdoleStudio/httpsms.git
```

3. Web ortam dosyasını kopyala ve Firebase web SDK bilgilerini ve Turnstile site anahtarını yaz:

```bash
cp web/.env.docker web/.env
```

4. API ortam dosyasını kopyala ve SMTP, Firebase service account, `GCP_PROJECT_ID` ve Turnstile gizli anahtarını yaz:

```bash
cp api/.env.docker api/.env
```

   Değerleri kendi hesaplarından al; README'deki örnek anahtarları kullanma (`FIREBASE_API_KEY=<API_ANAHTARI>` gibi).

5. API'ı, web arayüzünü, veritabanını ve cache'i derleyip başlat:

```bash
docker compose up --build
```

   Bittiğinde web arayüzü http://localhost:3000, API http://localhost:8000 adresinde.

## İlk çalıştırma

İlk SMS (projenin belgelerindeki örnek: https://docs.httpsms.com/introduction/getting-started; anahtar yer tutucuyla):

```bash
curl --location --request POST 'https://api.httpsms.com/v1/messages/send' \
--header 'x-api-key: <API_ANAHTARI>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "from": "+18005550199",
    "to": "+18005550100",
    "content": "This is a sample text message"
}'
```

`from` uygulamanın kurulu olduğu telefonun numarası, `to` alıcı; örnek numaraların yerine kendi numaralarını ülke koduyla yaz (ilk denemede alıcı olarak kendi numaranı). İstek gelince telefon bir bildirim alır ve mesajı SMS olarak yollar. Kendi sunucunda `https://api.httpsms.com` yerine kendi API adresin gelir (README: http://localhost:8000).

Kendi sunucunda, ilk SMS'ten önce:

1. Olayları işleyen "system user"ı veritabanındaki `users` tablosuna elle ekle; `id` ve `api_key` değerleri `api/.env` içindeki `EVENTS_QUEUE_USER_ID` ve `EVENTS_QUEUE_USER_API_KEY` ile aynı olmalı (README'deki SQL):

```SQL
INSERT INTO users (id, api_key, email ) VALUES ('your-system-user-id', 'your-system-api-key', 'system@domain.com');
```

2. Bu iki değeri değiştirdikten sonra API container'ını yeniden başlat (README "IMPORTANT" notu).
3. Android uygulamasını derlemeden önce `android/app` klasöründeki `google-services.json` dosyasını Firebase'den aldığınla değiştir, sonra Android Studio'da derle ve telefona kur.
4. Web arayüzünde oturum açıp telefonu bağla, ardından yukarıdaki istekle ilk SMS'i gönder.

## Sık takılınan yerler

- Firebase Email/Password oturum açmada bilinen bir hata oturum açmayı engelliyor; README'nin önerdiği geçici çözüm Firebase konsolunda "email enumeration protection"ı kapatmak.
- `EVENTS_QUEUE_USER_API_KEY` ve `EVENTS_QUEUE_USER_ID` ilk kurulumda boş kalabilir; system user oluşturulunca doldurulur (README).
- İki ayrı anahtar var: telefon API anahtarı yalnız Android uygulamasında çalışır; programından yaptığın API istekleri hesap ayarlarındaki anahtarla gider (projenin belgeleri, Phone API Keys).
- Kendi sunucunda da yeni hesap ücretsiz planla açılır ve aynı aylık mesaj sınırı uygulanır (kod: `api/pkg/entities/user.go`, `api/pkg/repositories/gorm_user_repository.go`). Geliştiricinin önerisi (issue #408): veritabanındaki `users` tablosunda kullanıcının `subscription_name` alanını daha yüksek bir plana çevirmek (örnek verdiği plan: `100k-monthly`).
- Telefon bildirimi zamanında alamazsa mesaj gönderilemeyebilir; mesaja geçerlilik süresi verirsen süre dolunca haber alırsın (README, "Message Expiration").

## Bağlantılar

- Repo: https://github.com/NdoleStudio/httpsms
- Site: https://httpsms.com · Belgeler: https://docs.httpsms.com
- Sürümler: https://github.com/NdoleStudio/httpsms/releases (son sürüm v1.2.1, 23 Ağustos 2026)
- Issues: https://github.com/NdoleStudio/httpsms/issues · Discord: https://discord.gg/kGk8HVqeEZ

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-06-3 videosu için hazırlandı: https://www.youtube.com/shorts/CcxtyyzlJJA. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
