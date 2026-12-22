---
repo: pocket-id/pocket-id
url: https://github.com/pocket-id/pocket-id
lisans: BSD-2-Clause
surum: v3.3.0 (2026-12-20)
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: 2026-W51
ozet: Kendi sunucundaki uygulamalara parolasız, yalnız passkey ile giriş sağlayan, kurulumu kolay OpenID Connect ve OAuth 2.0 kimlik sağlayıcısı.
---

# Pocket ID — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Pocket ID, kendi barındırdığın uygulamalar (ev sunucusundaki servisler, iç araçlar) için tek giriş noktasıdır: OpenID Connect sertifikalı bir OIDC ve OAuth 2.0 sağlayıcısı. Farkı yalnız passkey ile giriş desteklemesi: parola yoktur; telefonun, bilgisayarının parmak izi ya da yüz tanıması veya bir YubiKey ile girersin. README'ye göre amaç Keycloak ya da ORY Hydra gibi araçların basit işler için fazla karmaşık olmasına karşı sade bir seçenek sunmak. Lisansı BSD-2-Clause.

## Gereksinimler

- Docker (README'nin önerdiği ve en kolay yol).
- Passkey destekleyen bir cihaz ya da güvenlik anahtarı.
- Bağlayacağın, OIDC ile giriş destekleyen bir uygulama.
- Passkey'ler tarayıcıda güvenli bağlantı ister; dışarıdan erişim için bir alan adı ve HTTPS gerekir.

## Kurulum

README kurulum komutu vermiyor: Docker'ı önerir ve adım adım kurulum için belgelere yönlendirir (https://pocket-id.org/docs). Repoda örnek bir `docker-compose.yml` dosyası var; imaj `pocketid/pocket-id:v3` (ya da `ghcr.io/pocket-id/pocket-id:v3`), port `1411`, ayarlar bir `.env` dosyasından okunur, veriler `pocket-id-data` ve `pocket-id-cache` adlı birimlerde tutulur. Hangi ortam değişkenlerinin gerektiğini belgelerdeki kurulum kılavuzundan oku.

## İlk çalıştırma

README bir ilk görev örneği vermiyor. Denemek için README'deki demo bağlantısını kullanabilirsin. Kurduktan sonra ilk hesabı açma ve bağlayacağın uygulama için OIDC istemcisi tanımlama adımları belgelerdeki kurulum kılavuzunda; bu belge onları README'de olmadığı için tek tek yazmıyor.

## Bağlantılar

- Repo: https://github.com/pocket-id/pocket-id
- Site ve belgeler: https://pocket-id.org · https://pocket-id.org/docs
- Örnek Compose dosyası: https://github.com/pocket-id/pocket-id/blob/main/docker-compose.yml
- Sürümler: https://github.com/pocket-id/pocket-id/releases (son sürüm v3.3.0, 20 Aralık 2026)
- Issues: https://github.com/pocket-id/pocket-id/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51 bölümü](../bolumler/2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=BwmwCLxhRsc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
