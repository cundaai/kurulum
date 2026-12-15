---
repo: GeorgeXie2333/usque-app
url: https://github.com/GeorgeXie2333/usque-app
lisans: MIT
surum: v0.4.0 (2026-12-10)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-14-9
ozet: Cloudflare WARP servisiyle uyumlu, Windows, macOS, Linux ve Android'de sistem VPN'i, SOCKS5 ve HTTP proxy sunan, resmî olmayan bağımsız MASQUE istemcisi.
---

# Usque App — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Usque, Cloudflare WARP servisleriyle uyumlu, resmî olmayan bir istemcidir: Windows, macOS, Linux ve Android / Android TV'de çalışır; arayüzü Flutter, MASQUE motoru Rust ile yazılmış. README'ye göre bağımsız bir projedir, Cloudflare ile bağı, sponsorluğu ya da onayı yoktur. Sistem VPN'i (TUN), SOCKS5 ve HTTP proxy aynı WARP bağlantısını paylaşır ve birlikte çalışabilir. Zincir proxy (OpenVPN, WireGuard, Proton VPN, VPN Gate, HTTP ya da SOCKS5 üzerinden çıkış), alan adı ve CIDR yönlendirme kuralları, reklam kuralları, ülkeye göre doğrudan yönlendirme, şifreli DNS (DoH ya da DoT) ve ağ tanılama sunar. Lisansı MIT.

## Gereksinimler

- Windows, macOS, Linux ya da Android / Android TV.
- macOS'ta VPN/TUN ve sistem proxy'si için arka plan servisinin kurulması gerekir (kurulumda ya da Ayarlar'da).
- Bir Consumer WARP hesabı (uygulama içinden kaydedilir; isteğe bağlı WARP License Key) ya da usque ile yapılmış bir `config.json`.

## Kurulum

README komut satırı kurulumu vermiyor; doğrulanmış resmî paketi kurmayı söylüyor. Paketlerin listesi ve kurmadan önce doğrulama adımları reponun belgesinde: https://github.com/GeorgeXie2333/usque-app/blob/main/docs/INSTALLATION.md

Hazır paketler sürümler sayfasında: https://github.com/GeorgeXie2333/usque-app/releases

## İlk çalıştırma

README'nin hızlı başlangıç adımları:

1. Doğrulanmış resmî paketi kur ve Usque'yu aç.
2. İlk açılıştaki izin ve koşul adımlarını tamamla, sonra bir Consumer WARP hesabı kaydet (isteğe bağlı WARP License Key ile) ya da usque veya başka bir Usque uygulamasının yaptığı `config.json` dosyasını içe aktar. Kurulum yarıda kaldıysa yeniden kaydolmadan önce kayıtlı sonuca bak.
3. **Proxy** sayfasını aç. **Device traffic** altında gerekirse **TUN**'u aç (Android'de **VPN**; macOS'ta önce arka plan servisini kur); bölümün başında **SOCKS5 proxy** ya da **HTTP proxy**'yi aç, sonra **Home** sayfasından bağlan.

Bağlantı seçenekleri: VPN/TUN sistem trafiğini tünelden geçirir; SOCKS5 uyumlu uygulamalara yerel TCP/UDP proxy verir (varsayılan uzak DNS); HTTP proxy, CONNECT ile HTTPS dahil yerel HTTP proxy verir; sistem proxy'si (Windows/Linux, servisli macOS) işletim sisteminin proxy ayarlarını Usque'nun HTTP proxy'sine yönlendirir.

## Sık takılınan yerler

- Android'de VPN izni, VPN çıkışıyla bağlanırken istenir ve başka bir VPN'i kesebilir; yalnız proxy bağlantıları bu izni istemez.
- Anahtarlar hemen etkili olur; dinleme adresi ve port değişiklikleri için **Apply changes** gerekir.
- Bütün çıkışları kapatmak WARP bağlantısını açık tutar ama hiçbir uygulama trafiği onu kullanmaz. Aynı anda yalnız bir hesap bağlanır.

## Bağlantılar

- Repo: https://github.com/GeorgeXie2333/usque-app
- Wiki: https://github.com/GeorgeXie2333/usque-app/wiki
- Kurulum belgesi: https://github.com/GeorgeXie2333/usque-app/blob/main/docs/INSTALLATION.md
- Sürümler: https://github.com/GeorgeXie2333/usque-app/releases (son sürüm v0.4.0, 10 Aralık 2026)
- Issues: https://github.com/GeorgeXie2333/usque-app/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-14-9 videosu için hazırlandı: https://www.youtube.com/shorts/jKnp3UiUJBk. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
