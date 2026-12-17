---
repo: cjpais/Handy
url: https://github.com/cjpais/Handy
lisans: MIT
surum: v0.10.3 (2026-12-07)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: 2026-W51-2
ozet: Kısayola basıp konuştuğunu internete göndermeden yazıya çeviren ve istediğin metin kutusuna yapıştıran açık kaynak masaüstü dikte uygulaması.
---

# Handy — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Handy, tamamen çevrimdışı çalışan, açık kaynak ve genişletilebilir bir konuşmadan yazıya (speech-to-text) masaüstü uygulamasıdır. Bir kısayola basar, konuşur, bırakırsın; söylediklerin o an kullandığın uygulamadaki metin kutusuna yapıştırılır. README'ye göre ses bilgisayarından çıkmaz: sessizlik Silero VAD ile ayıklanır, yazıya çevirme Whisper (Small, Medium, Turbo, Large; varsa GPU hızlandırmalı) ya da Parakeet modelleriyle yapılır. Windows, macOS ve Linux'ta çalışır. Lisansı MIT.

## Gereksinimler

- Windows, macOS ya da Linux (Debian/Ubuntu için `.deb` paketi var).
- Mikrofon ve erişilebilirlik izni (yazıyı başka uygulamalara yapıştırmak için).
- İlk çalıştırmada model indirmek için internet; sonrasında çevrimdışı çalışır. Modeller yüzlerce MB ile 1,6 GB arası.

## Kurulum

Son sürümü Releases sayfasından ya da https://handy.computer sitesinden indir ve kur.

- macOS, Homebrew ile: `brew install --cask handy`
- Windows, winget ile: `winget install cjpais.Handy`
- Debian/Ubuntu, indirilen `.deb` dosyasını APT ile kur (bağımlılıklar kendiliğinden gelir):

```bash
sudo apt install ./Handy_*.deb
```

README'ye göre Homebrew ve winget paketlerini Handy geliştiricileri bakmıyor. Kaynaktan derleme için repodaki BUILD.md.

## İlk çalıştırma

1. Handy'yi aç ve istenen sistem izinlerini ver (mikrofon, erişilebilirlik).
2. Settings'te kısayolunu ayarla. Kısayolu basılı tutup konuşabilir, bırakınca durdurabilirsin; ya da bir kez basıp kaydı açıp kapatabilirsin.
3. Herhangi bir metin kutusuna tıkla, kısayola bas, konuş, bırak: yazı oraya yapıştırılır.

## Sık takılınan yerler

- `.deb` paketini `dpkg -i` ile kurduysan ve bağımlılıklar eksikse README'deki çözüm: `sudo apt --fix-broken install`.
- Proxy ya da kısıtlı ağ yüzünden modeller inmiyorsa README modelleri elle kurmayı anlatıyor: About bölümündeki "App Data Directory" içinde bir `models` klasörü oluştur, model dosyasını tarayıcıdan indirip oraya koy. macOS için klasör komutu:

```bash
mkdir -p ~/Library/Application\ Support/com.pais.handy/models
```

## Bağlantılar

- Repo: https://github.com/cjpais/Handy
- Site: https://handy.computer
- Sürümler: https://github.com/cjpais/Handy/releases (son sürüm v0.10.3, 7 Aralık 2026)
- Derleme: BUILD.md (repoda)
- Issues: https://github.com/cjpais/Handy/issues
- Lisans: MIT

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-2 bölümü](../bolumler/2026-W51-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=e1xgP7voLEc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
