---
repo: saadkamal/opensky
url: https://github.com/saadkamal/opensky
lisans: MIT
surum: v0.9.2 (2026-12-18)
readme_tarihi: 2026-12-18
dogrulama: denenmedi
bolum: trend-short/t2026-12-19-3
ozet: Bilgisayarını sesle ya da yazıyla yönettiğin; uygulama açan, düğme gösteren, tıklayan ve yazan açık kaynak masaüstü agent'ı.
---

# Opensky — kurulum ve ilk örnek

> **Bu belge, README'nin 18 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Opensky, macOS, Windows ve Linux için bir masaüstü agent'ı: ne yapacağını sesle ya da yazıyla söylersin; uygulama açar, düğmeleri gösterir, tıklar, kaydırır ve pencereler arasında yazı yazar. README'ye göre ChatGPT hesabınla, kendi API anahtarınla ya da her şey bilgisayarında kalacak şekilde (Ollama ve Whisper ile çevrimdışı) kullanılabilir. Bir şey gönderme, satın alma, silme, taşıma ya da kaydetme öncesinde ne yapacağını gösterip onay ister. README kendini OpenAI Skydive'ın açık kaynak alternatifi olarak tanıtıyor. Lisansı MIT.

## Gereksinimler

- macOS, Windows ya da Linux. README'ye göre Mac ve Windows indirmeleri imzalı, Mac uygulaması Apple tarafından onaylı.
- Bir yapay zekâ bağlantısı (kurulumda seçilir):
  - "Use ChatGPT": mevcut hesabınla oturum açarsın, istekler planından düşer.
  - "Keep it on this Mac" ya da "this PC": README'ye göre bir kerelik 1,9 GB indirmeden sonra ücretsiz ve söylediğin hiçbir şey bilgisayardan çıkmaz (Mac ve Windows).
  - "Use an API key": OpenAI, Google, OpenRouter, Vercel, DeepSeek ya da TrustedRouter anahtarı; ücreti o şirkete ödersin.
  - "Connect your own server": Ollama, LM Studio, vLLM, Azure OpenAI ya da OpenAI API'ı konuşan başka bir sunucunun adresi.
- Kaynaktan derlemek için Node.js 24 ve npm; Linux'ta önce README'nin bağladığı masaüstü araçları (docs/linux.md).

## Kurulum

README'deki "Download Opensky 0.9.2" bağlantısından (GitHub Releases) işletim sistemine uyan kurucuyu indir; SHA-256 özetleri de aynı yerde. README hazır kurucu için ayrıca komut vermiyor.

Kaynaktan derlemek için:

```sh
git clone https://github.com/saadkamal/opensky.git
cd opensky
node scripts/check-lockfile.js
npm ci --ignore-scripts
npm start
```

0.8.0 ya da daha eski bir sürümden geçiyorsan README'ye göre yapay zekâ seçimin, anahtarların ve ayarların korunur; uygulama ve kurulum değiştiği için Settings → More altından kurulumu yeniden çalıştırmak isteyebilirsin.

## İlk çalıştırma

1. Opensky'yi aç ve kurulumu izle: mikrofonunu dener, bir yapay zekâ seçmene yardım eder, bilgisayarın izin vermesi gerekenleri açar ve üç kısa istekle alıştırma yaptırır.
2. Ctrl + Space (Mac'te ⌃ Space) bas ya da menü çubuğundan veya tepsiden "Ask Opensky"yi seç. Dinlemeye başlar, konuşman yeter; yazarsan dinlemeyi bırakır. Kısayol başka bir uygulamadaysa Settings → Shortcut'tan yenisini ver.
3. README'nin önerdiği ilk deneme: "point to the Search button". Opensky etkin pencereye önce yerelde bakar ve uygun düğmeyi bulursa modele yeni ekran görüntüsü göndermeden gösterebilir.
4. Durdurmak için "Stop" de ya da düğmesine bas; genel kısayolların çalıştığı yerde görev sırasında Esc.
5. Mac, Windows ya da X11'de `show numbers` yazıp etkin penceredeki düğmeleri numaralandırabilir, sonra örneğin `click 2` ile seçip önizlemeyi onaylayabilirsin.

README'nin uyarısı: canlı konuşma, sen sessizken bile mikrofonunu ve ana ekranını seçtiğin şirketle paylaşır. Özel pencereleri kapat ve her işlemi izle.

## Sık takılınan yerler

- Her tıklamayı ve tuş vuruşunu tek tek onaylamak istersen Settings → Ask before.
- Oturum açınca hazır olsun istersen Settings → Open at login; README'ye göre bu mikrofonu ya da ekran paylaşımını açmaz. Tamamen kapatmak için menü çubuğu ya da tepsiden "Quit Opensky".
- Hyprland'de durdurmak için `opensky --stop`.
- Komutların ve yanıtların dili Settings → Voice → Language'dan ayrı ayarlanır; arayüz dilini değiştirmek komut dilini değiştirmez.
- Kaynaktan derlemede `npm run test:gemini` ve benzeri bazı testler README'ye göre API ücreti doğurabilir.

## Bağlantılar

- Repo: https://github.com/saadkamal/opensky
- Site: https://saadkamal.github.io/opensky/
- Sürümler: https://github.com/saadkamal/opensky/releases (son sürüm v0.9.2, 18 Aralık 2026)
- Güvenlik ve gizlilik (neyin bilgisayardan çıktığı): https://github.com/saadkamal/opensky/blob/main/SECURITY.md
- Komutlar: https://github.com/saadkamal/opensky/blob/main/docs/commands.md · Linux: https://github.com/saadkamal/opensky/blob/main/docs/linux.md
- Issues: https://github.com/saadkamal/opensky/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-19-3 videosu için hazırlandı: https://www.youtube.com/shorts/f9n_s2WSe5g. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
