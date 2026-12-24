---
repo: 1jehuang/jcode
url: https://github.com/1jehuang/jcode
lisans: MIT
surum: v1.11.7 (2026-12-19)
readme_tarihi: 2026-12-20
dogrulama: denenmedi
bolum: 2026-W52-2
ozet: Rust ile yazılmış, çok sayıda agent'ı tek bir arka plan süreciyle az bellekle paralel çalıştıran terminal tabanlı coding agent harness'ı.
---

# jcode — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

jcode, terminalde çalışan ve Rust ile yazılmış bir coding agent harness'ı. Ana fikri çok sayıda agent'ı aynı anda, paylaşılan tek bir arka plan süreciyle çalıştırmak. README'deki 20 Aralık ölçümüne göre on başsız oturum toplam 62,02 MiB bellek kullanmış; 21 Ekim'deki karşılaştırmada her ek oturum yaklaşık 3,3 MB tutmuş. "Swarm" özelliğinde aynı repoda iki ya da daha çok agent birlikte çalışıyor: bir agent'ın okuduğu dosyayı başkası değiştirirse sunucu ona haber veriyor; agent'lar kendi yardımcı agent'larını da açabiliyor. Claude OAuth ve OpenAI Codex OAuth dahil birçok model sağlayıcısını destekliyor. Video dosyası verip ekranda ne değiştiğini sorabiliyorsun. "Self dev" kipinde agent kendi kaynak kodunu düzenleyip derleyebiliyor. Lisansı MIT.

## Gereksinimler

- macOS, Linux ya da Windows (Windows'ta PowerShell; Git Bash değil). Kurulum betiği x64 ya da ARM64'ü kendisi seçer.
- Bir model sağlayıcısı hesabı: README Claude OAuth ve OpenAI Codex OAuth'u anıyor; tam liste jcode.sh/docs#providers.

## Kurulum

macOS ve Linux:

```bash
# macOS & Linux
curl -fsSL https://jcode.sh/install | bash
```

Windows'ta PowerShell:

```powershell
irm https://jcode.sh/install.ps1 | iex
jcode
```

Ön sürüm kanalına geçmek için (Linux x86_64):

```bash
curl -fsSL https://jcode.sh/install | bash -s -- --prerelease
```

Yeni bir sürümdeysen `jcode update --prerelease` ya da jcode içinde `/update prerelease`; kararlı sürüme dönmek için `jcode update --stable` ya da `/update stable`.

## İlk çalıştırma

1. Terminalde proje klasörüne gir ve `jcode` yaz.
2. Bir model sağlayıcısıyla oturum aç (sağlayıcı listesi: jcode.sh/docs#providers).
3. Video ile deneme (README'nin örneği):

```bash
jcode run --video clip.mp4 'What changes on screen?'
```

README'ye göre OpenAI API anahtarıyla GPT-6.3 Astra kare ve ses isteyebiliyor; ChatGPT/Codex oturumuyla yalnız zaman damgalı kareler geliyor, ses gelmiyor.

README adım adım bir "ilk görev" örneği vermiyor; oturum açma ayrıntıları sağlayıcı belgesinde.

## Sık takılınan yerler

- Windows'ta kurulumdan sonra `jcode` bulunamazsa docs/WINDOWS.md belgesine bak (README).
- Açık kayıt sayısı yüksek (23 Aralık 2026'da 1.250); sorun yaşarsan önce issues sayfasında ara.

## Bağlantılar

- Repo: https://github.com/1jehuang/jcode
- Site ve belgeler: https://jcode.sh · https://jcode.sh/docs#providers
- Windows kurulumu: https://github.com/1jehuang/jcode/blob/master/docs/WINDOWS.md
- Sürümler: https://github.com/1jehuang/jcode/releases (son sürüm v1.11.7, 19 Aralık 2026)
- Issues: https://github.com/1jehuang/jcode/issues · Discord: https://discord.gg/nBe9vGyK9a
- Video: Haftanın Popüler Repoları, 21–23 Aralık 2026 bölümü (listenin 5. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-2 bölümü](../bolumler/2026-W52-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=LA3G4YNf04A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
