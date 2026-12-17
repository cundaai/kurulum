---
repo: LewisOrton/tailremote
url: https://github.com/LewisOrton/tailremote
lisans: AGPL-3.0
surum: v2.1.0 (2026-12-14)
readme_tarihi: 2026-12-15
dogrulama: denenmedi
bolum: trend-short/t2026-12-16-1
ozet: Bir bilgisayarı Tailscale ya da yerel ağ üzerinden tarayıcıdan, telefondan ya da iPad'den uzaktan kullanmayı sağlayan yarım megabaytlık açık kaynak uzak masaüstü programı.
---

# tailremote — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

TailRemote, kontrol etmek istediğin bilgisayara kurulan küçük (README'ye göre yaklaşık 0,5 MB) bir uzak masaüstü programıdır. Kurduktan sonra başka bir bilgisayarda, iPad'de ya da telefonda bir bağlantı açarak ya da QR kodu okutarak o bilgisayarın ekranını görür ve kullanırsın. Görüntü tarayıcının WebRTC desteğiyle, Tailscale ağı ya da yerel ağ üzerinden doğrudan (peer-to-peer) gelir; README saniyede 120 kareye kadar dediğini yazıyor. İzleyen cihazda ayrı bir TailRemote uygulaması gerekmez, tarayıcı yeter. Bulut hesabı ve üçüncü taraf aktarım sunucusu kullanmaz. Lisansı AGPL-3.0.

## Gereksinimler

README'deki tabloya göre kontrol edilecek (host) makine:

- macOS 13.0 ya da yenisi (Apple Silicon)
- Windows 10 / 11 (x64)
- Omarchy (Arch Linux · Hyprland, x86_64)

Bağlantı için iki yol var:

- **Tailscale kipi:** Tailscale Admin Console'da HTTPS Certificates açık olmalı; izleyen cihazın da tailnet'e erişimi olmalı.
- **LAN / VPN kipi:** yerel ağ, Headscale, NetBird, ZeroTier ya da kendi WireGuard ağın.

## Kurulum

İndirme dosyaları (README'deki tablo; hepsi GitHub'daki son sürüm sayfasında):

- macOS: `TailRemote-arm64.dmg`
- Windows: `TailRemote-windows-x64-setup.exe` (taşınabilir `.zip` de var)
- Omarchy: Arch `.pkg.tar.zst` paketi

1. **Host'u kur.** macOS'ta **TailRemote.app**'i `/Applications` klasörüne sürükle ve **Screen Recording** ile **Accessibility** izinlerini ver. Windows'ta tek dosyalık kurulum programını çalıştır (ayrıntı reponun `windows/README.md` belgesinde). Omarchy'de paketi kur ve kullanıcı servisini aç:

```bash
sudo pacman -U tailremote-*.pkg.tar.zst
systemctl --user enable --now tailremote-host.service
```

2. **HTTPS sertifikalarını aç:** Tailscale Admin Console'da (https://login.tailscale.com/admin/dns) HTTPS Certificates'i etkinleştir. Tailscale kullanmıyorsan TailRemote'u **LAN / VPN** kipine al.

README ayrıca kurulumu bir AI agent'a yaptırmayı öneriyor; agent'a verilecek cümle README'de şöyle:

```text
Read https://tailremote.com/SKILL.md and install TailRemote on this machine.
```

## İlk çalıştırma

1. Host makinede TailRemote'u başlat.
2. İzleyecek cihazda herhangi bir tarayıcıda şu adresi aç ya da TailRemote'un gösterdiği QR kodu okut:

```text
https://<your-machine>.ts.net:7443
```

   `<your-machine>` yerine Tailscale'deki makine adını yaz. LAN / VPN kipinde adresi doğrudan açarsın.
3. Ekran tarayıcıda açılır; fare ve klavyeyle uzaktaki makineyi kullanırsın.

## Sık takılınan yerler

- Bağlantı `checking` aşamasında takılı kalıyorsa: README'ye göre web arayüzü `tcp:7443`, görüntü ise geçici UDP portları (`udp:*`) kullanıyor. Tailscale izinlerinde (grants) ya da güvenlik duvarında izleyen cihazdan host'a ikisine de izin ver.
- macOS'ta Screen Recording ya da Accessibility izni verilmezse ekran görünmez ya da kontrol çalışmaz.
- README, yalnız resmî sürüm sayfasından ya da tailremote.com'dan indirmeyi öneren ayna (R2 Mirror) bağlantıları da veriyor; başka sitelerden indirme.

## Bağlantılar

- Repo: https://github.com/LewisOrton/tailremote
- Site: https://tailremote.com
- Sürümler: https://github.com/LewisOrton/tailremote/releases
- Issues: https://github.com/LewisOrton/tailremote/issues
- Windows kurulumu: https://github.com/LewisOrton/tailremote/blob/main/windows/README.md
- Lisans: AGPL-3.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-16-1 videosu için hazırlandı: https://www.youtube.com/shorts/2zOdcVh0unE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
