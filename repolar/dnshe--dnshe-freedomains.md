---
repo: dnshe/DNSHE-FreeDomains
url: https://github.com/dnshe/DNSHE-FreeDomains
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-11-01
dogrulama: denenmedi
bolum: 2026-W51
ozet: Geliştiricilere us.ci, cc.cd, de5.net ve ccwu.cc uzantılı ücretsiz alt alan adı ve DNS yönetimi veren kâr amacı gütmeyen DNSHE hizmetinin tanıtım ve kayıt rehberi reposu.
---

# DNSHE-FreeDomains — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

DNSHE, Singapur'daki bir gençlik ekibinin yürüttüğü kâr amacı gütmeyen bir alan adı dağıtım hizmetidir. `us.ci`, `cc.cd`, `de5.net` ve `ccwu.cc` uzantılarında ücretsiz alt alan adı verir; README'ye göre temel hizmet her zaman ücretsiz, kredi kartı istenmez, alan adına reklam konmaz. A, AAAA, CNAME, MX, TXT, NS, SRV, CAA kayıtları panelden yönetilir; istersen NS'yi başka bir DNS sağlayıcısına devredebilirsin. Süresi dolmadan önceki 180 gün içinde ücretsiz yenilenir; betik ve CI/CD için REST API de var. Kişisel blog, portföy, açık kaynak proje sayfası ya da API adresi için düşünülmüş.

Bu repo bir yazılım değil: hizmetin tanıtımını, kayıt rehberini, uzantı bilgilerini ve API belgelerinin bağlantılarını içerir. Kurulacak bir program yoktur; kayıt ve yönetim DNSHE panelinde yapılır.

## Gereksinimler

- Bir e-posta adresi ve DNSHE hesabı (ücretsiz).
- Alan adını bağlayacağın bir site ya da sunucu (barındırma hizmeti, kendi sunucun vb.).

## Kurulum

README'de kurulacak bir program yok; "kurulum" hesap açıp alan adı almaktır (README'nin Quick Start adımları):

1. Ücretsiz hesap aç: https://my.dnshe.com/register.php (hesabın varsa https://my.dnshe.com/clientarea.php adresinden gir).
2. Alan adı yönetimini aç (https://my.dnshe.com/index.php?m=domain_hub), bir önek ara ve uzantı seç.
3. Alan adını kaydet ve projenin ihtiyacı olan A, AAAA, CNAME ya da diğer DNS kayıtlarını ekle. İstersen NS'yi başka bir DNS sağlayıcısına çevir.

## İlk çalıştırma

4. Alan adını siteye ya da uygulamaya bağla; doğrulama ve HTTPS için barındırma hizmetinin kendi yönergelerini izle.
5. İletişim e-postanı güncel tut ve bildirim gelince ücretsiz yenile.

API ile yönetmek istersen README'deki API belgeleri bağlantısını izle; README'de örnek bir API çağrısı yok.

## Sık takılınan yerler

- Alan adının süresi var; yenileme penceresi bitişten önceki 180 gündür. E-postayı güncel tutmazsan yenileme bildirimini kaçırabilirsin (README).
- Ücretsiz bir alt alan adı, kendi aldığın bir alan adının yerini tutmaz: uzantının sahibi DNSHE'dir. Önemli bir iş için kendi alan adını düşün.

## Bağlantılar

- Repo: https://github.com/dnshe/DNSHE-FreeDomains
- Site: https://www.dnshe.com/
- Panel: https://my.dnshe.com/
- Issues: https://github.com/dnshe/DNSHE-FreeDomains/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51 bölümü](../bolumler/2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=BwmwCLxhRsc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
