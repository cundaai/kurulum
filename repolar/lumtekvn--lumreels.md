---
repo: lumtekvn/lumreels
url: https://github.com/lumtekvn/lumreels
lisans: MIT
surum: v0.5.0 (2026-12-13)
readme_tarihi: 2026-12-13
dogrulama: denenmedi
bolum: trend-short/t2026-12-14-2
ozet: Bir metni yüzlerce görsel stilden birinde, sahneleri yapay zekâya kodlatarak müzikli ve seslendirmeli 9:16 dikey MP4 videoya çeviren açık kaynak araç.
---

# LumReels — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

LumReels bir metni 1080×1920 boyutunda dikey videoya çevirir. Hazır stok görüntü ya da sürükle bırak şablon kullanmaz: yapay zekâ seçtiğin stilin yazılı tarifini okur ve içeriğin için yepyeni bir HTML/SVG/WebGL sahnesi kodlar, sonra müzik, ses efekti ve İngilizce ya da Vietnamca seslendirmeyle MP4 çıkarır. GitHub açıklamasına göre kendi çekimini düzenleme, otomatik b-roll ve uzun videodan kısa video çıkarma da var; AI agent'lar için MCP, CLI ve REST arayüzü sunar. Lisansı MIT.

## Gereksinimler

- Node 22+, ffmpeg ve Google Chrome (elle kurulumda). Windows kurulum dosyası eksik olanları `winget` ile kendisi kurar (Git dahil).
- Sahneleri yazacak bir yapay zekâ: bir Anthropic anahtarı ya da kurulu ve oturum açılmış Claude Code (`claude auth login`). İkisi de yoksa iş, dışarıdaki bir agent'ın sahneyi MCP/REST ile göndermesini bekler.
- İsteğe bağlı: OpenRouter, DeepSeek, Gemini, Ollama, LM Studio ya da OpenAI uyumlu başka bir endpoint.
- İsteğe bağlı seslendirme için Python paketleri (aşağıda).
- Web arayüzü şimdilik Vietnamca; API, CLI ve MCP araçları her dilde içerikle çalışır.

## Kurulum

Windows, tek dosya: son sürümden `LumReels-Setup.cmd` dosyasını indirip çift tıkla (https://github.com/lumtekvn/lumreels/releases/latest). Kurulum eksikleri `winget` ile kurar, LumReels'i `%LOCALAPPDATA%\LumReels\app` altına çeker, `npm install` çalıştırır, Masaüstü ve Başlat menüsüne kısayol ekler ve uygulamayı açar.

Ya da PowerShell'e tek komut:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/lumtekvn/lumreels/main/install/windows/install.ps1 | iex"
```

Elle kurulum (macOS, Linux ya da Windows'ta elle):

```bash
git clone https://github.com/lumtekvn/lumreels.git
cd lumreels
npm install      # copies three/gsap and 25 font families
npm start        # opens http://127.0.0.1:4400
```

İsteğe bağlı seslendirme:

```bash
pip install kokoro soundfile   # English voices, runs locally
pip install vieneu             # Vietnamese voices, runs locally
pip install edge-tts           # online fallback for both
```

## İlk çalıştırma

1. İlk açılışta **System check** ekranı açılır: Anthropic anahtarını yapıştır (*Paste your Anthropic key* → **Save and check**) ya da Claude Code'da oturum aç. Anahtar `~/.lumreels/credentials.json` dosyasında yalnız senin hesabının okuyabileceği biçimde saklanır. Ortam değişkeni kullanacaksan adı `ANTHROPIC_API_KEY` (değer olarak `<API_ANAHTARI>`).
2. Gerekenler tamamsa **Make your first video** kartı çıkar (şablon 009, dikey 9:16, 10 saniye, örnek metinle); tek tıkla üretir.
3. Kendi videon için: bir stil seç, içeriğini yaz, uzunluğu, müziği ve sesi seç, **Create video** düğmesine bas.

## Sık takılınan yerler

- Makinede `winget` yoksa Microsoft Store'dan **App Installer** kur ve kurulumu yeniden çalıştır. Kurulum günlüğü: `%LOCALAPPDATA%\LumReels\install.log`.
- Yalnız denetlemek, hiçbir şey kurmamak için: `LumReels-Setup.cmd -DryRun`.
- Anthropic anahtarı yanlış ya da iptal edilmişse (401/403) ve Claude Code varsa *Auto* iş Claude Code'a geçer; yoksa iş, nasıl düzeltileceğini söyleyen bir mesajla durur.
- Yalnız metin kabul eden modellerde (DeepSeek, çoğu yerel model) *Model accepts images* kutusunu kaldır.
- `npm start` her açılışta yeni sürüm arar; atlamak için `LUMREELS_SKIP_UPDATE=1`, kendiliğinden kabul için `LUMREELS_AUTO_UPDATE=1`.
- Kaldırma: `powershell -ExecutionPolicy Bypass -File "%LOCALAPPDATA%\LumReels\app\install\windows\uninstall.ps1"`. Üretilen videolar `~/.lumreels/backup-…` altına taşınır; anahtarlar `-Purge` eklemezsen kalır.

## Bağlantılar

- Repo: https://github.com/lumtekvn/lumreels
- Stil kütüphanesi (sesli izleme): https://reels.lumtek.net
- Sürümler: https://github.com/lumtekvn/lumreels/releases (son sürüm v0.5.0, 13 Aralık 2026)
- Issues: https://github.com/lumtekvn/lumreels/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-14-2 videosu için hazırlandı: https://www.youtube.com/shorts/JkL5IktG0yo. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
