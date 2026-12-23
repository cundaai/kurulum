---
repo: openhackai/OpenHack
url: https://github.com/openhackai/OpenHack
lisans: AGPL-3.0
surum: v2.1.1 (2026-12-18)
readme_tarihi: 2026-12-20
dogrulama: denenmedi
bolum: trend-short/t2026-12-22-3
ozet: Kaynak kodunu tarayan ve izinli olduğun web uygulamalarına pentest yapan, bilgisayarında çalışan yapay zekâ güvenlik tarayıcısı.
---

# OpenHack — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenHack, yerelde çalışan bir yapay zekâ güvenlik tarayıcısı. İki iş yapar: kaynak kod taramasında kod tabanının haritasını çıkarır, odaklı incelemeler dağıtır, her aday bulguyu sorgular ve kanıtı değerlendirir; onaylanan bulgu kendin çalıştırabileceğin bir proof of concept ile gelir. Pentest kipinde ise test etmeye **yetkili olduğun** çalışan bir web uygulamasını Docker sandbox'ı içinden dışarıdan dener, her bulguyu ayrı bir agent'a yeniden ürettirir ve proof of concept yazıp çalıştırır. Sonuçları tarayıcıdaki panelde ya da terminalde incelersin. Tarama geçmişi, bulgular ve ayarlar yerel çalışma alanında kalır; hesap gerekmez. Seçtiğin yapay zekâ sağlayıcısı her inceleme için gereken kod parçalarını ya da istekleri işler. Lisansı AGPL-3.0.

## Gereksinimler

- macOS ya da Linux (Windows indirmeleri imzalama hazır olana dek ertelendi). Linux arşivleri glibc sistemler içindir; Alpine/musl desteklenmiyor.
- Bir yapay zekâ sağlayıcısı: API anahtarı (OpenAI, Anthropic, Morph ya da OpenRouter, Together AI, Fireworks AI, Groq, DeepSeek, Mistral AI, xAI, Cerebras gibi barındırılan hizmetler) veya OpenAI uyumlu bir endpoint; Codex ya da Claude Code aboneliği kullanmak için o sağlayıcının resmî CLI'ı kurulu ve oturum açılmış olmalı.
- Pentest için Docker.
- Ayrı Bun, Node.js ya da Python kurulumu gerekmez (tek dosya içinde gelir).

## Kurulum

macOS ya da Linux'ta:

```sh
curl -fsSL https://install.openhack.com | sh
```

Kurulum betiği şu an v2.1.1'i seçer, işletim sistemini ve işlemciyi algılar, GitHub sürüm arşivini indirip SHA-256 özetini doğrular ve `openhack`'i `~/.local/bin` altına koyar; sudo istemez, shell profilini değiştirmez. Gerekirse dizini o anki terminalin PATH'ine ekle:

```sh
export PATH="$HOME/.local/bin:$PATH"
openhack
```

Sürüm ya da kurulum dizini seçmek için:

```sh
curl -fsSL https://install.openhack.com | sh -s -- --version 2.1.1 --install-dir "$HOME/.local/bin"
```

Elle kurmak istersen GitHub Releases sayfasından işletim sistemine ve işlemcine uyan arşivi (`darwin-arm64.tar.gz`, `darwin-x64.tar.gz`, `linux-arm64.tar.gz`, `linux-x64.tar.gz`) indir, aç ve `openhack`'i çalıştır.

## İlk çalıştırma

```sh
openhack
```

Panel **http://127.0.0.1:6969** adresinde açılır ve dört adımlık kurulum seni yönlendirir: sağlayıcıyı bağla (mevcut Codex ya da Claude Code oturumu, ya da `<API_ANAHTARI>`), modeli seç, taranacak proje klasörünü seç, taramayı başlat. Sonraki taramalar için **Run scan** sayfası kullanılır. Panel arka planda çalışmaya devam eder; `openhack` yeniden çalıştırılınca açılır. Tarayıcı açmadan başlatmak için `openhack --no-open`, başka port için `openhack --port 6970`.

## Sık takılınan yerler

- Pentest kipini yalnız test etme yetkin olan uygulamalarda kullan (README "authorized to test" diyor).
- OpenHack kurulumda ve her güncellemede tek bir anonim olay gönderir (sürüm, işletim sistemi, işlemci türü, rastgele kimlik). Kapatmak için Settings → Workspace, `openhack config set telemetry off`, ya da `OPENHACK_TELEMETRY=0` veya `DO_NOT_TRACK=1`.

## Bağlantılar

- Repo: https://github.com/openhackai/OpenHack
- Site ve karşılaştırmalar: https://openhack.com · https://openhack.com/benchmarks
- Sürümler: https://github.com/openhackai/OpenHack/releases (son sürüm v2.1.1, 18 Aralık 2026)
- Issues: https://github.com/openhackai/OpenHack/issues
- Video: Haftanın Popüler Repoları, 22 Aralık 2026 tek repoluk Short

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-22-3 videosu için hazırlandı: https://www.youtube.com/shorts/BOM3Bc8IewE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
