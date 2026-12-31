---
repo: Bennettxai/FounderOS
url: https://github.com/Bennettxai/FounderOS
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-28
dogrulama: denenmedi
bolum: trend-short/t2026-12-30-10
ozet: Tek kişilik bir şirketi AI agent'larla tek ekrandan yürütmek için, kendi bilgisayarında çalışan masaüstü uygulaması.
---

# FounderOS — kurulum ve ilk örnek

> **Bu belge, README'nin 28 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

FounderOS 2.0, bir işletme sahibinin şirketini agent'lar ve ortak bir bilgi tabanıyla yürüttüğü Electron tabanlı masaüstü uygulamasıdır. BusinessOS'un bir fork'udur. Agent listesi ve onay bekleyen işler, ekip sohbeti, müşteri adayları ve gelir hunisi, içerik ölçümü ve token kullanımı için ayrı ekranları var. README, bunun bitmiş bir işletme değil bir temel olduğunu söylüyor: kayıtları ve iş akışlarını sen tanımlarsın. Lisansı Apache-2.0.

Kurulumun ayrıntıları README'den ve reponun `docs/founderos/SETUP.md` belgesinden (23 Kasım 2026).

## Gereksinimler

- macOS. Kurulum belgesi Mac için yazılmış.
- README'nin tablosu: Node.js 22 ya da üstü, pnpm 9.15.4, Go 1.26.2, PostgreSQL 14 ya da üstü, Redis 7 ya da üstü, Elixir ve Mix, Python 3.
- SETUP.md ayrıca Xcode Command Line Tools, pgvector ve CMake istiyor; pgvector yüzünden PostgreSQL 18 kullanıyor.

## Kurulum

SETUP.md'deki araç kurulumu:

```sh
brew install go postgresql@18 pgvector redis elixir cmake gitleaks gh
fnm install 24                                        # or any Node 22+
curl -LsSf https://astral.sh/uv/install.sh | sh       # uv
```

Repoyu GitHub'dan indir (SETUP.md'deki `git clone` satırı geliştiricinin kendi bilgisayarındaki klasörü gösteriyor, sende çalışmaz). Sonra repo klasöründe:

```sh
(cd web && npm ci && npx playwright install chromium)    # the gate scripts load js-yaml from web/
(cd optimal-engine && mix deps.get && mix compile)       # see the note below
FOS_HEADLESS=1 make fos-dev                              # or make fos-dev to open Electron too
scripts/fos/dev-verify
```

README'nin "Start Here" bölümündeki `make onboard` adımları üst proje BusinessOS'u kurar, FounderOS'u değil.

## İlk çalıştırma

1. Tarayıcıda `http://127.0.0.1:5300` adresini aç. Yerel kurulumda oturum açma yoktur, doğrudan Home ekranı gelir.
2. Masaüstü penceresiyle açmak için `FOS_HEADLESS` olmadan `make fos-dev`.
3. Durdurmak için `make fos-stop`.

## Sık takılınan yerler

- SETUP.md'ye göre kurulum varsayılan olarak sahte servislerle açılır (modeller, Stripe, içerik çekme, Google Drive ve başkaları). Gerçek kullanım için kendi anahtarlarını bağlaman gerekir; ayrıntı belgenin "Fakes and live mode" bölümünde.
- `make fos-dev` OptimalEngine'i 90 saniye bekler, ilk derleme daha uzun sürebilir. Zaman aşımında `.run/optimal-engine.log` dosyasına bak, açılınca komutu yeniden çalıştır.
- Portlar sabittir; aynı Mac'te iki kopya birlikte çalışmaz.
- PostgreSQL ve Redis'i genel servis olarak başlatma; başlatıcı kendi kopyalarını çalıştırır.
- Sorun çözmek için `.run/pgdata` klasörünü silme: yerel veritabanın orada.

## Bağlantılar

- Repo: https://github.com/Bennettxai/FounderOS
- Site: https://founderos.sh
- Kurulum belgesi: https://github.com/Bennettxai/FounderOS/blob/main/docs/founderos/SETUP.md
- Issues: https://github.com/Bennettxai/FounderOS/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-30-10 videosu için hazırlandı: https://www.youtube.com/shorts/jpgiSiNA7kY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
