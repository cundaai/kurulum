---
repo: tailscale/tailscale
url: https://github.com/tailscale/tailscale
lisans: BSD-3-Clause
surum: v1.106.7 (2026-12-16)
readme_tarihi: 2026-08-27
dogrulama: denenmedi
bolum: 2026-W52
ozet: Bilgisayar, telefon ve sunucularını nerede olurlarsa olsunlar tek bir özel ağda birleştiren WireGuard tabanlı araç.
---

# tailscale — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Ağustos 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Tailscale, cihazlarını WireGuard üzerinden tek bir özel ağda (tailnet) birleştirir. Evdeki bilgisayara, sunucuya ya da telefona başka bir ağdayken de ulaşırsın; belgelerine göre cihazlar güvenlik duvarı arkasında olsa ya da ağ değiştirse bile her birinin sabit bir 100.x.y.z adresi olur. Bu repoda `tailscaled` servisi ile `tailscale` komut satırı aracı var; iOS ve Android uygulamaları da bu kodu kullanır. macOS, iOS ve Windows'taki küçük arayüz katmanları açık kaynak değil. Lisansı BSD 3-Clause.

## Gereksinimler

- Linux, Windows, macOS, iOS ya da Android cihaz (README: FreeBSD ve OpenBSD'de kısmen).
- Oturum açmak için desteklenen bir kimlik sağlayıcı hesabı (örneğin Google hesabı).
- Kaynaktan derlemek için en yeni Go (README: Go 1.27).

## Kurulum

README hazır paketler için https://pkgs.tailscale.com adresine gönderiyor. Resmî Linux belgesindeki kurulum komutu:

```sh
curl -fsSL https://tailscale.com/install.sh | sh
```

Windows, macOS, iOS ve Android için: https://tailscale.com/download

Kaynaktan derlemek için README'deki komut:

```sh
go install tailscale.com/cmd/tailscale{,d}
```

## İlk çalıştırma

1. Linux'ta ağa bağlan; komut, tarayıcıda oturum açman için bir bağlantı verir:

```sh
sudo tailscale up
```

2. İkinci cihaza da Tailscale'i kur ve aynı hesapla oturum aç.
3. Yönetim sayfasındaki Machines listesinde iki cihazı da görürsün. MagicDNS varsayılan olarak açık: cihaza IP yerine adıyla bağlanabilirsin.

## Sık takılınan yerler

- `curl | sh` kullanmak istemiyorsan dağıtımına uygun elle kurulum adımları https://pkgs.tailscale.com sayfasında.
- Oturumu yenilemek için resmî belge `sudo tailscale up --force-reauth` komutunu veriyor.
- Koordinasyon sunucusu Tailscale'in hizmetidir; hesap planlarının sınırları sitesinde yazar.
- Tailscale kurulamayan cihazlara (örneğin yazıcı) ulaşmak için belgelerdeki subnet router bölümüne bak.

## Bağlantılar

- Repo: https://github.com/tailscale/tailscale
- Hızlı başlangıç: https://tailscale.com/kb/1017/install
- Linux kurulumu: https://tailscale.com/kb/1031/install-linux
- Hangi parçalar açık kaynak: https://tailscale.com/opensource/
- Android uygulaması: https://github.com/tailscale/tailscale-android
- Sürümler: https://github.com/tailscale/tailscale/releases

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52 bölümü](../bolumler/2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=6VXiO5Xqcy4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
