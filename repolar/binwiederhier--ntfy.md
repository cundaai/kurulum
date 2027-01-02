---
repo: binwiederhier/ntfy
url: https://github.com/binwiederhier/ntfy
lisans: Apache-2.0
surum: v2.41.0 (2026-12-30)
readme_tarihi: 2026-12-30
dogrulama: denenmedi
bolum: 2026-W53-3
ozet: Tek satırlık bir istekle telefonuna ya da bilgisayarına bildirim gönderen açık kaynak servis.
---

# ntfy — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README kurulum için kendi belgelerine yönlendiriyor; komutlar reponun docs/install.md dosyasından (1 Ocak 2027'de okundu).

## Ne işe yarar

ntfy ("notify" diye okunuyor), bir script'ten telefonuna ya da bilgisayarına bildirim göndermeni sağlıyor. Bir konu adı seçiyorsun, telefondaki uygulamada o konuya abone oluyorsun; o adrese gönderilen her mesaj bildirim olarak geliyor. Yedekleme bitince ya da bir iş hata verince haber almak için kullanılıyor. ntfy.sh üzerindeki hizmeti kayıt olmadan kullanabiliyor ya da sunucuyu kendin kurabiliyorsun. Barındırılan hizmetin ücretli planları da var.

## Gereksinimler

- Yalnız bildirim göndermek için bir şey kurman gerekmiyor; `curl` yeterli.
- Telefonda ntfy uygulaması: Google Play, F-Droid ya da App Store.
- Kendi sunucun için Linux ya da Windows; Docker imajı da var. macOS'ta yalnız komut satırı aracı destekleniyor.

## Kurulum

Kendi sunucunu kurmayacaksan telefona uygulamayı kurman yeter.

Debian ya da Ubuntu'da sunucu (amd64):

```bash
wget https://github.com/binwiederhier/ntfy/releases/download/v2.41.0/ntfy_2.41.0_linux_amd64.deb
sudo dpkg -i ntfy_*.deb
sudo systemctl enable ntfy
sudo systemctl start ntfy
```

Mac ve Linux'ta yalnız komut satırı aracı (topluluk paketi):

```
brew install ntfy
```

Windows'ta: `scoop install ntfy`

## İlk çalıştırma

README ve kurulum belgesi adım adım bir ilk örnek vermiyor. Genel akış:

1. Telefondaki uygulamada tahmin edilmesi zor bir konu adı yazıp abone ol.
2. Bilgisayarından `https://ntfy.sh/<konu-adı>` adresine PUT ya da POST isteğiyle mesajı gönder. Hazır `curl` örnekleri: https://ntfy.sh/docs/publish/
3. Komut satırı aracını kurduysan göndermek için `ntfy publish`, dinlemek için `ntfy subscribe` kullan.

Kendi sunucunu elle başlatmak için `ntfy serve`.

## Sık takılınan yerler

- Herkese açık sunucuda konu adını bilen o konuyu okuyabilir; adı parola gibi seç ve gizli bilgi gönderme.
- Eski Debian deposu archive.heckel.io yerine artık archive.ntfy.sh kullanılıyor.
- Sunucu ayarları Linux'ta `/etc/ntfy/server.yml` dosyasında.

## Bağlantılar

- Repo: https://github.com/binwiederhier/ntfy
- Belgeler: https://ntfy.sh/docs/
- Kurulum: https://ntfy.sh/docs/install/
- Telefon uygulaması: https://ntfy.sh/docs/subscribe/phone/
- Issues: https://github.com/binwiederhier/ntfy/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-3 bölümü](../bolumler/2026-W53-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=CVk_HqmWe7o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
