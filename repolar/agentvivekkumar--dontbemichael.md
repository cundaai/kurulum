---
repo: agentvivekkumar/dontbemichael
url: https://github.com/agentvivekkumar/dontbemichael
lisans: MIT
surum: v0.5.6 (2026-12-09)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-10-2
ozet: Küçük işletmeler için her ekip üyesi bir Claude Code agent'ı olan, bilgisayarında çalışan yapay zekâ ofisi masaüstü uygulaması.
---

# dontbemichael — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Don't Be Michael, küçük bir işletme için yapay zekâ ekip üyelerinden oluşan bir ofisi bilgisayarında çalıştıran masaüstü uygulaması. Her ekip üyesi belirli bir rolü (finans, müşteri desteği, satış, pazarlama ve diğerleri), kendi klasörü ve kendi hafızası olan bir Claude Code agent'ı. Ofis müdürü Michael; sen yalnız onunla konuşursun, o da işi kimin işiyse ona verir ve yalnız senin kararın gereken konuları "Needs you" panosuna getirir. README'ye göre her şey senin bilgisayarında çalışır; mevcut Claude Code aboneliğinle ya da bir Anthropic API anahtarıyla kullanılır. Lisansı MIT.

## Gereksinimler

- Apple Silicon ya da Intel bir Mac, veya Windows 11 PC (x64). ARM işlemcili Windows PC'ler desteklenmiyor; Linux sürümü README'ye göre sonra gelecek.
- Claude planınla oturum açılmış Claude Code. README'ye göre Claude Max planı ofisi gün boyu çalışır tutar; küçük planlar gün içinde kullanım sınırına ulaşır ve ofis sınır sıfırlanana kadar ara verir (zamanlanmış işler yine zamanında gider ve gelen kutusunda bekler). Claude planı yoksa Anthropic hesabına faturalanan bir API anahtarı da çalışır.
- Önceden bir şey kurman gerekmez: kurulumun son adımı **Get Michael ready**, Claude Code'u kurar ve oturum açtırır.
- Kaynaktan derlemek için Node.js 20 ya da üstü, npm ve `node-pty` için C/C++ araçları (Mac'te `xcode-select --install`).
- Uygulama yalnız İngilizce.

## Kurulum

**Mac'te** (README'den):

1. [Son sürümden](https://github.com/agentvivekkumar/dontbemichael/releases/latest) `.dmg` dosyasını indir.
2. Aç ve **Don't Be Michael**'ı Applications klasörüne sürükle.
3. Applications'tan aç. İlk seferde macOS internetten indirilen uygulamayı açmak isteyip istemediğini sorar; **Open**'a tıkla. Uygulama Apple Developer ID ile imzalı ve Apple tarafından notarize edilmiş.

**Windows 11'de**:

1. Aynı sürüm sayfasından `-win-x64-setup.exe` ile biten dosyayı indir.
2. Aç. İlk seferde Windows **Windows protected your PC** der; **More info**, sonra **Run anyway**'e tıkla (README'ye göre bu sürüm henüz Microsoft sertifikasıyla imzalı değil).

**Kaynaktan derleme** (README'den olduğu gibi):

```bash
git clone https://github.com/agentvivekkumar/dontbemichael.git
cd dontbemichael
npm install        # also rebuilds node-pty for Electron
npm run dev        # the app with hot reload
```

Kurulum paketi üretmek için `npm run dist:mac` ya da `npm run dist:win`.

## İlk çalıştırma

1. Uygulamayı aç; kurulum sihirbazı işletmenin türünü ve ekibini seçtirir.
2. Sihirbazın son adımında **Get Michael ready** ile Claude Code'u kurup Claude hesabınla oturum aç (ya da API anahtarı kullan). Bu adımı atlarsan "Needs you" panosunda aynı adımı açan bir kart kalır.
3. Alttaki "Talk to Michael…" kutusuna ihtiyacını yaz; Michael işi ilgili ekip üyesine verir.
4. Kararın gereken işler sağdaki "Needs you" panosunda Approve / Decline düğmeleriyle bekler. Yeni ekip üyesi eklemek için **Hire**.

README adım adım bir örnek görev vermiyor; akış README'deki "Getting started" bölümünden ve ekran görüntülerinden çıkarıldı.

## Sık takılınan yerler

- Electron güncellemesinden sonra `node-pty` yüklenmiyorsa README `npm install`'ı yeniden çalıştırmayı söylüyor.
- Bu sürümde kurulum yalnız Claude Code sunuyor; kodda Codex ve Gemini CLI ayarları dursa da sürüm bunları sunmuyor (README "What this build leaves out").

## Bağlantılar

- Repo: https://github.com/agentvivekkumar/dontbemichael
- Son sürüm: https://github.com/agentvivekkumar/dontbemichael/releases/latest
- Web sitesi: https://dontbemichael.com
- Issues: https://github.com/agentvivekkumar/dontbemichael/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-10-2 videosu için hazırlandı: https://www.youtube.com/shorts/jKxU50vAldM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
