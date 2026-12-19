---
repo: walidboulanouar/freefall
url: https://github.com/walidboulanouar/freefall
lisans: MIT
surum: v0.3.0 (2026-12-17)
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-19-2
ozet: Sesle konuştuğun, ekranı görüp senin yerine tıklayan ve istediğin modelle çalışan açık kaynak masaüstü agent'ı.
---

# Freefall — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Freefall, sesini ve ekranını izleyip söylediğin işi bilgisayarda kendisi yapan bir agent: konuşursun, o tıklar. README'ye göre OpenAI, Anthropic, Google Gemini, OpenRouter ya da kendi bilgisayarında çalışan bir modelle kullanılabilir. Sen daha konuşurken harekete geçer; hızlı kararları küçük bir modele bırakır, büyük model yalnız plan yapar. README kendini OpenAI Skydive'ın açık kaynak alternatifi olarak tanıtıyor. Lisansı MIT.

## Gereksinimler

- Mac: Apple silicon işlemcili ve macOS 14 ya da sonrası. README'ye göre Intel Mac desteklenmiyor.
- Windows ve Linux sürümleri önizlemede: Releases sayfasında imzasız bir Windows MSI ve bir Linux AppImage (x86_64) var.
- Kaynaktan kurmak için Command Line Tools (`xcode-select --install`; Xcode gerekmez) ve Python 3.11+ ya da uv.
- Bir model ve onun API anahtarı; anahtar yoksa ağ gerektirmeyen "Demo" modeli ya da bu Mac'teki Ollama ile "Local" seçilebilir.
- Üç macOS izni (ekran kaydı, Accessibility, mikrofon); bunları yalnız sen verebilirsin.

## Kurulum

Terminalde tek satır (README'ye göre kurmadan önce SHA-256 denetler, sudo istemez):

```bash
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
```

Ya da Releases sayfasındaki `Freefall-macOS.dmg` dosyası. Homebrew paketi henüz yok.

Kaynaktan:

```bash
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app                      # Python brain in .venv + Freefall.app, one command
open app/build/Freefall.app
```

DMG ile kurduysan uygulama henüz Apple Developer ID ile imzalı olmadığı için macOS ilk açılışı engeller: Freefall'u Applications'a sürükleyip bir kez aç, sonra System Settings > Privacy & Security'de "Open Anyway"e tıkla (macOS 14'te uygulamaya sağ tıklayıp "Open" da olur). Bir kez yeter; tek satırlık kurucu bu adımı kendisi geçer.

## İlk çalıştırma

1. Uygulama açılınca ilk sayfadaki "See it work first", modelsiz, anahtarsız ve izinsiz bir "scroll down" denemesi yapar; README'ye göre hiçbir şey kaydedilmez ve Mac'ten çıkmaz.
2. Bir model seç ve anahtarını yapıştır (login Keychain'e kaydedilir), ya da anahtar istemeyen "Demo"yu veya Ollama ile "Local"i seç.
3. Neyin kime gönderileceğini oku ve kabul et.
4. System Settings > Privacy & Security altında Freefall'u sırayla Screen & System Audio Recording, Accessibility ve Microphone için aç. Ekran kaydından sonra "Quit & Reopen" seç. İzinler Terminal'e ya da editörüne değil, Freefall'a verilmeli.
5. Kurulum sonunda Freefall gerçek ekranında adımları planlayıp nereye tıklayacağını gösterir ama hiçbir şeye tıklamaz (dry run).
6. Konuşma kısayolunu (öntanımlı ⌃Space) basılı tutup konuş, ya da menü çubuğundaki simgeye tıklayıp yaz.

Neyin eksik olduğuna bakmak için:

```bash
cat ~/Library/Application\ Support/Freefall/readiness.json   # an empty problems list when ready
make doctor                                                  # source checkout only
```

Uygulamasız, anahtarsız deneme (yalnız terminal):

```bash
make demo                     # scripted dry run, no key needed
make doctor                   # what is missing, and how to fix it, in plain words
```

Linux önizlemesinde çevrimdışı demo iki terminalle yapılır: birinde `freefall brain --provider fake:demo --decider local` çalıştırıp `brain listening` yazısını bekle, öbüründe `freefall client --fake --mode dry-run --text hi` çalıştır ve `ok=true` gör; sonra ilk terminalde Ctrl+C.

## Sık takılınan yerler

- İzni Terminal, iTerm, Ghostty, Cursor ya da VS Code'a vermek Freefall.app için hiçbir şey yapmaz; `make doctor` çıktısında önemli olan "Freefall.app's own permissions" bölümüdür.
- Bir istek hiçbir şey yapmıyorsa cevap kartı eksik izni ve nereden açılacağını söyler.
- `freefall doctor --ping` her sağlayıcıya kısa bir istek gönderir ve README'ye göre ücret doğurabilir.
- macOS 27.3 ve sonrasında Accessibility sayfasının adı "System & App Protection Override".

## Bağlantılar

- Repo: https://github.com/walidboulanouar/freefall
- Site: https://freefall.run
- Sürümler: https://github.com/walidboulanouar/freefall/releases/latest (son sürüm v0.3.0, 17 Aralık 2026)
- Issues: https://github.com/walidboulanouar/freefall/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-19-2 videosu için hazırlandı: https://www.youtube.com/shorts/WBQWROt4f1c. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
