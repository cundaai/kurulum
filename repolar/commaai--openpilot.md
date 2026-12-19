---
repo: commaai/openpilot
url: https://github.com/commaai/openpilot
lisans: MIT
surum: v1.0 (2026-12-15)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: 2026-W51-3
ozet: Desteklenen 325'ten fazla otomobilde sürüş destek sistemini (adaptif hız sabitleyici ve şerit ortalama) yükselten açık kaynak robotik işletim sistemi.
---

# openpilot — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Önemli: README bilgisayara kurulan bir program anlatmıyor. openpilot arabada, comma'nın kendi cihazında çalışır; README yalnız gereken parçaları sayar ve cihaz kurulumunu comma'nın sitesine bırakır. Bilgisayarda geliştirme ortamı kurmanın adımları reponun `tools/README.md` dosyasında (son değişiklik 18 Ekim 2026) ve aşağıda ondan aktarıldı.

## Ne işe yarar

openpilot, comma.ai'nin geliştirdiği açık kaynak bir robotik işletim sistemi. Bugün desteklenen 325'ten fazla otomobilde fabrika sürüş destek sisteminin yerine geçer. Güvenlik belgesine (docs/SAFETY.md) göre bir adaptif hız sabitleyici (ACC) ve şerit ortalama (ALC) sistemidir: **otonom sürüş sistemi değildir**, çarpışma önleme sistemi de değildir. Sürücü her an dikkatli olmalı ve kontrolü almaya hazır olmalı; fren, gaz ya da direksiyonla openpilot'u her an devreden çıkarabilir ve openpilot uyarmadan devreden çıkabilir. Sürücünün dikkatini izleyen bir kamera özelliği var. Lisansı MIT.

## Gereksinimler

Arabada kullanmak için README dört şey sayar:

1. **Desteklenen cihaz:** comma four (https://comma.ai/shop/comma-four).
2. **Yazılım:** comma four'un kurulum adımında özel yazılım adresi girilir; sürüm hâli için `openpilot.comma.ai` adresi kullanılır.
3. **Desteklenen araba:** desteklenen 325'ten fazla araçtan biri; liste reponun `docs/CARS.md` dosyasında.
4. **Araç kablo seti (car harness):** comma four'u arabaya bağlamak için (https://comma.ai/shop/car-harness).

README'ye göre openpilot başka donanımlarda da çalıştırılabilir ama tak-çalıştır değildir.

Bilgisayarda geliştirme için (`tools/README.md`): Linux; openpilot'un çoğu macOS'ta da doğrudan çalışır; Windows'ta WSL (önerilen dağıtım `Ubuntu-24.04`).

## Kurulum

**Arabada:** README cihaz ve kablo setinin arabaya nasıl takılacağını kendisi anlatmıyor; ayrıntılı talimat https://comma.ai/setup adresinde. Cihazın kurulumunda yazılım adresi olarak aşağıdaki dallardan biri girilir (README'deki tablo, comma four için):

- `openpilot.comma.ai` → `release-mici`: sürüm dalı.
- `openpilot-test.comma.ai` → `release-mici-staging`: yeni sürümleri biraz erken almak için.
- `openpilot-nightly.comma.ai` → `nightly`: en yeni geliştirme dalı, kararlı olması beklenmemeli.
- `installer.comma.ai/commaai/nightly-dev` → `nightly-dev`: nightly artı bazı arabalar için deneysel özellikler.

comma 3X için dalların adı `release-tizi`, `release-tizi-staging`, `nightly`, `nightly-dev`; chestnut için README ayrı adresler veriyor (`installer.comma.ai/commaai/nightly-chestnut` ve `installer.comma.ai/commaai/nightly-chestnut-dev`).

**Bilgisayarda geliştirme ortamı:** README'nin en üstündeki hızlı başlangıç satırı şu; README ne yaptığını ayrıca anlatmıyor:

```bash
bash <(curl -fsSL openpilot.comma.ai)
```

Elle kurulum `tools/README.md` dosyasından (Linux ve macOS):

```bash
git clone https://github.com/commaai/openpilot.git
```

```bash
cd openpilot
tools/op.sh setup
```

Python bağımlılıklarının kurulu olduğu kabuğu aç:

```bash
source .venv/bin/activate
```

openpilot'u derle:

```bash
scons -u
```

Windows'ta önce WSL kur, sonra aynı Linux adımlarını izle.

## İlk çalıştırma

Arabada ilk sürüşten önce güvenlik belgesini ve sınırlamalar belgesini (docs/LIMITATIONS.md) dikkatle oku; README "alpha kalitesinde, yalnız araştırma amaçlı yazılım, bir ürün değil" diyor ve yerel yasalara uymanın kullanıcının sorumluluğu olduğunu yazıyor.

Donanımı olmadan bilgisayarda denemek için reponun `docs/how-to/replay-a-drive.md` belgesi (donanım gerektirmez) kayıtlı bir örnek sürüşü yeniden oynatmayı gösterir:

```bash
openpilot/tools/replay/replay --demo
```

Diğer geliştirici araçları (CAN mesajlarını izleyen cabana, plotjuggler, simülatör, joystick) `tools/` klasöründe.

## Sık takılınan yerler

- WSL 2'de arayüz ya da simülatör yavaşsa `tools/README.md` donanım hızlandırmayı açmak için `GALLIUM_DRIVER=d3d12` değişkenini öneriyor; kalıcı olması için `~/.bashrc` dosyasına `export GALLIUM_DRIVER=d3d12` eklenir.
- Veri: README'ye göre openpilot varsayılan olarak sürüş verisini (yola bakan kameralar, CAN, GPS, IMU ve sistem kayıtları) comma'nın sunucularına yükler; veri toplama kapatılabilir. Sürücüye bakan kamera ve mikrofon yalnız ayarlarda açıkça izin verilirse kaydedilir. Kullanmakla gizlilik politikasını kabul etmiş olursun.
- `master` ya da başka dalları doğrudan çalıştırmak destekleniyor ama README hazır derlenmiş dallardan birini öneriyor.

## Bağlantılar

- Repo: https://github.com/commaai/openpilot
- Site: https://comma.ai/openpilot · Cihaz ve kablo seti kurulumu: https://comma.ai/setup
- Belgeler: https://docs.comma.ai · Topluluk wiki'si: https://github.com/commaai/openpilot/wiki
- Desteklenen arabalar: https://github.com/commaai/openpilot/blob/master/docs/CARS.md
- Güvenlik: https://github.com/commaai/openpilot/blob/master/docs/SAFETY.md · Sınırlamalar: https://github.com/commaai/openpilot/blob/master/docs/LIMITATIONS.md
- Geliştirme ortamı: https://github.com/commaai/openpilot/blob/master/tools/README.md
- Sürümler: https://github.com/commaai/openpilot/releases (son sürüm v1.0, 15 Aralık 2026)
- Issues: https://github.com/commaai/openpilot/issues · Discord: https://discord.comma.ai
- Video: Haftanın Popüler Repoları, 18 Aralık 2026 bölümü (listenin 4. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-3 bölümü](../bolumler/2026-W51-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=8n7nA_wZIxs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
