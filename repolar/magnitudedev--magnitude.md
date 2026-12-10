---
repo: magnitudedev/magnitude
url: https://github.com/magnitudedev/magnitude
lisans: Apache-2.0
surum: "@magnitudedev/cli@0.3.21 (2026-12-09)"
readme_tarihi: 2026-12-01
dogrulama: denenmedi
bolum: 2026-W50-2
ozet: Büyük açık modelleri GPU, RAM ve SSD'ye bölerek sıradan Mac ve PC'lerde yerelde çalıştıran, agent'lara tek tıkla bağlanan açık kaynak inference motoru.
---

# Magnitude — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Magnitude, açık modelleri kendi bilgisayarında çalıştıran bir inference motorudur. Modeli GPU belleği, sistem RAM'i ve NVMe SSD arasında katmanlara böler: en çok kullanılan "expert"ler GPU'da, sonrakiler RAM'de, kalanı SSD'de durur; her token'da sıradaki expert'leri önceden tahmin edip yukarı taşır. README'ye göre bu sayede belleğe sığmayan büyük MoE modelleri de sıradan Mac ve PC'lerde çalışır. Kernel'leri modeli indirdiğin anda kendi çipine göre ayarlar, makineni tanıyıp hangi modellerin uygun olduğunu önerir. Apple Silicon, NVIDIA, AMD, Intel ya da yalnız CPU ile çalışır. Pi, OpenCode, Hermes, OpenClaw, Codex, Claude Code, Oh My Pi ve Cline'a tek tıkla bağlanır; başka araçlar OpenAI uyumlu API üzerinden kullanır. Ücretsizdir: token ücreti, API anahtarı yok, model indirildikten sonra internet gerekmez. Lisansı Apache-2.0.

## Gereksinimler

- macOS, Linux ya da Windows; masaüstü uygulaması, yalnız komut satırı (headless CLI) ya da Docker olarak.
- Apple Silicon, NVIDIA, AMD ya da Intel GPU; GPU yoksa yalnız CPU da olur.
- README: GPU belleği en azından modelin etkin expert'lerini taşıyabilmeli; VRAM ve RAM'e ne kadar çok expert sığarsa o kadar hızlı çalışır, hızlı bir NVMe SSD (ör. PCIe 5.0) diske taşan kısmı hızlandırır.
- Modeller: desteklenen ailelerden Hugging Face'teki GGUF modeller (fine-tune ve başkalarının quant'ları dahil). Liste: https://magnitude.dev/models

## Kurulum

Masaüstü uygulaması için README'deki indirme bağlantıları (hepsi https://magnitude.dev/download sayfasında da var):

- macOS: Apple silicon ya da Intel (`.dmg`)
- Windows: x64 (`.exe`)
- Linux x64: `.deb`, `.rpm`, `.pkg.tar.zst`
- Linux ARM64: `.deb`, `.rpm`

Sunucu kuruyorsan yalnız CLI (README'deki komutlar):

```sh
curl -fsSL https://magnitude.dev/install.sh | sh     # macOS / Linux
irm https://magnitude.dev/install.ps1 | iex          # Windows PowerShell
```

Ayrıntılar: CLI only belgesi (https://docs.magnitude.dev/installation/cli-only). Docker ile kurulum README'de anlatılmıyor; Docker belgesine yönlendiriyor: https://docs.magnitude.dev/installation/docker

## İlk çalıştırma

README adım adım bir ilk çalıştırma vermiyor. Anlattığı akış şu:

1. Uygulamayı aç; Magnitude makineni tanır (profil çıkarır) ve indirmeden önce sana en uygun modelleri önerir.
2. Bir model indir; Magnitude kernel'leri o anda kendi çipine göre ayarlar ve modeli en uygun speculative decoding "drafter"ıyla eşler. Ayar ya da bayrak gerekmez ("no flags or manual tuning").
3. Kullandığın agent'ı tek tıkla bağla (Pi, OpenCode, Hermes, OpenClaw, Codex, Claude Code, Oh My Pi, Cline). Listede olmayan araçlar OpenAI uyumlu API ile bağlanır.

CLI komutları ve API adresi README'de yok; bunlar için belgeler: https://docs.magnitude.dev

## Sık takılınan yerler

- "SSD'm yıpranır mı?" README: hayır; SSD'den model ağırlığı okumak yalnız okumadır, flash yıpranması yaratmaz. İşletim sisteminin swap'ı yerine doğrudan önbelleksiz okuma kullanır, boşta kalan oturumlarda KV belleğini küçültür.
- Model listede çıkmıyorsa: yalnız desteklenen ailelerdeki GGUF modeller çalışır (https://magnitude.dev/models).

## Bağlantılar

- Repo: https://github.com/magnitudedev/magnitude
- Site ve indirme: https://magnitude.dev · https://magnitude.dev/download
- Belgeler: https://docs.magnitude.dev (CLI only: https://docs.magnitude.dev/installation/cli-only · Docker: https://docs.magnitude.dev/installation/docker)
- Modeller: https://magnitude.dev/models · Ölçümler: https://magnitude.dev/benchmarks
- Sürümler: https://github.com/magnitudedev/magnitude/releases (son sürüm @magnitudedev/cli@0.3.21, 9 Aralık 2026)
- Issues: https://github.com/magnitudedev/magnitude/issues · Discord: https://discord.gg/EHt48pPWdC
- Video: Haftanın Popüler Repoları, 7–9 Aralık 2026 Çarşamba bölümü (listenin 1. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-2 bölümü](../bolumler/2026-W50-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=67TdTcGYh8s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
