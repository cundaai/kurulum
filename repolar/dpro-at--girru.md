---
repo: Dpro-at/Girru
url: https://github.com/Dpro-at/Girru
lisans: MIT
surum: v1.7.0 (2026-12-21)
readme_tarihi: 2026-12-27
dogrulama: denenmedi
bolum: trend-short/t2026-12-27-4
ozet: Yapay zekâ agent'larını roller ve hafızayla tek ekipte çalıştıran açık kaynak masaüstü uygulaması.
---

# Girru — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Girru, birden çok yapay zekâ agent'ını, projeyi, aracı ve bağlı bilgisayarı tek yerde toplayan bir masaüstü uygulamasıdır. Her agent'ın kendi rolü, kişiliği, sesi ve hafızası olur. Store'daki hazır kurulumlar (Clinic, Marketing Agency, Tech Support) bir ekibi uygulamaları ve yinelenen görevleriyle birlikte ekler. Claude, ChatGPT, Gemini ya da yerel modellerle çalışır; veri, hafıza ve yedekler kendi bilgisayarında durur. Lisansı MIT. Eski adı Agent Player.

## Gereksinimler

- macOS, Windows ya da Linux. iPhone uygulaması App Store'da; Android "yakında" diye yazıyor.
- Bir yapay zekâ kaynağı: Claude Code, Codex ya da Google Antigravity ile desteklenen abonelik girişi ya da Ollama, LM Studio gibi yerel bir sunucu.
- Abonelikle cevap alma şimdilik macOS ve Linux'ta çalışıyor; Windows desteği planlanıyor (README).

## Kurulum

README terminal komutu vermiyor; uygulama hazır dosyayla kurulur:

1. https://girru.dev adresinden ya da Releases sayfasından işletim sistemine uygun dosyayı indir. v1.7.0 sürüm notuna göre: Apple silicon için `mac-arm64`, Intel Mac için `mac-x64`, Windows için `win-x64`, Linux için `linux-x64`.
2. İndirdiğin dosyanın SHA-256 değerini aynı sayfadaki `SHA256SUMS` dosyasıyla karşılaştır.
3. Dosyayı açıp uygulamayı kur. Mac sürümü Apple tarafından onaylı (notarized); Windows kurulum dosyası imzasız.

## İlk çalıştırma

Hazır bir ekip eklemek için (README):

1. Workspace sahibi olarak **Store → Setups** bölümünü aç ve bir ekip seç. Agent'larını, uygulamalarını, izinlerini ve zamanlanmış işlerini gözden geçir.
2. Şirket adını ve ne sunduğunu yaz. Araçlarını henüz bağlamadıysan görevleri duraklatılmış bırak.
3. **Add Setup** düğmesine bas. Girru ekibi, eksik uygulamaları ve yinelenen görevleri ekler.

Rolleri **Agents**, zamanlamayı **Board** bölümünden değiştirirsin.

## Sık takılınan yerler

- README'nin bağlantı verdiği `docs/INSTALLATION.md` eski adı (Agent Player) ve 1.3.0 sürümünü anlatıyor; dosya adları güncel sürümle uyuşmuyor. İndirme için sürüm notlarını izle.
- Bulut modelleri, mesajlaşma sağlayıcıları ve bağlı hizmetler kendilerine gönderilen veriyi alır; yalnız yerel modeller işi kendi donanımında yapar.
- Agent Connect 33 mesajlaşma ve webhook bağlantısı içeriyor; README çoğunun gerçek hesaplarla henüz denenmediğini söylüyor.
- Güncellemeden önce yedek al ve kurtarma anahtarını sakla (v1.7.0 sürüm notu).

## Bağlantılar

- Repo: https://github.com/Dpro-at/Girru
- Site ve indirme: https://girru.dev
- Store: https://github.com/Dpro-at/girru-store
- Sürümler: https://github.com/Dpro-at/Girru/releases
- Issues: https://github.com/Dpro-at/Girru/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-27-4 videosu için hazırlandı: https://www.youtube.com/shorts/IPPk4cP9NJ4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
