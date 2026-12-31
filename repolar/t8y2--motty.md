---
repo: t8y2/motty
url: https://github.com/t8y2/motty
lisans: Apache-2.0
surum: v0.5.19 (2026-12-29)
readme_tarihi: 2026-12-28
dogrulama: denenmedi
bolum: 2026-W53-2
ozet: SSH terminalini, dosya aktarımını, port yönlendirmeyi, uzak masaüstünü ve yapay zekâ yardımcısını tek pencerede toplayan açık kaynak istemci.
---

# Motty — kurulum ve ilk örnek

> **Bu belge, README'nin 28 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Motty bir masaüstü SSH istemcisi. Terminal, SFTP dosya paneli, port yönlendirme, VNC ve RDP ile uzak masaüstü ve bir yapay zekâ yardımcısı aynı pencerede. Sunucu kayıtlarını OpenSSH ayarından, PuTTY'den ve MobaXterm'den alabiliyor. Parolalar şifreli bir kasada duruyor. NAS ya da ekransız sunucular için tarayıcıdan kullanılan bir Docker sürümü de var. Lisansı Apache-2.0.

## Gereksinimler

- macOS (arm64, amd64), Windows ya da Linux (amd64, arm64).
- Windows paketleri Windows 8 / Windows Server 2012 ya da üstünü ister; yerel terminal için Windows 10 sürüm 1809 ya da üstü gerekir.
- Tarayıcı sürümü için Docker.
- Bağlanacağın bir SSH sunucusu. Yapay zekâ yardımcısı için ayrıca bir model sağlayıcısının anahtarı.

## Kurulum

macOS:

```sh
brew install --cask motty
```

Windows (Scoop):

```powershell
scoop bucket add t8y2 https://github.com/t8y2/scoop-bucket
scoop install t8y2/motty
```

Linux ve diğerleri için paketler (`.deb`, `.rpm`, `.AppImage`, `.dmg`, `.exe`) sürümler sayfasında.

Docker ile tarayıcı sürümü. `<PAROLAN>` yerine kendi güçlü parolanı yaz (README'de örnek bir değer duruyor):

```sh
docker run -d --name motty \
  -p 8090:8090 \
  -e 'MOTTY_PASSWORD=<PAROLAN>' \
  -v motty-data:/data \
  t8y2/motty-web:latest
```

Sonra tarayıcıda `http://localhost:8090` adresini aç ve oturum aç.

## İlk çalıştırma

1. **Hosts** bölümünü aç, **New host** seç.
2. Ad, adres ve hesap adını yaz.
3. Oturum açma yolunu seç: çalışan SSH agent'ı, özel anahtar dosyası ya da parola.
4. Bağlan; ekranda görünen anahtar parmak izini sunucununkiyle karşılaştır, bir kerelik güven ya da kaydet.
5. Sekme, sunucunun komut satırında açılır.

Komut paleti macOS'ta Command+Shift+P, Windows ve Linux'ta Control+Shift+P. Bir klasörde yerel terminal açmak için:

```sh
motty --dir "my project"
```

## Sık takılınan yerler

- Docker sürümünü internete açmadan önce önüne TLS koy ve `MOTTY_SECURE_COOKIES=1` ayarla.
- `/data` için kendi klasörünü bağlıyorsan sahibi uid 1000 olmalı (`chown -R 1000:1000`).
- Yapay zekâ yardımcısının Agent kipi terminalde komut çalıştırabiliyor. README onay adımının bir sandbox olmadığını söylüyor; yanlış komutun kabul edilemeyeceği sunucuda kullanma.
- Linux paketleri imzalı değil; AUR paketi henüz yok.

## Bağlantılar

- Repo: https://github.com/t8y2/motty
- Belgeler: https://motty.page/en/docs
- Docker belgesi: https://motty.page/en/docs/guides/docker
- Sürümler: https://github.com/t8y2/motty/releases

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-2 bölümü](../bolumler/2026-W53-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Yn4V899kyTY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
