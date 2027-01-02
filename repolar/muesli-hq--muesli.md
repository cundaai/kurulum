---
repo: Muesli-HQ/muesli
url: https://github.com/Muesli-HQ/muesli
lisans: MIT
surum: v0.8.9 (2027-01-01)
readme_tarihi: 2026-12-31
dogrulama: denenmedi
bolum: yerine/y2026-W53
ozet: Mac'te toplantıyı ve konuşmayı yazıya döken, ses tanımayı varsayılan olarak bilgisayarın içinde yapan açık kaynak uygulama.
---

# muesli — kurulum ve ilk örnek

> **Bu belge, README'nin 31 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Muesli, GitHub açıklamasında kendini Granola, WisprFlow ve Littlebird/Screenpipe alternatifi olarak tanıtan bir macOS uygulaması. Toplantıda mikrofonu ve sistem sesini toplantıya bot sokmadan kaydeder, konuşanları etiketleyerek yazıya döker. Bir kısayolla konuştuklarını imlecin olduğu yere yazar. Ses tanıma varsayılan olarak Mac'in içinde çalışır; dışarıdaki yazıya dökme ve yapay zekâ servisleri isteğe bağlıdır ve açarsan gereken içerik o servise gider. Lisansı MIT.

## Gereksinimler

- Apple Silicon işlemcili Mac, macOS 14.2 ya da üstü (bazı modeller daha yeni sürüm isteyebilir)
- Homebrew ile kuracaksan Homebrew
- Kaynaktan derlemek için macOS 26 üzerinde Xcode 26.6 (Swift 6.3)

## Kurulum

Son `.dmg` dosyasını [Releases](https://github.com/Muesli-HQ/muesli/releases) sayfasından indir, aç ve Muesli'yi Applications klasörüne taşı. Ya da Homebrew ile kur:

```bash
brew install --cask muesli
```

Kaynaktan derlemek için:

```bash
git clone https://github.com/Muesli-HQ/muesli.git
cd muesli
./scripts/build_localvqe.sh
MUESLI_SKIP_SIGN=1 ./scripts/dev-test.sh
```

Bu yol, ayrı veri klasörü kullanan imzasız bir `MuesliDev.app` kurar.

## İlk çalıştırma

1. Uygulamayı aç; açılış adımları gereken macOS izinlerini sırayla gösterir (mikrofon, sistem sesi kaydı, erişilebilirlik, klavye izleme).
2. **Models** sekmesinden bir ses tanıma modeli seç; model seçilince indirilir.
3. Bir metin alanına tıkla, kısayola basılı tutup konuş; yazı imlecin olduğu yere gelir.
4. Takvimini görmek istersen takvim iznini ver, sonra **Settings → Meetings → Calendars** altından takvimleri seç.

Terminalden kullanmak için uygulamanın içindeki komut satırı aracı:

```bash
export PATH="/Applications/Muesli.app/Contents/MacOS:$PATH"
muesli-cli spec
muesli-cli meetings list --limit 10
```

## Sık takılınan yerler

- Google Takvim'e doğrudan giriş yok; hesabı **System Settings → Internet Accounts** altından macOS'a eklemen gerekiyor.
- README, toplantı görüntüsünü kaydetmeden önce katılımcılardan izin alınmasını istiyor.

## Bağlantılar

- Repo: https://github.com/Muesli-HQ/muesli
- Sürümler: https://github.com/Muesli-HQ/muesli/releases
- Site: https://muesli.works
- Yardım: https://muesli.works/help
- Issues: https://github.com/Muesli-HQ/muesli/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki ["Boşuna para ödeme" derlemesi y2026-W53](../bolumler/yerine-y2026-W53.md) videosu için hazırlandı (yakında — 3 Oca 12:30). Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
