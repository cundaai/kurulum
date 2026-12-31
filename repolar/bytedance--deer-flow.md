---
repo: bytedance/deer-flow
url: https://github.com/bytedance/deer-flow
lisans: MIT
surum: v2.2.0 (2026-11-04)
readme_tarihi: 2026-12-24
dogrulama: denenmedi
bolum: 2026-W53-2
ozet: Araştırma, kod yazma ve içerik üretme gibi dakikalar ya da saatler süren işleri alt agent'lara bölüp yürüten açık kaynak agent harness'ı.
---

# DeerFlow — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Donanım önerileri ve Docker koşulu reponun docs/guide/deployment.md belgesinden (30 Aralık 2026'da okundu).

## Ne işe yarar

DeerFlow, ByteDance'in açık kaynak agent harness'ı. Uzun bir işi alt agent'lara bölüyor; sandbox, bellek, araçlar ve skill'lerle araştırma yapıyor, kod yazıyor, içerik üretiyor. Tarayıcıdan kullanılıyor; Slack, Telegram ve Discord gibi kanallardan da bağlanabiliyor. OpenAI uyumlu API sunan modellerle çalışıyor. 2.0 sıfırdan yazıldı; ilk Deep Research framework'ü `1.x` branch'inde sürüyor. Lisansı MIT.

## Gereksinimler

- git, `make` ve bir dil modelinin API anahtarı.
- Önerilen yol Docker: Docker Compose v2.24 ya da üstü.
- Docker'sız yerel çalıştırma için Node.js 22+, pnpm, uv ve nginx (`make check` bunları denetler).
- Yerel deneme için en az 4 sanal işlemci, 8 GB bellek ve 20 GB boş SSD; önerilen 8 sanal işlemci ve 16 GB bellek.

## Kurulum

```bash
git clone https://github.com/bytedance/deer-flow.git
cd deer-flow
make setup          # interactive wizard: writes config.yaml and .env (about 2 minutes)
```

`make setup` soru sorarak ilerler, `config.yaml` ve `.env` dosyalarını yazar. Sonra Docker ile başlat (önerilen):

```bash
# Docker
make docker-init    # pull the sandbox image (once, or when the image updates)
make docker-start   # start services
```

Ya da Docker'sız, yerel geliştirme kipinde:

```bash
# Local development
make check          # verifies Node.js 22+, pnpm, uv, nginx
make install
make dev
```

Bir coding agent kullanıyorsan kurulumu ona da bırakabilirsin. README'nin verdiği cümle:

```text
Help me clone DeerFlow if needed, then bootstrap it for local development by following https://raw.githubusercontent.com/bytedance/deer-flow/main/Install.md
```

## İlk çalıştırma

1. Model anahtarını girdikten sonra `make doctor` çalıştır; eksik ya da yer tutucu kalmış anahtarları bildirir.
2. Tarayıcıda http://localhost:2026 adresini aç.
3. İlk iş olarak küçük bir araştırma görevi yaz, adımları izle.

README adım adım bir "ilk görev" örneği vermiyor; ayrıntılar docs/guide altındaki belgelerde.

## Sık takılınan yerler

- DeerFlow komut çalıştırıp dosya okuyup yazabiliyor ve araç onayı varsayılan olarak kapalı. README, güvenilir yerel ortam için tasarlandığını söylüyor; ağa açmadan önce güvenlik belgesini oku.
- 2 sanal işlemci ve 4 GB bellek genellikle yetmiyor (deployment belgesi).
- Uzun bağlamlı, akıl yürütebilen ve araç kullanımı güçlü modellerle daha iyi sonuç veriyor (README).

## Bağlantılar

- Repo: https://github.com/bytedance/deer-flow
- Site: https://deerflow.tech
- Ayarlar: https://github.com/bytedance/deer-flow/blob/main/docs/guide/configuration.md
- Çalıştırma ve donanım: https://github.com/bytedance/deer-flow/blob/main/docs/guide/deployment.md
- Güvenlik: https://github.com/bytedance/deer-flow/blob/main/docs/guide/security.md

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-2 bölümü](../bolumler/2026-W53-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Yn4V899kyTY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
