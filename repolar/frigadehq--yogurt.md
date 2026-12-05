---
repo: FrigadeHQ/yogurt
url: https://github.com/FrigadeHQ/yogurt
lisans: MIT
surum: v0.3.109 (2026-12-04)
readme_tarihi: 2026-12-04
dogrulama: denenmedi
bolum: trend-short/t2026-12-05-1
ozet: Toplantıya bot sokmadan sesi bilgisayarında kaydedip yazıya döken, özetleyen ve toplantılar arasında soru cevaplayan açık kaynak masaüstü uygulaması.
---

# yogurt — kurulum ve ilk örnek

> **Bu belge, README'nin 4 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Yogurt, mikrofonunu ve bilgisayarında çalan görüşme sesini kaydeder; yazıya dökme ve özetleme işini Mac, Windows ya da Linux bilgisayarının kendisinde yapar. Görüşmeye bot katılmaz. README'ye göre Zoom, Teams ve Meet'te konuşanları adlandırır, toplantılar arasında kaynak göstererek soruları cevaplar, notları ve dökümleri Markdown olarak dışa aktarır. 99 dilden birini seçebilir ya da Auto ile konuşmanın dilini izletebilirsin. İsteğe bağlı yerel bir MCP sunucusu açılınca bilgisayarındaki asistan uygulamaları notlarını okuyabilir (varsayılan kapalı). Hesap gerekmez; internete yalnız model indirmek, güncelleme denetlemek ve (eklediysen) takvim bağlantısını okumak için çıkar. README kendini Granola, Otter ve Fireflies'a ücretsiz, açık kaynak bir seçenek olarak tanıtıyor. Lisansı MIT.

## Gereksinimler

README'nin SSS bölümüne göre:

- Apple silicon işlemcili, macOS 14.4 ya da daha yeni bir Mac; ya da Windows 10 (sürüm 2004) veya daha yeni 64 bit bir PC; ya da Ubuntu 22.04 veya daha yeni 64 bit bir Linux bilgisayar.
- En az 8 GB bellek. 16 GB ve üstünde genellikle daha büyük, daha iyi not yazan bir model seçilir.
- İlk kurulumda modelleri indirmek için internet; indirilen boyut bilgisayara göre değişir.
- Windows ve Linux'ta takvim, özel bir takvim bağlantısıyla eklenir; Mac'te Ayarlar'dan takvim erişimi verilir.

## Kurulum

README'deki indirme bağlantıları (son sürüm):

- Mac: https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-mac-arm64.dmg
- Windows: https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-windows-x64-setup.exe
- Linux: https://github.com/FrigadeHQ/yogurt/releases/latest/download/Yogurt-linux-x86_64-setup.AppImage

Mac'te Homebrew ile:

```sh
brew install --cask frigadehq/yogurt/yogurt
```

Kaynaktan derlemek isteyenler için README, reponun `docs/building.md` belgesine yönlendiriyor (Development → Build and run locally).

## İlk çalıştırma

README adım adım bir ilk çalıştırma rehberi vermiyor; aşağıdaki akış README'nin "How it works" ve SSS bölümlerinden çıkarıldı.

1. Uygulamayı aç. Kurulum sırasında Yogurt bilgisayarını denetler ve çalıştırabileceği en iyi yazıya dökme ve not modellerini seçip indirir. Kayıt, kurulum bitince çalışır; notlar ve sorular not modeli inince çevrimdışı çalışır.
2. Bir görüşme başlat. Zoom, Teams ya da Meet görüşmesi algılanınca Yogurt kayıt önerir; kayıt yalnız sen seçince başlar. Görüşme dışı bir kayıt için New note ile başlatabilirsin. Görüşmedeki öbür kişilere kayıt yaptığını söyle (README'nin uyarısı).
3. Kayıt sırasında canlı döküm akar, istersen kendi notlarını eklersin. Görüşme bitince Yogurt varsayılan olarak kaydı durdurur ve özeti yazar.
4. Var olan bir kaydı nota çevirmek için Upload a file ile MP3, M4A ya da WAV dosyası ekle.
5. Ask ile tek toplantıya, bir klasöre ya da bütün toplantılara soru sor (README örneği: "what did we decide about pricing?"); cevaplar geldiği toplantıyı gösterir.
6. Türkçe görüşme için Settings → Recording & notes → Language altından Other language seç; Auto dili kendisi duyar, ya da 99 dilden birini sabitle. Varsayılan konuşma dili yalnız İngilizce.

## Sık takılınan yerler

- Yazıya dökmeye yetecek hızda olmayan bilgisayarda canlı döküm olmaz; Yogurt her toplantıyı bittikten hemen sonra yazıya döker (SSS).
- Parakeet'i kaldıramayan bilgisayarlar daha küçük bir Whisper modeli alır; bu model özellikle İngilizce dışında daha çok hata yapar. Adlar ve terimler için özel sözlük eklenebilir (SSS).
- Ses kaydı varsayılan olarak saklanır; sonraki toplantılar için Settings'ten kapatılabilir (SSS).
- Mac'te konuşan adlarını okumak için Erişilebilirlik (Accessibility) izni gerekir (SSS).
- MCP erişimi açıkken bilgisayarındaki kullanıcı hesabın altında çalışan her uygulama notları okuyabilir; uygulama başına ayrı token yok. Değişiklik yapma izni ayrı bir anahtardır (Let AI apps make changes) ve varsayılan kapalıdır. Asistan uygulaması okuduğunu kendi çevrimiçi modeline gönderebilir (SSS). Bağlamak için Settings → AI apps altında erişimi aç, yardımcı komutu kopyala ve asistan uygulamasına yerel MCP sunucusu olarak ekle.
- Toplantılar, kayıtlar, ayarlar ve modeller şu klasörlerde durur: Mac `~/Library/Application Support/Yogurt`, Windows `%APPDATA%\Yogurt`, Linux `~/.config/Yogurt` (ya da tanımlıysa `$XDG_CONFIG_HOME/Yogurt`).

## Bağlantılar

- Repo: https://github.com/FrigadeHQ/yogurt
- Site: https://yogurt.so
- Yardım belgeleri: https://github.com/FrigadeHQ/yogurt/blob/main/docs/README.md
- Kaynaktan derleme: https://github.com/FrigadeHQ/yogurt/blob/main/docs/building.md
- Sürümler: https://github.com/FrigadeHQ/yogurt/releases (son sürüm v0.3.109, 4 Aralık 2026)
- Issues: https://github.com/FrigadeHQ/yogurt/issues · Discord: https://yogurt.so/discord
- Video: Haftanın Popüler Repoları, 5 Aralık 2026 trend Short'u ("Granola'ya boşuna para ödeme: yogurt")

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-05-1 videosu için hazırlandı: https://www.youtube.com/shorts/vaLdM_7CYGs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
