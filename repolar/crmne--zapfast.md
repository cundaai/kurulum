---
repo: crmne/zapfast
url: https://github.com/crmne/zapfast
lisans: MIT
surum: v0.21.3 (2026-11-17)
readme_tarihi: 2026-11-29
dogrulama: denenmedi
bolum: 2026-W48
ozet: Rust ve egui ile yazılmış, tarayıcı motoru olmayan, Linux, macOS ve Windows için hafif ve hızlı resmî olmayan WhatsApp masaüstü uygulaması.
---

# zapfast — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

ZapFast, Rust ile [egui](https://www.egui.rs) ve [fastframe](https://fastframe.dev) üzerine yazılmış bir WhatsApp masaüstü uygulaması. Telefonuna bağlı bir cihaz (companion device) olarak [whatsapp-rust](https://github.com/oxidezap/whatsapp-rust) üzerinden bağlanır, içinde tarayıcı motoru yoktur. README'deki Linux ölçümüne göre bir saniyenin altında açılıyor ve boştayken yaklaşık 200 MB RAM kullanıyor; WhatsApp Web'de bu 1,13 GB.

Biçimli mesaj, yanıt, düzenleme, tepki, dosya, çıkartma, GIF, anket ve sesli mesaj gönderebilir; sesli mesaj ve videoları sohbetin içinde oynatır. Sohbetleri bilgisayarda şifreli bir arşivde tutar, eski mesajları kaydırdıkça telefondan çeker, yerel geçmişi metin ya da ZIP olarak dışa aktarır. Birden çok numarayı tek pencerede bağlayabilir, tema seçebilir, kilitli sohbetleri bir kodla ya da bütün pencereyi uygulama kilidiyle gizleyebilirsin. Arayüz Türkçe dahil birçok dilde. Lisansı MIT.

## Gereksinimler

- Linux, macOS ya da Windows.
- WhatsApp yüklü bir telefon ve WhatsApp hesabı (ZapFast telefona bağlı cihaz olarak çalışır).
- Kaynaktan derlemek için gereken bağımlılıklar README'de yok; [Getting started](https://zapfast.rocks/getting-started/) sayfasında anlatılıyor (repo Rust ile yazıldı, arayüzü hesapsız denemek için `cargo` kullanılıyor).

## Kurulum

README'deki tabloya göre:

macOS (Homebrew ile; ya da [Mac uygulamasını indir](https://zapfast.rocks/download/#macos)):

```bash
brew install --cask crmne/tap/zapfast
```

Arch Linux:

```bash
yay -S zapfast-bin
```

- **Windows:** [indirme sayfasından](https://zapfast.rocks/download/#windows) sana uygun sürümü seç.
- **Öbür Linux dağıtımları:** Nix, AppImage ve başka seçenekler [indirme sayfasında](https://zapfast.rocks/download/#linux).
- **Kaynaktan:** bağımlılıklar ve komutlar için [Getting started](https://zapfast.rocks/getting-started/) sayfasını izle.

## İlk çalıştırma

Telefonunu bağla (README'nin adımları):

1. ZapFast'i aç. Ekranda bir QR kod gösterir.
2. Telefonunda WhatsApp'ı aç, **Ayarlar** → **Bağlı cihazlar** → **Cihaz bağla** yolunu izle ve kodu okut. Ya da ZapFast'te **Link with phone number** düğmesine bas ve telefonunda sekiz karakterlik kodu gir.
3. Son sohbetlerin telefondan gelir; eski mesajlar yukarı kaydırdıkça yüklenir.

Bağlantı yeniden başlatmalardan sonra da sürer. ZapFast'in zaten kaydettiği mesajları okumak için telefonun açık olması gerekmez.

WhatsApp hesabı olmadan yalnız arayüze bakmak için (README'nin katkı bölümünde, repo klasöründe):

```sh
cargo run --features demo -- --demo
```

## Sık takılınan yerler

- ZapFast resmî bir istemci değil, WhatsApp ya da Meta ile bağlantısı yok. README açıkça uyarıyor: resmî olmayan bir istemci kullanmak WhatsApp'ın kullanım koşullarına aykırı olabilir ve hesabın askıya alınabilir; risk senin. Ayrıntı için [Account safety](https://zapfast.rocks/what-is-zapfast/#account-safety) sayfası.
- ZapFast'in henüz neleri yapmadığı [What is ZapFast?](https://zapfast.rocks/what-is-zapfast/) sayfasında listeleniyor; bir özelliği bulamazsan önce oraya bak.
- Bildirimler işletim sisteminin izinlerine ve bildirim ayarlarına bağlı (README).
- Hata bildirmeden ya da özellik istemeden önce CONTRIBUTING.md'yi oku, sonra GitHub'daki issue formlarını kullan.

## Bağlantılar

- Repo: https://github.com/crmne/zapfast
- Site ve indirme: https://zapfast.rocks/ · https://zapfast.rocks/download/
- Rehberler: [Getting started](https://zapfast.rocks/getting-started/) · [Using ZapFast](https://zapfast.rocks/using-zapfast/) · [Settings and files](https://zapfast.rocks/settings-and-files/) · [How it links](https://zapfast.rocks/how-it-links/) · [Making a theme](https://zapfast.rocks/themes/) · [Ölçümler](https://zapfast.rocks/benchmarks/)
- Repo içi belgeler: AGENTS.md (mimari), DEMO.md (demo sayfaları), PACKAGING.md (sürümler ve paketler)
- Sürümler: https://github.com/crmne/zapfast/releases (son sürüm v0.21.3, 17 Kasım 2026)
- Issues: https://github.com/crmne/zapfast/issues/new/choose
- Video: Haftanın Popüler Repoları, 23–29 Kasım 2026 bölümü (listenin 8. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W48 bölümü](../bolumler/2026-W48.md) videosu için hazırlandı: https://www.youtube.com/watch?v=qD5hwLwbUyM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
