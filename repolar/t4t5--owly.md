---
repo: t4t5/owly
url: https://github.com/t4t5/owly
lisans: MIT
surum: v0.5.0 (2026-12-02)
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: trend-short/t2026-12-30-1
ozet: iPhone ile Linux bilgisayar arasında AirDrop'la dosya gönderip almayı sağlayan terminal aracı.
---

# owly — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Owly, Apple'ın Broadcom çipini kullanmayan Linux bilgisayarlarla iPhone arasında AirDrop aktarımı yapar. `owlyd` adlı küçük bir sistem servisi Wi-Fi kartını devralıp Apple cihazlarının kullandığı AWDL bağlantısını kurar; dosya alma ve gönderme ise root olmadan, kendi kullanıcınla çalışır. İş bitince ya da uygulama çökerse Wi-Fi geri verilir. Lisansı MIT.

## Gereksinimler

- Linux ve desteklenen bir Wi-Fi kartı. README'de kart kart bir tablo var; çalışmayan kartlar da orada yazılı.
- Dağıtıma göre paket: Arch/Omarchy, NixOS, Debian 12 ve Ubuntu 22.04 üstü, Fedora 44 üstü.
- Kaynaktan derlemek için Rust 1.88 ya da üstü.
- iPhone'da AirDrop ayarı "Everyone for 10 minutes" olmalı.

## Kurulum

Arch (yalnız komut satırı):

```sh
yay -S owly
```

Omarchy'de çubukta arayüzle birlikte:

```sh
# Install Omdrop:
omarchy plugin add https://github.com/netmojo-systems/omdrop-plugin.git

# Install Owly (omdrop-owl):
yay -S omdrop-owl
```

Debian/Ubuntu: releases sayfasından `.deb` dosyasını indir, sonra:

```sh
sudo apt install ./owly_*_amd64.deb     # Debian 12, Ubuntu 22.04 and newer
```

Fedora: releases sayfasından `.rpm` dosyasını indir, sonra:

```sh
sudo dnf install ./owly-*.x86_64.rpm    # Fedora 44 and newer
```

NixOS:

```nix
inputs.owly.url = "github:t4t5/owly";
```

```nix
imports = [ inputs.owly.nixosModules.default ];
services.owly.enable = true;
services.owly.settings = { allow_untested = true; };
```

Kaynaktan (repo klasöründe):

```sh
cargo build --release --locked -p owlyd -p owly-cli
sudo packaging/install.sh owly
sudo systemctl daemon-reload && sudo nmcli general reload conf
```

## İlk çalıştırma

1. Kartının durumuna bak:

```sh
owly doctor
```

2. Bir terminalde radyoyu başlat:

```sh
owly radio up
```

3. Başka bir terminalde dosya al ya da gönder:

```sh
# To receive files:
owly receive --dir ~/Downloads

# To send files:
owly browse    # (find nearby AirDrop receivers)
owly send --to "Jane's iPhone" photo.jpg
```

## Sık takılınan yerler

- Bazı kartlarda (örneğin çoğu Intel kartında) radyo açıkken Wi-Fi bağlantısı kesilir, iş bitince geri gelir.
- Paylaşımlı kip için Wi-Fi ağının 6, 44 ya da 149. kanalda olması gerekir; değilse radyo açılmaz ve `owly doctor` bunu söyler.
- Güvenlik duvarı alıcıyı engelleyebilir: `awdl0` üzerinde TCP 8771'e izin ver.
- Bilgisayar iPhone'un paylaşım ekranında görünmüyorsa ya da aktarım "Waiting" durumunda kalıyorsa iPhone'u yeniden başlat.
- Kanal 6'da aktarım yavaştır: README'ye göre AX201 kartında 2,4 MB'lık bir fotoğraf 10–17 saniye sürüyor.

## Bağlantılar

- Repo: https://github.com/t4t5/owly
- Sürümler: https://github.com/t4t5/owly/releases
- Issues: https://github.com/t4t5/owly/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-30-1 videosu için hazırlandı: https://www.youtube.com/shorts/1cBvr6LF2lg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
