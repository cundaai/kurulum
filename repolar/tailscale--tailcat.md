---
repo: tailscale/tailcat
url: https://github.com/tailscale/tailcat
lisans: BSD-3-Clause
surum: v0.8.0 (2026-11-23)
readme_tarihi: 2026-11-23
dogrulama: denenmedi
bolum: 2026-W49
ozet: İki makine arasında netcat gibi uçtan uca şifreli tünel kuran, Tailscale hesabı ve root yetkisi istemeyen komut satırı aracı ve Go kütüphanesi.
---

# tailcat — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulum komutları reponun kendi INSTALL.md belgesinden (7 Aralık 2026'da okundu).

## Ne işe yarar

Tailcat, Tailscale'in açık kaynak parçalarından yapılmış, netcat gibi çalışan bir araç. İki makine arasında WireGuard ile uçtan uca şifreli bir tünel kurar; bağlantı önce bir DERP relay üzerinden başlar, sonra mümkünse doğrudan eşten eşe UDP bağlantısına geçer. Tailscale'in kontrol düzlemini kullanmaz: bağlantı bilgisi kısa bir "tailcat adresi" olarak elden ele verilir. Bir taraf `tailcat` ile dinlemeye başlar ve adresi yazdırır, öbür taraf bu adresle bağlanır.

README'ye göre Tailscale hesabı ya da root/admin yetkisi gerekmez; makinenin yönlendirme tablosuna ve DNS'ine dokunmaz. Tünelden standart giriş/çıkış aktarma, yerel port ve Unix soketi açma, SSH sunucusu, dosya gönderme/alma, SOCKS5 vekili, exit node ve hız ölçümü yapılabilir. Aynı işler `github.com/tailscale/tailcat` Go kütüphanesiyle kendi programından da yapılır. Lisansı BSD-3-Clause.

## Gereksinimler

- Linux, macOS ya da Windows (hazır paketler); FreeBSD, OpenBSD ve tarayıcı (js/wasm) için yalnız Go toolchain ile kaynaktan derleme (INSTALL.md).
- Bağlanacak iki makinenin ikisinde de `tailcat` (ya da kütüphaneyi kullanan bir program).
- Varsayılan olarak Tailscale'in hız sınırlı ortak DERP relay'leri kullanılır (varsayılan DERP haritası: https://tailcat.dev/derpmap.json); istersen kendi DERP relay'ini çalıştırabilirsin (README "Bring your own DERP relay").
- `tailcat cp` sistemdeki `scp` komutunu kullanır; `tailcat ls` ise OpenSSH olmadan da çalışır (README).

## Kurulum

README kurulum yollarını bir tabloyla verip ayrıntı için INSTALL.md'ye yönlendiriyor. Aşağıdaki komutlar INSTALL.md'den olduğu gibi.

macOS (Homebrew):

```sh
$ brew install tailcat
```

Windows (Scoop; paket ana bucket'ta, ek bucket gerekmez):

```sh
$ scoop install tailcat
```

Linux (Snap; topluluk tarafından bakılıyor, ayarları `~/snap/tailcat/current` altında tutar):

```sh
$ sudo snap install tailcat
```

Arch Linux (AUR):

```bash
# Build release package from source
yay -S tailcat

# OR install the binary release
yay -S tailcat-bin
```

Nix:

```sh
$ nix profile install nixpkgs#tailcat
$ nix-env -iA nixpkgs.tailcat  # or with classic nix-env
```

conda-forge:

```bash
pixi global install tailcat
# run without installation
pixi exec tailcat
```

Container image (README `-t` eklemeyi önermiyor; yalnız `-i`):

```sh
$ docker pull ghcr.io/tailscale/tailcat:latest  # or :vx.y.z
$ docker run --rm -i ghcr.io/tailscale/tailcat:latest
```

Go toolchain ile kaynaktan (Go'nun desteklediği her işletim sistemi):

```sh
$ go install github.com/tailscale/tailcat/cmd/tailcat@latest
```

Hazır dosyalar: Releases sayfasında statik Linux dosyaları (tar.gz), Debian (.deb) ve RPM (.rpm) paketleri (amd64, arm64, armv7), Windows zip (amd64, arm64) ve Android (arm64) dosyası var.

## İlk çalıştırma

İki makine arasında standart giriş/çıkışı aktarmak (README "Usage"). Birinci makinede sunucuyu başlat; geçici bir tailcat adresi yazdırıp beklemeye geçer:

```sh
$ tailcat
# Selected bootstrap relay region 302, San Francisco
# 🐈 Server listening with new address: tcomFwWCCcjS5nKNqAod034nWoJZW0LZqDhhC8U_dKdnDRYQ8uNGFpGQEu
(hangs, waiting...)
```

İkinci makinede o adresle bağlan:

```sh
$ echo hello | tailcat tcomFwWCCcjS5nKNqAod034nWoJZW0LZqDhhC8U_dKdnDRYQ8uNGFpGQEu
$ 
```

Sunucu tarafında `hello` yazar ve komut biter. Adres her seferinde senin sunucunun yazdırdığı adres olur.

Yerel bir web sunucusunu tünelden açmak:

```sh
$ tailcat serve 8080,8443 # or: tailcat serve all
# 🐈 Server listening with new address: tcXXXXXXXXX
```

```sh
$ tailcat tcXXXXXXXXX 8080
```

Tarayıcıda görmek için sunucuda `tailcat serve 80`, istemcide `tailcat browse tcXXXXXXXXX`. Bağlantıyı denemek için:

```sh
$ tailcat ping --until-direct <tc-addr>
```

Dosya almak için alıcıda `tailcat recv ~/inbox`, gönderende `tailcat cp report.pdf tcXXXXXXXXX:`. SSH için sunucuda `tailcat serve --ssh-authorized-keys=~/.ssh/authorized_keys ssh`, istemcide `tailcat ssh tcXXXXXXXXX`.

## Sık takılınan yerler

- `tailcat serve no-auth-ssh` ile adresin kendisi parola yerine geçer: adresi öğrenen herkes sunucuyu çalıştıran kullanıcı olarak kabuk alır. README adresi yalnız özel kanallardan paylaşmayı, hiçbir yerde (DNS TXT kaydı dahil) yayınlamamayı söylüyor. `tailcat serve ssh`, `--ssh-authorized-keys` olmadan başlamaz.
- Adresi DNS TXT kaydıyla yayınlıyorsan istemcileri sunucu kendisi doğrulamalı: `--allow` (tünel katmanı), `--ssh-authorized-keys` (SSH katmanı) ya da ikisi. Yayınlanan adres için anahtarı `tailcat genkey --key=default --fixed-region` ile üretmek README'nin önerisi.
- Tailcat adresleri büyük/küçük harfe duyarlı; adresi URL'de host adı olarak kullanmak curl ve çoğu komut satırı aracıyla çalışır ama host adını küçük harfe çeviren tarayıcılarla çalışmaz (README).
- `tailcat perf`, doğrudan yol bulamazsa DERP relay üzerinden ölçüm yapmayı reddeder; `--via-derp` yalnız kendi çalıştırdığın relay ile çalışır.
- Aktarımlar sıkıştırılmaz; önemliyse dosyayı göndermeden önce sıkıştır (README).
- `tailcat forward` varsayılan olarak `127.0.0.1`'e bağlanır; `--bind=0.0.0.0` yalnız başka makinelerin bağlanması gerekiyorsa kullanılmalı.
- Container'da `-t` ekleme: durum çıktısıyla tünel verisi birbirine karışır (INSTALL.md).
- Android'de Termux için `linux_arm64` değil `android_arm64` dosyasını kullan; statik Linux dosyası Android 10 ve üstünde Termux'ta `has unexpected e_type: 2` hatası verir (INSTALL.md).

## Bağlantılar

- Repo: https://github.com/tailscale/tailcat
- Ana sayfa: https://tailscale.com/tailcat
- Kurulum belgesi: https://github.com/tailscale/tailcat/blob/main/INSTALL.md
- Sürümler: https://github.com/tailscale/tailcat/releases (son sürüm v0.8.0, 23 Kasım 2026)
- Container image: https://github.com/tailscale/tailcat/pkgs/container/tailcat
- Kendi DERP relay'in: https://github.com/tailscale/tailscale/tree/main/cmd/derper#derp
- Issues: https://github.com/tailscale/tailcat/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 6 Aralık 2026 bölümü (listenin 6. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49 bölümü](../bolumler/2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Y82whhqAo7k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
