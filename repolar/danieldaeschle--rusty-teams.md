---
repo: danieldaeschle/rusty-teams
url: https://github.com/danieldaeschle/rusty-teams
lisans: MIT
surum: v0.10.0 (2026-12-15)
readme_tarihi: 2026-12-15
dogrulama: denenmedi
bolum: 2026-W51-2
ozet: Microsoft Teams sohbetlerini Rust ile yazılmış hızlı, yerel bir masaüstü uygulamasında açan, resmî olmayan açık kaynak Teams istemcisi.
---

# rusty-teams — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Rusty Teams, Microsoft Teams için Rust ile yazılmış yerel bir masaüstü istemcisidir; Windows, Linux ve macOS'ta çalışır, arayüzü GPUI ile çizilir. İş hesabınla oturum açarsın; README'ye göre kayıt gerektirmez, hesabının zaten kullandığı Teams web uygulamasının API'larını kullanır. Önce yerel cache'ten açılır, sonra Teams'in gerçek zamanlı bağlantısıyla eşitlenir. Sohbetler ve kanallar, sabitleme ve klasörler, okundu bilgisi, yazıyor göstergesi, durum, etkinlik akışı ve çevrimdışı tam metin arama (Ctrl+K) var. Lisansı MIT.

README açıkça uyarıyor: proje **resmî değildir, Microsoft'la bağı yoktur** ve kullandığı web API'ları her an değişebilir.

## Gereksinimler

- Windows, Linux ya da macOS.
- Bir Microsoft Teams iş hesabı. Şirketinin BT politikası resmî olmayan istemcilere izin vermeyebilir; kullanmadan önce kontrol et.
- Kaynaktan derlemek için Rust araç zinciri (`cargo`). Linux'ta ayrıca clang 21+, mold ve README'deki kitaplıklar.

## Kurulum

README'ye göre en kolay yol: Releases sayfasından platformuna uygun derlemeyi indir ve iş hesabınla oturum aç.

- Sürümler: https://github.com/danieldaeschle/rusty-teams/releases
- `main` dalının nightly derlemeleri `v<next version>-nightly.<date>` etiketli ön sürümlerdir.

Kaynaktan derlemek için README'deki komut:

```bash
cargo run --release -p app
```

Linux'ta gereken paketler (README'den olduğu gibi):

```bash
sudo apt install clang mold sccache pkg-config libclang-dev libglib2.0-dev libfontconfig-dev \
  libasound2-dev libpulse-dev libva-dev libxkbcommon-dev libxkbcommon-x11-dev libx11-dev \
  libxcb1-dev libxext-dev libxfixes-dev libxdamage-dev libxrandr-dev libxcomposite-dev \
  libwayland-dev libpipewire-0.3-dev
```

## İlk çalıştırma

1. Uygulamayı aç ve iş hesabınla oturum aç. README'ye göre uygulama parolanı görmez; Microsoft oturumu oturum açma tarayıcı profilinde kalır.
2. Hesap bağlamadan denemek istersen demo verisiyle başlat:

```bash
cargo run -p app -- --demo
```

## Sık takılınan yerler

- Linux'ta dağıtımın eski bir clang veriyorsa README clang 21+ için apt.llvm.org adresini gösteriyor.
- macOS ve Windows paketleri için README'deki script'ler: `scripts/build-macos.sh crates/app teams` (Apple Silicon), `scripts/build-windows.sh crates/app teams` (WSL ya da Linux'tan Windows `.exe`).
- Teams web API'ları değişirse istemci bozulabilir; bu durumda yeni sürümü bekle ya da issues sayfasına bak.

## Bağlantılar

- Repo: https://github.com/danieldaeschle/rusty-teams
- Site: https://danieldaeschle.github.io/rusty-teams/
- Sürümler: https://github.com/danieldaeschle/rusty-teams/releases (son sürüm v0.10.0, 15 Aralık 2026)
- Issues: https://github.com/danieldaeschle/rusty-teams/issues
- Katkı: CONTRIBUTING.md ve AGENTS.md (repoda)
- Lisans: MIT

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-2 bölümü](../bolumler/2026-W51-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=e1xgP7voLEc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
