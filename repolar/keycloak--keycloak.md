---
repo: keycloak/keycloak
url: https://github.com/keycloak/keycloak
lisans: Apache-2.0
surum: 26.8.4 (2026-12-21)
readme_tarihi: 2026-05-28
dogrulama: denenmedi
bolum: 2026-W52-3
ozet: Uygulamalarına kullanıcı girişi, tek oturum ve yetki yönetimi ekleyen, kendi sunucunda çalışan açık kaynak kimlik sunucusu.
---

# Keycloak — kurulum ve ilk örnek

> **Bu belge, README'nin 28 Mayıs 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README iki başlatma komutu veriyor; yönetici hesabı ve ilk kullanıcı adımları reponun sitesindeki "Get started with Keycloak on Docker" sayfasından (25 Aralık 2026'da okundu).

## Ne işe yarar

Keycloak, uygulamalarına giriş ekranı ve kullanıcı yönetimi ekleyen bir kimlik ve erişim yönetimi sunucusu. Kullanıcıları saklama ve kimlik doğrulama işini uygulamandan alıyor; güçlü kimlik doğrulama, dış kullanıcı dizinleriyle bağlantı ve ayrıntılı yetkilendirme sunuyor. OpenID Connect ve SAML ile çalışıyor. Lisansı Apache-2.0.

## Gereksinimler

- Docker, ya da indirilen paketi çalıştırmak için Java.
- Yeterli bellek ve işlemci; canlı ortam için boyutlandırma ayrı bir belgede.

## Kurulum

Docker ile (kılavuzdaki komut). Kılavuz örnek parola olarak `admin` yazıyor; burada yerine yer tutucu kondu, kendi parolanı yaz:

```bash
docker run -p 127.0.0.1:8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=<YONETICI_PAROLASI> quay.io/keycloak/keycloak:26.8.4 start-dev
```

Docker olmadan: https://www.keycloak.org/downloads.html adresinden paketi indir, aç ve klasörün içinde çalıştır (README'deki komut; macOS ve Linux'ta `kc.sh`, Windows'ta `kc.bat`):

```bash
bin/kc.[sh|bat] start-dev
```

## İlk çalıştırma

1. Tarayıcıda `http://localhost:8080` adresini aç ve yönetici hesabınla Admin Console'a gir.
2. **Manage realms** → **Create realm**: ad olarak `myrealm` yaz ve oluştur. Realm, kendi kullanıcıları ve uygulamaları olan ayrı bir alan demek; hazır gelen `master` yalnız Keycloak'ı yönetmek için.
3. **Users** → **Create new user**: `myuser` adında bir kullanıcı oluştur. **Credentials** sekmesinde parola ver ve **Temporary** seçeneğini kapat.
4. **Clients** → **Create client**: Client type **OpenID Connect**, Client ID `myclient`. **Standard flow** açık kalsın. Valid redirect URIs alanına `https://www.keycloak.org/app/*`, Web origins alanına `https://www.keycloak.org` yaz ve kaydet.
5. `https://www.keycloak.org/app/` sayfasını aç, **Save**, sonra **Sign in**; oluşturduğun kullanıcıyla girebilmelisin.

## Sık takılınan yerler

- `start-dev` yalnız deneme ve geliştirme için. Canlıya geçmeden önce kılavuz üç şey istiyor: PostgreSQL gibi uygun bir veritabanı, kendi SSL sertifikan ve daha güçlü bir yönetici parolası.

## Bağlantılar

- Repo: https://github.com/keycloak/keycloak
- Belgeler: https://www.keycloak.org/documentation.html · Docker kılavuzu: https://www.keycloak.org/getting-started/getting-started-docker
- İndirme: https://www.keycloak.org/downloads.html
- Sürümler: https://github.com/keycloak/keycloak/releases (son sürüm 26.8.4, 21 Aralık 2026)
- Issues: https://github.com/keycloak/keycloak/issues
- Video: Haftanın Popüler Repoları, 23–25 Aralık 2026 bölümü (listenin 7. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-3 bölümü](../bolumler/2026-W52-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=fX9iKjDZyYU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
