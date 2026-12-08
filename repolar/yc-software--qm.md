---
repo: yc-software/qm
url: https://github.com/yc-software/qm
lisans: MIT
surum: desktop-v0.1.13 (2026-12-05)
readme_tarihi: 2026-12-04
dogrulama: denenmedi
bolum: 2026-W49
ozet: Ekiplerin Slack'te ve webde birlikte kullandığı, kendi bulut hesabında kendi modelleriyle çalışan, her zaman açık çok kullanıcılı agent altyapısı.
---

# qm — kurulum ve ilk örnek

> **Bu belge, README'nin 4 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

QM, Y Combinator'ın yayımladığı, ekipler için tasarlanmış bir agent altyapısı (README: "a multiplayer agent harness for teams"). Çoğu agent kişisel asistan gibi tasarlanır; QM'de herkesin kendi yalıtılmış çalışma alanı var ve aynı agent'la Slack kanallarında, grup mesajlarında ve projelerde birlikte de çalışılır. Her kişinin ve her odanın kendi belleği, dosyaları, izinleri, zamanlanmış işleri, web uygulamaları ve kalıcı sandbox'ı olur.

README'ye göre agent'lar her zaman açık: her birinin kendi bilgisayarı ve belleği var, sen yokken zamanlanmış işler ve webhook'larla çalışmaya devam eder. QM senin kendi bulut hesabında, seçtiğin modellerle ve anahtarlarla çalışır; Pi agent döngüsü birçok sağlayıcının modelini çalıştırdığı için tek bir şirkete bağlı değildir. Örnek kullanımlar: iç notlarda, e-postada, belgelerde ve webde birlikte arama, iç web uygulamaları kurup yayımlama, bir repoda test çalıştırma, PR açma ve CI izleme, ortak bir kanalda proje takibi. Lisansı MIT.

## Gereksinimler

- Node.js ve npm (kurulum `npm exec` ve `npm install` ile).
- QM'nin çalışacağı kendi bulut hesabın: `qm init` sırasında AWS, Render ya da Fly.io seçilir. Barındırma ücreti bu hesaba yansır; README'ye göre kurulum, değişiklik yapmadan önce hesabı ve faturalandırmayı onaylatır.
- Postgres veritabanı (`DATABASE_URL`).
- Kullanacağın modelin sağlayıcısına ait API anahtarı (README: "your own models and keys"); yerel model için Ollama belgesi var (`docs/ollama.md`).
- Web'de oturum açma için varsayılan yol e-postayla tek kullanımlık bağlantı: yönetici adresi, doğrulanmış bir gönderici ve bir Resend anahtarı ya da SMTP bilgileri gerekir (`docs/getting-started.md`).
- İsteğe bağlı: Slack erişimi.
- Kurulumu yürütecek bir coding agent (README kurulumu agent'a yaptırmayı öneriyor).

Kendi sunucunu kurmak istemezsen README, QM'yi DigitalOcean, E2B, Render ya da Superserve üzerinde çalıştırmayı ve tamamen barındırılan bir seçenek olarak Agent 37'yi anıyor; bunlar üçüncü taraf hizmetler, koşulları kendi sayfalarında.

## Kurulum

README'nin önerdiği en kısa yol: kullandığın coding agent'a şunu yaz ve reponun deployment rehberini izlemesine izin ver:

```text
Let's deploy https://github.com/yc-software/qm
```

Elle kurulum: kuruluşuna ait boş, özel bir depoda (README ve `docs/getting-started.md`):

```bash
npm exec --yes --package=@yc-software/qm@latest -- \
  qm init . --org <org> --target <aws|render|fly>
npm install
```

- `<org>` kuruluşun için yerel bir ad (README bu yer tutucuyu "slug" diye yazıyor; kuruluş adından türetilir, dünyada tek olması gerekmez), `--target` barındırma sağlayıcısı. Sağlayıcıyı sonradan değiştirmek yeni, boş bir klasörde yeniden başlamak demek.
- Render için ek olarak `--repo <url> --branch <name>` verilir (Render'ın derleyeceği depo ve dal).
- Bu adım reponun kopyasını istemez; yayımlanmış paketten bir deployment klasörü üretir. `deployment.md` dosyasını ve `.codex/skills/deploy-qm/` skill'ini oluşturur.

## İlk çalıştırma

1. `qm init` ile üretilen `deploy-qm` skill'ini bir agent'a ver (`docs/getting-started.md`). README'ye göre skill sırasıyla altyapıyı, web oturum açmayı, bağlayıcı (connector) bilgilerini, isteğe bağlı Slack erişimini, yayına almayı ve canlı doğrulamayı yürütür; sonunda kullanım adreslerini verir.
2. Web oturum açma için yönetici e-posta adresini, doğrulanmış göndericiyi ve `<RESEND_ANAHTARI>` ya da SMTP bilgilerini ver; CLI gerisini kendisi bağlar. Dış bir kimlik sağlayıcı kullanacaksan `services` listesinden `"auth"`'u çıkar ve sağlayıcıya `<publicUrl>/auth/callback` adresini kaydet.
3. Web arayüzünde oturum aç ve agent'la kendi DM'inde konuşmaya başla; Slack eklendiyse aynı kimlik ve ayarlar Slack'te de geçerli.

QM'nin kendi kaynak kodunu değiştirip kendi derlemeni yayına alacaksan README'deki kaynak fork yolunu izle: kaynak kopyada `npm ci` ile bağımlılıkları kur, `deployment.md`'deki sağlayıcı kurulumunu bitir, sonra:

```bash
node cli/bin/qm.ts check --config <deployment-dir>/qm.config.jsonc
node cli/bin/qm.ts plan --config <deployment-dir>/qm.config.jsonc --build-from .
node cli/bin/qm.ts up --config <deployment-dir>/qm.config.jsonc --build-from .
node cli/bin/qm.ts check --config <deployment-dir>/qm.config.jsonc --live
```

## Sık takılınan yerler

- `--build-from` vermeden yayına alırsan yayımlanmış imajlar kullanılır; yalnız kaynağı değiştirmek çalışan sürümü değiştirmez (README).
- Özel fork'u `git push --mirror` ile başlatma: ilgisiz dalları ve etiketleri kopyalar, varsayılan dal seçimini belirsiz bırakır (README; doğru komutlar README'nin "Create a source fork" bölümünde).
- Gizli bilgileri (anahtar, parola) deployment klasörüne ya da fork'a commit'leme (README: "Never commit secrets").
- Kurulum deployment CI'ı kendiliğinden kurmaz ve repoda üretim ortamına yayın iş akışı yok; yayına alma senin hesabında senin komutunla olur (README).
- Güvenlik duruşunu bilerek seç: varsayılan "Auto" özel ağ erişimini engeller, "Strict" her araç çağrısında onay ister, "Dangerous" onay kapılarını kaldırır. Tehdit modeli ve bilinen sınırlar `SECURITY.md` dosyasında.

## Bağlantılar

- Repo: https://github.com/yc-software/qm
- Belgeler: https://labs.ycombinator.com/qm/ · ilk kurulum: https://github.com/yc-software/qm/blob/main/docs/getting-started.md · ayrıntılı yayına alma: `deployment.md` · `qm` CLI: `cli/README.md` · bütün ayarlar: `.env.example`
- npm paketi: https://www.npmjs.com/package/@yc-software/qm
- Sürümler: https://github.com/yc-software/qm/releases (son sürüm desktop-v0.1.13, 5 Aralık 2026)
- Issues: https://github.com/yc-software/qm/issues (güvenlik açıkları için `SECURITY.md`, herkese açık issue değil)
- Video: Haftanın Popüler Repoları, 30 Kasım – 6 Aralık 2026 bölümü (listenin 3. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49 bölümü](../bolumler/2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Y82whhqAo7k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
