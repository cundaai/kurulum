---
repo: garethgeorge/backrest
url: https://github.com/garethgeorge/backrest
lisans: GPL-3.0
surum: v1.15.1 (2026-12-11)
readme_tarihi: 2026-12-07
dogrulama: denenmedi
bolum: trend-short/t2026-12-19-7
ozet: restic yedekleme aracına web arayüzü ekleyip yedekleri zamanlayan, snapshot'lara göz atmayı ve dosya geri yüklemeyi kolaylaştıran açık kaynak uygulama.
---

# Backrest — kurulum ve ilk örnek

> **Bu belge, README'nin 7 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Backrest, restic üzerine kurulmuş, web'den erişilen bir yedekleme uygulaması. README'ye göre restic CLI'ını bir web arayüzüyle sarar: yedek repoları oluşturmayı, snapshot'lara göz atmayı ve dosyaları geri yüklemeyi kolaylaştırır. Arka planda çalışıp snapshot'ları cron zamanlamasıyla alır, prune, check ve forget gibi bakım işlerini yürütür; var olan restic repolarını içe aktarabilir ve bildirim gönderebilir. Yerelde ya da uzaktan erişilebilir, README NAS kurulumlarına uygun olduğunu söylüyor. Go ile yazılmış tek bir dosya olarak gelir; tek bağımlılığı restic. Lisansı GPL-3.0.

## Gereksinimler

- Linux, macOS, Windows, FreeBSD ya da Docker.
- restic: README'ye göre sistemde uyumlu bir sürüm varsa onu kullanır, yoksa ilk çalıştırmada uygun sürümü kendi veri klasörüne indirir ve güncel tutar.
- Kaynaktan derlemek için Go 1.26 ya da üstü, Node.js 20.x ve pnpm 9, goreleaser (ya da Nix ve direnv).

## Kurulum

Linux ve macOS için önerilen yol kurulum script'i: son sürümü indirir, `/usr/local/bin` altına koyar ve otomatik başlatmayı kurar (Linux'ta systemd ya da OpenRC, macOS'ta launchd). README, script'i shell'e vermeden önce install.sh dosyasını okumanı öneriyor.

```sh
curl -fsSL https://raw.githubusercontent.com/garethgeorge/backrest/main/install.sh | bash
```

Bütün ağ arayüzlerinden erişim için (öntanımlı 127.0.0.1:9898):

```sh
curl -fsSL https://raw.githubusercontent.com/garethgeorge/backrest/main/install.sh | bash -s -- --allow-remote-access
```

macOS'ta Homebrew ile:

```sh
brew tap garethgeorge/homebrew-backrest-tap
brew trust garethgeorge/backrest-tap
brew install backrest
brew services start backrest
```

Windows: Releases sayfasından mimarine uyan `Backrest-setup-[arch].exe` kurucusunu indir; Backrest'i ve oturum açılışında başlayan bir tepsi uygulamasını `%localappdata%\Programs\Backrest\` altına kurar.

Docker: imaj `ghcr.io/garethgeorge/backrest` (Docker Hub'da da var; rclone dahil; en küçük imaj için `:scratch`). README'deki Docker Compose örneği:

```yaml
services:
  backrest:
    image: ghcr.io/garethgeorge/backrest:latest
    container_name: backrest
    hostname: backrest
    volumes:
      - ./backrest/data:/data
      - ./backrest/config:/config
      - ./backrest/cache:/cache
      - ./backrest/tmp:/tmp
      - ./backrest/rclone:/root/.config/rclone # Mount for rclone config (needed when using rclone remotes)
      - /path/to/backup/data:/userdata  # Mount local paths to backup
      - /path/to/local/repos:/repos     # Mount local repos (optional for remote storage)
    environment:
      - BACKREST_DATA=/data
      - BACKREST_CONFIG=/config/config.json
      - XDG_CACHE_HOME=/cache
      - TMPDIR=/tmp
      - TZ=America/Los_Angeles
    ports:
      - "9898:9898"
    restart: unless-stopped
```

Arch Linux için AUR paketi var ama README'ye göre üçüncü taraf bakımında: `paru -Sy backrest` (ya da `yay -Sy backrest`), sonra `sudo systemctl enable --now backrest@$USER.service`.

## İlk çalıştırma

1. Kurulumdan sonra tarayıcıda `http://localhost:9898` adresini aç (öntanımlı port).
2. İlk açılışta bir kullanıcı adı ve parola oluşturman istenir.
3. Arayüzden yeni bir restic reposu oluştur ya da var olanı içe aktar, yedeklenecek klasörleri ve zamanlamayı ayarla.

README adım adım bir ilk yedek örneği vermiyor; 3. adım README'nin özellik listesinden çıkarıldı. Depolama ayarlandıktan sonra işlerin çoğunu web arayüzü yapar; ileri işlemler için restic CLI'ı yine doğrudan kullanılabilir.

## Sık takılınan yerler

- Portu değiştirmek için `BACKREST_PORT` ortam değişkeni (örneğin `BACKREST_PORT=0.0.0.0:9898` bütün arayüzleri dinler). Windows'ta kurulumdan önce kullanıcı ortam değişkeni olarak ver; sonradan değiştirirsen kısayollar için kurucuyu yeniden çalıştır.
- Belirli bir restic dosyası kullanmak için `BACKREST_RESTIC_COMMAND`.
- macOS'ta Backrest'e Full Disk Access vermen gerekebilir: System Preferences > Security & Privacy > Privacy > Full Disk Access altına `/usr/local/bin/backrest` (ya da kendi `--bin-dir` yolun) eklenir.
- `/usr/local/bin` salt okunur olan sistemlerde (SteamOS gibi) script'e `--bin-dir "$HOME/.local/bin"` ver; `~/.local/bin` PATH'te değilse shell profiline `export PATH="$HOME/.local/bin:$PATH"` ekle.
- Kaldırmak için script'e `--uninstall` verilir (servisi, otomatik başlatmayı ve kurulan dosyayı siler).

## Bağlantılar

- Repo: https://github.com/garethgeorge/backrest
- Belgeler: https://garethgeorge.github.io/backrest/
- Sürümler: https://github.com/garethgeorge/backrest/releases (son sürüm v1.15.1, 11 Aralık 2026)
- Homebrew tap: https://github.com/garethgeorge/homebrew-backrest-tap · Docker Hub: https://hub.docker.com/r/garethgeorge/backrest
- restic: https://github.com/restic/restic
- Issues: https://github.com/garethgeorge/backrest/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-19-7 videosu için hazırlandı: https://www.youtube.com/shorts/Fmj1sKvMbfI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
