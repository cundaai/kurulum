---
repo: fastrepl/anarlog
url: https://github.com/fastrepl/anarlog
lisans: MIT
surum: desktop_v2.0.20 (2026-12-18)
readme_tarihi: 2026-12-13
dogrulama: denenmedi
bolum: trend-short/t2026-12-19-6
ozet: Toplantıya bot sokmadan cihazın sesinden not alan, yazıya dökmeyi bilgisayarda yapabilen ve notları yerel SQLite'ta tutan açık kaynak toplantı not defteri.
---

# anarlog — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

anarlog, toplantılar için yerelde çalışan açık kaynak bir yapay zekâ not defteri; README kendini Granola'nın açık kaynak alternatifi olarak tanıtıyor. Görüşmeye bot göndermeden cihazının sesini dinleyerek not alır, yazıya dökmeyi bilgisayarında yapabilir ve notları yerel bir SQLite veritabanında tutar. README'deki "ne nerede çalışır" tablosuna göre ses kaydı cihazında kalır; yazıya dökme cihazdaki bir modelle, yerel bir sunucuyla ya da seçtiğin bir sağlayıcıyla yapılır; özet ve sohbet için yerel model, kendi API anahtarın ya da isteğe bağlı Anarlog Cloud (ABD) seçilebilir. Pro olmadan eşitleme yalnız yerelde. Lisansı MIT.

## Gereksinimler

- macOS 15 ya da sonrası (Apple Silicon ya da Intel). Linux (Debian, Ubuntu, AppImage, `.deb`, Arch) ve Windows x64 sürümleri beta.
- Cihazda canlı yazıya dökme (Soniqo, Apple Speech) desteklenen bir Apple Silicon Mac ister. Yerleşik Whisper modelleri Apple Silicon, Windows ve Linux'ta (x86-64'te AVX2, FMA, F16C ve BMI2 destekli işlemci) cihazda ama canlı değil, toplu çalışır. Intel Mac'te yerel bir yazıya dökme sunucusu ya da seçtiğin bir sağlayıcı gerekir.
- Özet ve sohbet için yerel bir model ya da kendi API anahtarın (örneğin `<API_ANAHTARI>`), veya isteğe bağlı Anarlog Cloud.

## Kurulum

macOS:

```bash
brew install --cask anarlog
```

Ya da https://anarlog.so/download adresinden DMG. Windows için kurucu ya da Microsoft Store aynı sayfada; Linux için AppImage, `.deb` ve Arch PKGBUILD de orada ve masaüstü kurulum belgesinde.

Debian ve Ubuntu için imzalı APT deposu (README'deki komutlar):

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://anarlog.so/apt/anarlog-archive-keyring.asc \
  | sudo tee /etc/apt/keyrings/anarlog.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/anarlog.asc

sudo tee /etc/apt/sources.list.d/anarlog.sources > /dev/null <<'EOF'
Types: deb
URIs: https://anarlog.so/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/anarlog.asc
EOF

sudo apt update && sudo apt install anarlog
```

Yeni sürümler bundan sonra `apt upgrade` ile gelir. Her sürüm, her derleme için SHA-256 özetiyle GitHub Releases'te.

## İlk çalıştırma

README ilk toplantı kaydı için sitedeki hızlı başlangıç belgesine yönlendiriyor (https://docs.anarlog.so/quickstart); README'nin kendisinde adım adım bir ilk kayıt örneği yok. README'den çıkan akış:

1. Uygulamayı aç ve yazıya dökme yolunu seç: cihazdaki model, yerel sunucu ya da bir sağlayıcı.
2. Özet ve sohbet için yerel bir model, kendi API anahtarını ya da Anarlog Cloud'u seç.
3. Toplantını kaydet; ses cihazında kaydedilir, not ve döküm yerel SQLite ve yerel dosyalarda saklanır.

## Sık takılınan yerler

- Paylaşım yalnız sen paylaştığında olur. README'ye göre bir notu paylaşmak başlığı, toplantı zamanını, katılımcıları ve özeti gönderir; kayıt yalnız "Share audio" açıksa eklenir.
- Pro ile CloudSync öntanımlı olarak açıktır ve şifreleme kurulumu bitince başlar; Settings → Notes and sync'ten kapatılabilir.
- Intel Mac'te cihazda canlı yazıya dökme yok; yerel bir yazıya dökme sunucusu ya da sağlayıcı kullan.

## Bağlantılar

- Repo: https://github.com/fastrepl/anarlog
- Site ve indirme: https://anarlog.so · https://anarlog.so/download
- Belgeler: https://docs.anarlog.so/quickstart · https://docs.anarlog.so/desktop-installation · https://docs.anarlog.so/sharing
- Sürümler: https://github.com/fastrepl/anarlog/releases/latest (son sürüm desktop_v2.0.20, 18 Aralık 2026)
- Issues: https://github.com/fastrepl/anarlog/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-19-6 videosu için hazırlandı: https://www.youtube.com/shorts/d2ElI2iE3yo. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
