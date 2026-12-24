---
repo: codeWithNitish01/OpenUltron
url: https://github.com/codeWithNitish01/OpenUltron
lisans: Apache-2.0
surum: ultron-v1.1.0 (2026-12-13)
readme_tarihi: 2026-12-23
dogrulama: denenmedi
bolum: trend-short/t2026-12-23-2
ozet: Windows ve Android için sesle konuşulan, istenirse fareyi ya da dokunmatik ekranı senin yerine kullanan açık kaynak yapay zekâ asistanı.
---

# OpenUltron — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenUltron, Windows ve Android için açık kaynak bir sesli asistan; Stanford'un OpenJarvis'i üzerine kurulu. "Ultron" diye seslenip soru sorarsın, sesle cevap verir. Pilot kipini açarsan Windows'ta kendi kırmızı imleciyle uygulamaları ve siteleri, telefonda dokunmatik ekranı senin yerine kullanır; riskli bir işten önce sorar. Uyandırma sözcüğü ve konuşmayı yazıya çevirme bilgisayarda internetsiz çalışır; sesini tanıyıp başka sesleri (televizyon gibi) yok sayar. README'ye göre abonelik ve hesap gerekmez; model için ücretsiz anahtarlar (NVIDIA, OpenRouter, Google) ya da tümüyle yerel modeller kullanılır. Lisansı Apache-2.0.

## Gereksinimler

- Masaüstü küre, Pilot ve bilgisayar denetimi için Windows 10/11 (sunucu, CLI ve HUD macOS ve Linux'ta da çalışır).
- Python 3.11 – 3.13 ve paket yöneticisi uv.
- Node.js 22.22+ (HUD arayüzü ve OmniRoute).
- Mikrofon.
- İsteğe bağlı: yerel modeller için Ollama; yerel hızlandırma eklentisi (`--group desktop-native`) için Rust.
- Telefonda: Android; telefonda model çalıştırmak (Gemma) için 6 GB ve üstü bellek önerilir.

## Kurulum

Bilgisayarda (Windows), README'nin hızlı başlangıcı:

```bash
git clone https://github.com/codeWithNitish01/OpenUltron.git
cd OpenUltron
uv sync --extra desktop --extra voice --extra ultron-desktop --extra browser
cd frontend && npx -y npm@11.19.0 install && cd ..
```

Rust kuruluysa tam kurulum (`--group desktop-native` olmadan da her şey çalışır, biraz daha yavaş):

```bash
git clone https://github.com/codeWithNitish01/OpenUltron.git
cd OpenUltron
uv sync --extra desktop --extra voice --extra ultron-desktop --extra browser --group desktop-native
cd frontend && npx -y npm@11.19.0 install && cd ..
```

Sonra build.nvidia.com'dan ücretsiz bir anahtar al (`nvapi-` ile başlar) ve README'nin 3. ve 4. adımlarına göre ücretsiz model yönlendiricisini ayarla. Anahtarı yer tutucuyla düşün: `<API_ANAHTARI>`.

Telefonda (Android): Releases sayfasındaki `Ultron-1.0.4-test-arm64.apk` dosyasını indirip kur. Test sürümü olduğu için Android, Play Store dışından geldiği uyarısını verir.

## İlk çalıştırma

Windows'ta `Start Ultron.cmd` dosyasına çift tıkla ya da:

```powershell
.venv\Scripts\pythonw.exe -m ultron.ultron_desktop --open
```

Her sistemde sunucu ve tarayıcıdaki HUD:

```bash
uv run ultron gui
```

Sonra http://localhost:5173/ultron adresini aç. README'nin ilk örnekleri: "Ultron, what's the weather?", ardından "Ultron, pilot mode. Open Calculator and add 12 and 30." Pilot bir istekte en çok 8 ekrana bakar; uzun işte durup sorar, "keep going" dersen sürer. Durdurmak için iki kez Esc'e bas ya da fareyi oynat.

Telefonda: nasıl düşüneceğini seç (Link my PC, AI key ya da On this phone), küreye dokunup konuş. Pilot için artı işaretine dokunup Android'in Accessibility ayarlarında Ultron Pilot'a izin ver; 5 dakika sessiz kalınca ve telefon kilitlenince kendini kapatır.

## Sık takılınan yerler

- Aynı anda tek dinleyici çalışır: HUD'un mikrofonu açıkken yüzen küre kendini duraklatır; HUD mikrofonunu kapatınca küre yaklaşık 8 saniyede geri gelir.
- Pilot'un ne kadar ilerleyeceği uygulamaya ve kullandığın modele bağlı (README).
- Android sürümü (1.0.4) test sürümü.

## Bağlantılar

- Repo: https://github.com/codeWithNitish01/OpenUltron
- Ayrıntılı kurulum listesi: https://github.com/codeWithNitish01/OpenUltron/blob/main/docs/getting-started/voice-assistant.md
- Android: https://github.com/codeWithNitish01/OpenUltron/blob/main/android/README.md
- Sürümler: https://github.com/codeWithNitish01/OpenUltron/releases (son sürüm ultron-v1.1.0, 13 Aralık 2026)
- Issues: https://github.com/codeWithNitish01/OpenUltron/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-23-2 videosu için hazırlandı: https://www.youtube.com/shorts/ovBQRM129fo. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
