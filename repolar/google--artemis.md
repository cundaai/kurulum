---
repo: google/artemis
url: https://github.com/google/artemis
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-09-29
dogrulama: denenmedi
bolum: 2026-W50-3
ozet: Yapay zekânın gerçek bir Android telefonu düz cümleyle verilen komutla kullanmasını sağlayan Google aracı.
---

# ARTEMIS — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Eylül 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

ARTEMIS, düz cümleyle verdiğin işi gerçek bir Android telefonda ya da emülatörde yapar: uygulama açar, dokunur, yazar, uygulamalar arasında geçer. Test ekipleri için tasarlanmış; ekran görüntüsü ve Logcat kaydı toplar, sonuç raporu çıkarır. MCP ile Antigravity, Claude Code, Codex ve Windsurf'e bağlanır. Hızlı Flash ve daha dikkatli Pro kipleri var. Lisansı Apache-2.0.

## Gereksinimler

- USB Debugging açık bir Android telefon ya da bir emülatör.
- macOS, Linux ya da Windows; Python 3.12 ya da üstü. Başlatma script'i ADB, scrcpy, FFmpeg ve Python bağımlılıklarını kendisi kurar.
- Bir görüntü anlayan yapay zekâ modeli (README Gemini, Claude, GPT ve Qwen-VL adlarını sayıyor). README anahtarın nereye yazılacağını hızlı başlangıçta anlatmıyor; ilk kurulum için `uv run artemis init` komutunu veriyor.

## Kurulum

macOS ve Linux:

```bash
# 1. Clone repo & navigate to directory
git clone https://github.com/google/artemis.git && cd artemis

# 2. One-click launch
./start.sh
```

Windows PowerShell:

```powershell
# 1. Clone repo & navigate to directory
git clone https://github.com/google/artemis.git
cd artemis

# 2. One-click launch
.\start.bat
```

Script sistem araçlarını kurar; agent'larına MCP ayarı ve kural dosyası eklemeden önce sorar.

## İlk çalıştırma

Script tarayıcıda `http://localhost:8000` adresini açar: cihaz bağlama sihirbazı, canlı ekran ve deneme alanı buradadır. Terminalden README'nin örneği:

```bash
uv run artemis run "Open Settings, find Battery and tell me current level" --profile flash
```

Agent'ına sonradan bağlamak için:

```bash
uv run artemis mcp --install all
```

## Sık takılınan yerler

- İlk görevde telefona "Artemis Accessibility Helper" adlı bir erişilebilirlik hizmeti kurulur. README'ye göre yalnız telefonun içinde dinler, dışarı veri göndermez. Kaldırmak için: `uv run artemis helper uninstall`.
- Windows'ta `start.bat` bulunamıyorsa PowerShell'de başına `.\` koy.
- Günlük telefonun yerine test telefonu ya da emülatör kullan; agent ekrandaki her şeyi görür (bu belgenin notu).

## Bağlantılar

- Repo: https://github.com/google/artemis
- MCP belgesi: https://github.com/google/artemis/blob/main/mcp_server/README.md
- Issues: https://github.com/google/artemis/issues
- Video: Haftanın Popüler Repoları, 9–11 Aralık 2026 Cuma bölümü (listenin 8. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-3 bölümü](../bolumler/2026-W50-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=m2JY2KerDI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
