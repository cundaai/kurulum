---
repo: krillinai/OpenCreator
url: https://github.com/krillinai/OpenCreator
lisans: Apache-2.0
surum: v3.3.4 (2026-11-23)
readme_tarihi: 2026-12-07
dogrulama: denenmedi
bolum: trend-short/t2026-12-07-10
ozet: Codex CLI üzerine kurulu, video çevirisi ve dublaj, video indirme, görsel, video ve ses üretimini tek yerel çalışma alanında toplayan açık kaynak içerik üretici uygulaması (eski adı KrillinAI).
---

# OpenCreator — kurulum ve ilk örnek

> **Bu belge, README'nin 7 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenCreator (eski adıyla KrillinAI), içerik üreticileri için açık kaynak bir AI çalışma alanı. Kendi agent döngüsünü yazmak yerine Codex CLI'ı çalıştırma motoru olarak kullanır; çevresine yerel bir Runtime, görsel bir çalışma alanı ve masaüstü uygulaması ekler. README'ye göre iki yolla çalışılır:

- İçerik çalışma alanı: video çevirisi (123 kaynak dil, altyazı hizalama, dublaj, dikey video), 10 platformdan video indirme (YouTube, X, TikTok, Instagram, Reddit…), görsel ve video üretimi, metinden sese seslendirme, kısa video senaryosu ve çöp adam animasyonu. Altyazı düzenleyicisi orijinal ve çeviri metni yan yana, ses dalgası ve zaman çizelgesiyle gösterir.
- Agent sohbeti: doğal dille iş verirsin; sohbetler projeye göre düzenlenir, Run'lar arka planda sürer; onaylar, dosyalar, Skills, MCP, zamanlanmış işler ve hafıza tek yerden yönetilir.

Her düzeltme yeni bir sürüm üretir, eski sonuçlar kaybolmaz. Veriler ve günlükler varsayılan olarak bilgisayarında kalır. Lisansı Apache-2.0.

## Gereksinimler

Masaüstü uygulaması için:

- macOS (Apple Silicon ya da Intel) veya Windows x64. Node.js ya da pnpm gerekmez; paket Codex CLI'ı içinde getirir.
- Gerçek model işleri için kullanılabilir bir ChatGPT oturumu ya da API anahtarı (başka bir model sağlayıcısı da ilk açılışta ayarlanabilir).

Web sürümünü kaynaktan çalıştırmak için (README "Run Web from Source"):

- Node.js 22 ve üstü
- pnpm 9.15.0 (reponun `packageManager` alanında sabit)
- Terminalde çalışan bir Codex CLI ve gerçek model işleri için geçerli bir Codex CLI oturumu

Bazı video kaynakları platform çerezleri isteyebilir; erişim videoya ve bölgeye göre değişir (README).

## Kurulum

Masaüstü uygulaması: son sürüm sayfasından platformuna uygun kurulum dosyasını indir (macOS Apple Silicon, macOS Intel ya da Windows x64), kur ve aç: https://github.com/krillinai/OpenCreator/releases/latest

Web sürümü kaynaktan. Önce ortamı denetle:

```bash
node --version
pnpm --version
codex --version
```

Sonra repoyu klonla ve geliştirme sunucusunu başlat:

```bash
git clone https://github.com/krillinai/OpenCreator.git
cd OpenCreator
corepack enable
pnpm install
pnpm web:dev
```

Tarayıcıda `http://127.0.0.1:19861/` adresini aç. Geliştirme sunucusu yerel daemon'ı gerektiğinde kendisi başlatır ve geçici Runtime token'ını aynı kaynaktaki proxy ile ekler; bağlantı token'ını elle kopyalaman gerekmez.

## İlk çalıştırma

1. İlk açılışta (masaüstü ya da web) Runtime varsayılan bir proje hazırlar ve bilgisayarındaki Codex ayarlarını tarar.
2. Çalışan bir ChatGPT oturumu ya da API anahtarı bulursa **Use local Codex and continue** ile onayla. İstersen aynı adımda başka bir sağlayıcı seçip modelini, endpoint'ini ve `<API_ANAHTARI>` değerini gir.
3. Kurulum bitince yazı alanına (composer) isteğini yaz ve işi başlat. Sohbet akışı README'ye göre: proje seç ya da yeni sohbet aç, görevi yaz; izin düzeyini, Profile'ı, modeli ve reasoning effort'u seç. Run sürerken yeni görev sıraya alınabilir ya da iş kesilip hemen devam edilebilir; Timeline'da reasoning özetleri, tool call'lar, dosya değişiklikleri ve sonuç görünür.
4. Hazır araçlar için Dashboard'u aç (video çevirisi, video indirme, görsel/video üretimi, seslendirme…). Çeviri, ses ve görsel servislerinin anahtarları **Settings → AI Services** bölümünden girilir; Edge TTS gibi bazı sağlayıcılar anahtar istemez.

README tek bir "ilk görev" örneği vermiyor; adımlar Quick Start ve Core Workflows bölümlerinden çıkarıldı.

## Sık takılınan yerler

- OpenCreator varsayılan olarak etkin `$CODEX_HOME` klasörünü (`~/.codex`) kullanır; Skills ya da MCP ayarını değiştirmek bilgisayarındaki Codex'i de etkiler. README değiştirmeden önce etkisini doğrulamanı istiyor. Verileri ve Codex ortamını ayırmak için README'nin örneği:

```bash
OPENCREATOR_DATA_DIR=/path/to/opencreator-data \
CODEX_HOME=/path/to/codex-home \
pnpm web:dev
```

- Runtime verisi kaynaktan çalıştırmada reponun kökündeki `.runtime/` klasörüne yazılır; Codex oturumları ve ayarları `$CODEX_HOME` altında kalır ve ayrıca yedeklenmelidir.
- Geliştirme sunucusunun Gateway kipini değiştirirken (`pnpm dev:test` ↔ `pnpm dev:production`) önce çalışan sunucuyu durdur; iki kip ayrı yerel klasör ve ayrı hesap oturumu kullanır.
- Anahtarlar yerel Runtime'ın sistem kimlik deposunda saklanır; README bunları depoya commit'lememeni söylüyor.
- yt-dlp güncellemeleri kendiliğinden kurulmaz; **Settings → Third-party Components** bölümünden elle güncellenir, güncelleme başarısız olursa çalışan sürüm kalır.
- Hesap, abonelik ve kredi tarafı isteğe bağlı: oturum açma tarayıcıda open-creator.ai/device sayfasından cihaz onayıyla yapılır. Ayrıntılar ve sorun giderme için kullanıcı kılavuzuna bak.

## Bağlantılar

- Repo: https://github.com/krillinai/OpenCreator
- Site: https://www.open-creator.ai
- Kullanıcı kılavuzu ve sorun giderme: https://github.com/krillinai/OpenCreator/blob/master/docs/opencreator-user-guide-and-troubleshooting.md
- Sürümler: https://github.com/krillinai/OpenCreator/releases (son sürüm v3.3.4, 23 Kasım 2026)
- Issues: https://github.com/krillinai/OpenCreator/issues · Discord: https://discord.gg/wnzKcJntQ

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-07-10 videosu için hazırlandı: https://www.youtube.com/shorts/k4_nLSmnUQg. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
