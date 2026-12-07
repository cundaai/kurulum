---
repo: sudiptacmd/homedroid
url: https://github.com/sudiptacmd/homedroid
lisans: GPL-3.0
surum: v1.0.0 (2026-12-06)
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: trend-short/t2026-12-07-3
ozet: Eski bir Android telefonu root ya da Termux gerekmeden SSH, web barındırma, Jellyfin, Immich, Home Assistant ve web paneli olan bir ev sunucusuna çeviren uygulama.
---

# homedroid — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Homedroid, çekmecedeki eski Android telefonu kendi barındırdığın bir ev sunucusuna çevirir. README'nin özeti: tek bir APK kur, sunucuyu başlat, web panelini aç; root ya da Termux gerekmez. Telefon üzerinde açılıp kapatılabilen modüller çalışır; README'deki tablodan bazıları (varsayılan portlarıyla):

- Web paneli (8800): canlı durum, modüller, dosyalar, terminal, ayarlar, güncellemeler.
- SSH ve SFTP (8022): yalnız açık anahtarla giriş.
- Caddy (8080): `~/www` klasörünü ve barındırılan siteleri sunar.
- Jellyfin (8096): telefonun MediaCodec donanım kodlamasıyla medya kütüphanesi.
- Immich (2283): fotoğraf ve video yedekleme (machine learning kapalı).
- qBittorrent, aria2, Radarr, Sonarr, Prowlarr, Jellyseerr: indirme ve medya düzenleme.
- Home Assistant (8123), Eclipse Mosquitto MQTT broker, AdGuard Home.
- Local AI (8090): llama.cpp, sohbet ve `/v1` altında OpenAI uyumlu API.
- Vaultwarden, Syncthing, kendi alan adın için posta sunucusu (Stalwart), Minecraft Java sunucusu (64-bit telefonlar), MCP server (varsayılan kapalı).
- Uzaktan erişim için Tailscale ya da Cloudflare Tunnel.

USB bellekleri ve microSD kartları NAS gibi paylaşabilir, GitHub'daki bir repoyu adres, dal ve portla verip uygulamayı telefonda derleyip yayına alabilirsin (Node.js, Python, Go, PHP, Bun, Deno ve statik siteler). README'ye göre telemetri, hesap ve analiz yok. Lisansı GPL-3.0.

## Gereksinimler

- Android 9 ya da üstü; README 64-bit telefon öneriyor. Immich ve yerel llama.cpp 64-bit ister.
- Yer: README'ye göre Jellyfin yaklaşık 420 MB (2 GB boş yer önerilir), Immich yaklaşık 1,6 GB, Home Assistant yaklaşık 900 MB; medya için ayrıca yer. Uygulamalar ve AI modelleri ayrıca indirilir.
- Paneli açmak için aynı güvenilir ağda bir tarayıcı.
- SSH için bilgisayarında bir açık anahtar (örneğin `~/.ssh/id_ed25519.pub`).
- Sağlıklı bir batarya ve havalandırma (README: şişmiş ya da hasarlı batarya kullanılmamalı).
- Kaynaktan derlemek için: JDK 17+, Go 1.23+, NDK r27+ ile Android SDK.

## Kurulum

README'deki indirme tablosundan telefonuna uyan APK'yı seç (sürüm 1.0.0):

- Çoğu telefon, 64-bit ARM: `homedroid-1.0.0-arm64-v8a.apk`
- Eski 32-bit ARM telefonlar: `homedroid-1.0.0-armeabi-v7a.apk`
- x86_64 emülatörler ve uyumlu Chromebook'lar: `homedroid-1.0.0-x86_64.apk`
- Emin değilsen (daha büyük dosya): `homedroid-1.0.0-universal.apk`

Dosyalar https://github.com/sudiptacmd/homedroid/releases/tag/v1.0.0 sayfasında. APK'yı telefonda açıp tarayıcıdan ya da dosya yöneticisinden kuruluma izin ver, ya da bilgisayardan:

```sh
adb install homedroid-1.0.0-arm64-v8a.apk
```

İndirdiğin dosyayı Releases sayfasındaki `SHA256SUMS` ile karşılaştır. README'ye göre imzalı sürümler önceki imzalı sürümün üstüne kurulur, uygulamalar ve veri kalır. Homedroid'i güncellemek için: panel → Settings → App updates.

**Kaynaktan derleme** (README'deki komutlar; Linux ve macOS yardımcıları proje içi araçları kurar):

```sh
tools/setup-dev.sh --ndk --go
source tools/dev.sh
native/build-all.sh
./gradlew assembleRelease
adb install app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

README'ye göre kendi anahtarınla imzalamazsan yerel derleme debug anahtarını kullanır ve resmî imzalı sürümün üstüne güncelleme olarak kurulamaz.

## İlk çalıştırma

README'nin "Getting started" adımları:

1. APK'yı kur ve Homedroid'i aç.
2. **Start server**'a dokun. Panel adresini kopyala (örneğin `http://192.168.1.20:8800`). Parolayı **Dashboard login** gösterir.
3. Arka planda çalışmasına izin ver: **Settings → Battery settings → allow**. Samsung'da Homedroid'i *Never sleeping apps* listesine ekle. Android 12+ için uygulamanın süreç sınırı yönergesini izle.
4. Adresi aynı güvenilir ağdaki bir tarayıcıda aç ya da telefonda **Open control panel**'e dokun. İstediğin modülleri kur.
5. SSH için açık anahtarını (`~/.ssh/id_ed25519.pub`) **Settings → SSH public keys** altına ekle.
6. Telefonu havadar tut; üreticinin şarj sınırı ayarı varsa kullan.

Sonra bilgisayarından (README'deki örnekler; `<phone-ip>` yerine telefonun adresini yaz):

```sh
ssh -p 8022 <phone-ip>                     # shell; `alpine` enters Alpine Linux
sftp -P 8022 <phone-ip>                    # files; put a website in www/
ssh -p 8022 <phone-ip> torrent 'magnet:?…' # download into Media/Downloads
ssh -p 8022 <phone-ip> torrent list        # progress
```

Hazır modüllerin dışındaki Linux araçları için README'nin Alpine paket rehberi: https://homedroid.seltiv.com/guides/alpine-packages/

Uzaktan erişim için **Tailscale**'i açıp giriş bağlantısını izle ya da servisin yerel portuna yönlenen bir host adıyla **Cloudflare Tunnel** kur. README'ye göre ikisi de modem port yönlendirmesi olmadan, CGNAT arkasında çalışır; her modülün kendi kurulum rehberi var.

## Sık takılınan yerler

- Alpine açıldıktan sonra bir modülün kurulumu başarısız olursa README yeni bir Terminal ya da SSH oturumunda `PROOT_VERBOSE=2 alpine` çalıştırmayı söylüyor; PRoot'un nerede takıldığını gösterir.
- Pil tasarrufu sunucuları durdurabilir; 3. adımdaki pil izni ve Samsung'daki *Never sleeping apps* ayarı bunun için.
- Yerel ağdaki doğrudan adres HTTP, yani şifresiz. README uzaktan erişim için Tailscale ya da Cloudflare Tunnel öneriyor.
- Panel parolası web terminalini de açar; README bunu bir SSH anahtarı gibi korumanı söylüyor.
- Radarr, Sonarr ve Prowlarr ilk girişi kendileri oluşturduğunda başlangıç parolası panelde modül kartındaki **Connection details** altında; girişten sonra uygulamanın ayarlarından değiştir (README, Security bölümü).
- Linux uygulamaları proot altında çalışır; paket kurulumu ve veritabanı gibi sistem çağrısı yoğun işler yavaştır. README'ye göre GPIO, USB radyolar ve kısıtsız Linux için Raspberry Pi daha uygun.
- Hata bildirirken README telefon modelini, Android sürümünü ve servis günlüğünü eklemeni istiyor.

## Bağlantılar

- Repo: https://github.com/sudiptacmd/homedroid
- Site ve video rehberler: https://homedroid.seltiv.com/ · https://homedroid.seltiv.com/guides/
- Sürümler: https://github.com/sudiptacmd/homedroid/releases (son sürüm v1.0.0, 6 Aralık 2026)
- Değişiklik günlüğü: https://github.com/sudiptacmd/homedroid/blob/main/CHANGELOG.md
- Masaüstü yardımcısı (Homedroid Desktop): https://github.com/sudiptacmd/homedroid/blob/main/desktop/README.md
- Issues: https://github.com/sudiptacmd/homedroid/issues
- Lisans: GPL-3.0 (https://github.com/sudiptacmd/homedroid/blob/main/LICENSE)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-07-3 videosu için hazırlandı: https://www.youtube.com/shorts/gZ9a0IJEkAE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
