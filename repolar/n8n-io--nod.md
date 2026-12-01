---
repo: n8n-io/nod
url: https://github.com/n8n-io/nod
lisans: Apache-2.0
surum: nod-v0.10.3 (2026-11-27)
readme_tarihi: 2026-11-23
dogrulama: denenmedi
bolum: 2026-W48
ozet: n8n ekibinin, kendi bilgisayarı ve tarayıcısı olan, faturaları kovalayıp toplantı notu hazırlayan ve iş yapmadan önce onay soran açık kaynak kişisel agent'ı.
---

# nod — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Nod, n8n'i yapan ekibin kişisel agent'ı. Kendi bilgisayarı ve tarayıcısı var; gerçek web sitelerinde fatura kovalar, toplantılara hazırlık notu çıkarır, deneme üyeliklerini iptal eder. README'deki örnekler: her sabah mesajlarını, takvimini ve müşterinin son haberlerini okuyup her toplantı için bir sayfalık özet yazar; fiyat listenden cevap taslağı hazırlar ve ancak sen "evet" deyince gönderir; bir sayfayı zamanlanmış olarak kontrol edip yalnız değişiklik olduğunda haber verir. Gmail, Calendar, Slack, Notion ve web üzerinde çalışır; ona uygulamadan, Telegram'dan ya da WhatsApp'tan yazarsın.

Senin makinende çalışır: dosyalar, hafıza ve kayıtlı girişler orada kalır. Modeli sen seçersin (OpenAI, Anthropic, Gemini, OpenRouter, Bedrock, Vertex AI, Azure ve 20'den fazla sağlayıcı, kendi sunucun ya da ChatGPT Plus/Pro girişi). Kurallarının kapsamadığı her adım için onay bekler; parolaları, kodları ve kartları modele göstermeden Vault girer. Her işlem ve maliyet Usage ekranında görünür. n8n gerekmez, ayrı bir uygulamadır. Ücretsizdir; model sağlayıcın seni doğrudan faturalar. Lisansı Apache-2.0.

## Gereksinimler

- Masaüstü uygulaması için macOS 14 ya da üstü (Apple silicon veya Intel); Windows 11 ve Linux x64 için önizleme sürümü var.
- Bir model: ChatGPT Plus ya da Pro aboneliği, veya bir AI sağlayıcısının API anahtarı (`<API_ANAHTARI>`).
- Kaynaktan çalıştırmak için macOS ya da Linux'ta Node.js 24.21 veya üstü, pnpm ve Docker (README'nin "Run from source" bölümü). Nod bir Node süreci ve birkaç Docker container'ı (Linux çalışma alanı, Chromium tarayıcı, PostgreSQL) olarak çalışır.
- README'ye göre kurulum yaklaşık on dakika sürer.

## Kurulum

Kolay yol masaüstü uygulaması: README'deki "Get Nod" bölümünden Releases sayfasındaki son sürümü indir (Mac için Apple silicon ve Intel `.dmg`, Windows için `nod-Setup-x64.exe`, Linux için install belgesinin Linux kısmı). Adım adım kurulum: https://nod.n8n.io/docs/get-started/install-desktop/

Kaynaktan çalıştırmak için (macOS ya da Linux, README'den olduğu gibi):

```sh
git clone https://github.com/n8n-io/nod.git
cd nod
corepack enable
pnpm start
```

Linux'ta Vault anahtarı ve erişim bağlantısı için README "Install from source" belgesine yönlendiriyor: https://nod.n8n.io/docs/get-started/install-from-source/ . Kendi sunucunda sürekli açık tutmak için: https://nod.n8n.io/docs/deploy/self-host/

## İlk çalıştırma

README'deki akış üç adım: uygulamayı kur, bir model ve uygulamalarını bağla, sonra bir şey iste.

1. Modeli bağla: ChatGPT Plus/Pro ile giriş yap ya da sağlayıcının API anahtarını gir (https://nod.n8n.io/docs/connect/models/).
2. Uygulamalarını bağla: Gmail, Calendar, Slack, Notion vb. (https://nod.n8n.io/docs/connect/apps/).
3. Uygulamada, Telegram'da ya da WhatsApp'ta bir iş iste; örneğin README'deki gibi yarınki toplantılar için özet hazırlamasını ya da bir sayfadaki fiyatı takip etmesini. Senin istemediğin bir adıma gelince onay ister.

README komut düzeyinde bir "ilk görev" örneği vermiyor; adımlar "Get Nod" bölümündeki sıralamadan ve belge bağlantılarından çıkarıldı.

## Sık takılınan yerler

- Dizüstü kapalıyken çalışmaz: zamanlanmış işler yalnız Nod'u çalıştıran bilgisayar açıkken yürür. Sürekli açık için Mac mini ya da kendi sunucun öneriliyor (README "Answers").
- Kullanım verisi paylaşımı yeni kullanıcılarda varsayılan olarak açık; kapatmak için **Settings → Privacy & data** altında **Share usage data** (README).
- Uygulama bağlantıları varsayılan olarak n8n'in barındırdığı bir bağlantı servisinden geçer (README).
- Nod bir araştırma önizlemesi ve hata yapabilir; güvenlik kontrolü bir modelin yargısıdır. README güçlü bir model seçmeyi öneriyor: 240 test kararında küçük bir modelin 8 güvensiz adımı geçirdiğini yazıyor.

## Bağlantılar

- Repo: https://github.com/n8n-io/nod
- Site ve belgeler: https://nod.n8n.io/ · https://nod.n8n.io/docs/
- Güven ve gizlilik: https://nod.n8n.io/docs/trust/ · https://nod.n8n.io/docs/trust/privacy/ · https://nod.n8n.io/docs/trust/security-model/
- Kendi bağlayıcını yazmak: https://nod.n8n.io/docs/contribute/apps/
- Sürümler: https://github.com/n8n-io/nod/releases (son sürüm nod-v0.10.3, 27 Kasım 2026)
- Issues: https://github.com/n8n-io/nod/issues · Tartışmalar: https://github.com/n8n-io/nod/discussions · Discord: https://discord.gg/n8n
- Video: Haftanın Popüler Repoları, 23–29 Kasım 2026 bölümü (listenin 1. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W48 bölümü](../bolumler/2026-W48.md) videosu için hazırlandı: https://www.youtube.com/watch?v=qD5hwLwbUyM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
