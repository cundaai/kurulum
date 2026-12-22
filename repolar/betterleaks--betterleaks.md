---
repo: betterleaks/betterleaks
url: https://github.com/betterleaks/betterleaks
lisans: MIT
surum: v2.0.3 (2026-12-16)
readme_tarihi: 2026-12-16
dogrulama: denenmedi
bolum: 2026-W51
ozet: Klasörlerde, git geçmişinde ve container imajlarında sızmış parola, anahtar ve belirteçleri bulan, geçerli olanları doğrulayıp yetkilerini çıkaran ve iptal edebilen açık kaynak gizli bilgi tarayıcısı.
---

# Betterleaks — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Betterleaks, koda ya da dosyalara yanlışlıkla girmiş gizli bilgileri (API anahtarı, belirteç, parola) bulan bir tarayıcıdır. Dosya sistemini, git geçmişini ve container imajlarını tarar; bulduğu anahtarın hâlâ geçerli olup olmadığını doğrulayabilir, kime ait olduğunu ve hangi yetkileri taşıdığını çıkarabilir, desteklenen sağlayıcılarda iptal isteği gönderebilir ve günlük dosyalarındaki gizli bilgileri karartabilir. Kurallar, süzgeçler, doğrulama ve iptal mantığı Expr diliyle bir TOML dosyasında yazılır. Go kitaplığı olarak da gömülebilir; Python ve C/Rust bağlamaları deneysel. Lisansı MIT; geliştirilmesini Aikido destekliyor.

## Gereksinimler

- macOS, Linux ya da Windows; kurulum yoluna göre Homebrew, `pip`, `mise`, Docker ya da Go.
- Kaynaktan derlemek için Go ve `make`.

## Kurulum

README'deki yollardan birini seç:

```bash
# Package managers (choose one)
brew install betterleaks
brew install --cask betterleaks/tap/betterleaks
pip install betterleaks-cli
mise use betterleaks@latest

# Containers
docker pull ghcr.io/betterleaks/betterleaks:v2

# Go
go install github.com/betterleaks/betterleaks/v2@latest

# Source
git clone https://github.com/betterleaks/betterleaks
cd betterleaks
make build
```

## İlk çalıştırma

README'nin örnekleri:

```bash
# Scan the filesystem
betterleaks fs /path/to/target

# Validate and analyze identity and permissions
betterleaks fs /path/to/target -a

# Scan a git repo
betterleaks git /path/to/repo

# Scan a container image for secrets
betterleaks container registry.example.com/team/api:1.2.3

# Redact credentials in logs
tail -f app.log | betterleaks redact --line-buffered
```

Tek bir anahtarı doğrulamak (`betterleaks analyze --rule <kural>`) ya da iptal ettirmek (`betterleaks revoke --rule <kural>`) için anahtar komuta standart girdiden verilir; README'nin örneği GitHub ve Buildkite belirteçleri. Bunları yalnız kendi anahtarlarında kullan.

İlk denemede kendi projenin klasörünü ya da git deposunu tara; çıkan her bulgu ya bir test değeri ya da hemen değiştirmen gereken gerçek bir anahtardır.

## Sık takılınan yerler

- Üretimde kullanıyorsan README, varsayılan yapılandırmayı doğrudan genişletmek yerine kendi yapılandırmanı tutmanı öneriyor: kural setin sürüm yükseltmelerinde sabit kalır, yeni kuralları gözden geçirip alırsın.
- v1'den v2'ye geçiş için README'deki belgeler bağlantısına bak.
- Örnek değerleri (`EXAMPLE`, `CHANGEME` gibi) ve görselleri, `node_modules`, `vendor` klasörlerini atlamak için `prefilter` ve `filter` kullanılır; örnek `config/betterleaks.toml` dosyasında.

## Bağlantılar

- Repo: https://github.com/betterleaks/betterleaks
- Site: https://betterleaks.com
- Varsayılan yapılandırma: https://github.com/betterleaks/betterleaks/blob/main/config/betterleaks.toml · yapılandırma belgesi: repodaki `docs/config.md`
- Sürümler: https://github.com/betterleaks/betterleaks/releases (son sürüm v2.0.3, 16 Aralık 2026)
- Issues: https://github.com/betterleaks/betterleaks/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51 bölümü](../bolumler/2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=BwmwCLxhRsc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
