---
repo: ersinkoc/phonebox
url: https://github.com/ersinkoc/phonebox
lisans: MIT
surum: v0.10.4 (2026-11-30)
readme_tarihi: 2026-11-30
dogrulama: denenmedi
bolum: trend-short/t2026-12-01-2
ozet: Eski bir Android telefonu Windows, Linux ve macOS bilgisayar için dokunmatik masaüstü paneline çeviren açık kaynak araç.
---

# PhoneBox — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

PhoneBox, eski bir Android telefonu bilgisayarın için masaüstü paneline çevirir. Telefonda tam ekran bir Android uygulaması, bilgisayarda küçük bir masaüstü agent'ı çalışır; ikisi USB ya da Wi-Fi ile bağlanır. README'ye göre telefonda CPU, GPU, RAM, disk ve ağ durumu; Claude, Codex ve Antigravity kota bilgileri, yerel Claude Code, Codex ve OpenCode oturumları; GitHub review ve CI durumu; uygulama ve URL kısayolları, tuş kombinasyonları, makrolar, medya ve ses kontrolleri; saat, hava durumu, takvim, not ve zamanlayıcılar; webhook ve Home Assistant kontrolleri gösterilebilir. İstersen Codex, Claude Code ya da OpenCode izin sorularını telefondan Allow / Deny ile yanıtlarsın. Paneli tarayıcıdaki görsel editörde 142 widget ve 30 şablonla kurarsın. Root, PhoneBox hesabı ya da bulut hizmeti gerekmez; kendi telemetrisi yok. Lisansı MIT.

## Gereksinimler

- Android 5 ya da üstü bir telefon (README Android 6 ve üstünü öneriyor). Telefon uygulaması uygulama mağazalarında yok; yalnız reponun Releases sayfasından gelir.
- Bilgisayar: Windows 10/11 x64 ya da Windows 11 ARM64; Linux x64 / ARM64 (glibc; Alpine gibi musl dağıtımları için hazır sürüm yok); macOS Apple silicon ya da Intel.
- USB ile bağlanmak için veri kablosu ve telefonda USB debugging; yalnız Wi-Fi ile eşleştirmede ikisi de gerekmez.
- .NET kurmana gerek yok: hazır agent sürümleri .NET'i içinde getirir.
- Bazı widget'lar bilgisayardaki araçlara bağlı: örneğin Linux'ta medya için `playerctl`, ses için `wpctl` / `pactl`; macOS'ta `nowplaying-cli`; NVIDIA GPU verisi için `nvidia-smi`.

## Kurulum

**1. Masaüstü agent'ı.** Windows 10/11 x64 ya da Windows 11 ARM64'te normal bir PowerShell penceresine:

```powershell
irm https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.ps1 | iex
```

Linux ya da macOS'ta kendi kullanıcınla:

```sh
curl -fsSL https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.sh | bash
```

README'ye göre kurulum son sürümü indirir, SHA-256 özetini denetler, eksik bağımlılıkları ve oturum açılışında başlatmayı önerir, ayarları http://127.0.0.1:8765 adresinde açar ve Android uygulamasını USB üzerinden de kurabilir. Güncellemek ya da onarmak için kurulumu yeniden çalıştırırsın; ayarlar ve eşleşmeler korunur. README, betikleri çalıştırmadan önce okumanı öneriyor: [setup.ps1](https://github.com/ersinkoc/phonebox/blob/main/setup.ps1) · [setup.sh](https://github.com/ersinkoc/phonebox/blob/main/setup.sh).

Diğer yollar: Releases sayfasından elle indirip açmak, Windows'ta Scoop:

```powershell
scoop bucket add phonebox https://github.com/ersinkoc/phonebox
scoop install main/adb phonebox/phonebox
```

Kaynaktan kurulum için [docs/SETUP.md](https://github.com/ersinkoc/phonebox/blob/main/docs/SETUP.md) ve [docs/DEVELOPMENT.md](https://github.com/ersinkoc/phonebox/blob/main/docs/DEVELOPMENT.md).

**2. Telefonu bağla.**

- USB: telefonda **Developer options → USB debugging** aç, veri kablosunu tak ve telefondaki izin sorusunu onayla. Uygulamayı kurulum kursun ya da **Settings → General → Install the phone app** kullan.
- Yalnız Wi-Fi: APK'yı [son sürümden](https://github.com/ersinkoc/phonebox/releases/latest) kur. Wi-Fi başta kapalıdır: ayarlar sayfasında (tepsi simgesi ya da http://127.0.0.1:8765) **General → Wi-Fi & Tailscale → Let the phone connect without the USB cable** seçeneğini aç, **Save**, sonra üstteki **Restart to apply**. **Pair a phone over Wi-Fi** ile eşleştirme QR kodunu tara ve eşleşen denetim kodunu onayla.

USB ile Wi-Fi arasında kendiliğinden geçiş için Wi-Fi'yi aç ve telefonu bir kez USB ile bağla.

## İlk çalıştırma

1. http://127.0.0.1:8765 adresini aç (Windows'ta tepsi simgesine çift tıklayabilirsin).
2. **Pages** altında bir şablon seç (Home, System, AI quotas, Sessions, Music, Planner, Automation ya da Control Deck), widget'ları sürükleyip boyutlandır, sonra **Save**.
3. Kaydetmeden önce canlı veriyle görmek için **Live preview** kullan.
4. Telefonda sayfalar arasında kaydırarak, sayfa noktalarına dokunarak ya da ses tuşlarıyla geçersin.

Kurmadan denemek için README'de canlı bir demo var: https://ersinkoc.github.io/phonebox/

## Sık takılınan yerler

- Windows agent sürümleri henüz imzasız: README'ye göre SmartScreen ya da antivirüs uyarı verebilir veya engelleyebilir. Ayrıntı [docs/SETUP.md](https://github.com/ersinkoc/phonebox/blob/main/docs/SETUP.md#quick-start) içinde.
- README, USB debugging iznini yalnız güvendiğin bilgisayarlara vermeni söylüyor.
- Wi-Fi ile kurulan telefonda uygulama güncellemeleri, USB yapılandırmadığın sürece elle kurulur.
- Widget'lar bilgisayarın donanımına, kurulu araçlara ve izinlere bağlıdır; Windows on ARM için Windows 11 gerekir. Tam uyumluluk tablosu SETUP.md'de.
- Topluluk eklentileri PhoneBox tarafından incelenmez ve senin yetkinle çalışır; kurmadan önce ne yaptıklarını oku.

## Bağlantılar

- Repo: https://github.com/ersinkoc/phonebox
- Canlı demo: https://ersinkoc.github.io/phonebox/
- Sürümler: https://github.com/ersinkoc/phonebox/releases (son sürüm v0.10.4, 30 Kasım 2026)
- Kurulum ve bağlantı rehberi: https://github.com/ersinkoc/phonebox/blob/main/docs/SETUP.md
- Kullanım rehberi (şablonlar, widget'lar, Claude Code izin soruları, webhook'lar): https://github.com/ersinkoc/phonebox/blob/main/docs/GUIDE.md
- Türkçe README: https://github.com/ersinkoc/phonebox/blob/main/docs/README.tr.md
- Gizlilik: https://github.com/ersinkoc/phonebox/blob/main/PRIVACY.md
- Issues: https://github.com/ersinkoc/phonebox/issues
- Video: Haftanın Popüler Repoları, 1 Aralık 2026 trend Short'u

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-01-2 videosu için hazırlandı: https://www.youtube.com/shorts/ie9vDCXh2Ww. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
