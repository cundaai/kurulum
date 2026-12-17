---
repo: StashDock/StashDock
url: https://github.com/StashDock/StashDock
lisans: AGPL-3.0
surum: v1.1.0 (2026-11-13)
readme_tarihi: 2026-12-01
dogrulama: denenmedi
bolum: trend-short/t2026-12-16-4
ozet: Linkleri, dosyaları ve prompt'ları bilgisayarında görsel kartlardan oluşan tek bir kütüphanede toplayıp ChatGPT ya da başka bir yapay zekâ sohbetine tek hamlede veren açık kaynak uygulama.
---

# StashDock — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README'de komut satırı kurulumu yok: kurulum hazır paketleri indirip açmaktan ibaret. Aşağıdaki adımlar README'nin "Get StashDock" bölümünden.

## Ne işe yarar

StashDock, yapay zekâyla çalışırken lazım olan linkleri, dosyaları ve prompt/kural notlarını bilgisayarında tek bir kişisel kütüphanede toplar. Her kayıt resimli bir kart olarak durur, hızlı aramayla bulunur; etiket, favori ve sıralama ile düzenlenir. README'ye göre üç yolla kullanılır:

- **ChatGPT plugin'i:** kütüphaneyi sohbetin yanında bir kenar çubuğunda açar; seçtiğin kayıtları **Add to chat** ile doğrudan sohbete ekler.
- **DeepSeek Harness plugin'i:** aynı kütüphaneyi sağ kenar çubuğunda açar.
- **StashDock Desktop:** Windows ve Mac için ayrı uygulama; kayıtları kopyalayıp ya da sürükleyip istediğin yapay zekâ uygulamasına bırakırsın.

Ayrıca MCP üzerinden kütüphane araçları ve bir Skill sunar (ilgili kaydı bulma, sohbetten kayıt ekleme, etiket önerme). Chrome uzantısıyla gezdiğin sayfayı kaydedebilirsin. Kayıtlar yalnız kendi bilgisayarında durur; farklı bilgisayarlar arasında kendiliğinden eşitlenmez. Lisansı AGPL-3.0.

## Gereksinimler

- Windows 10/11 (x64) ya da macOS 14 veya yenisi (Apple Silicon).
- ChatGPT plugin'i için ChatGPT; DeepSeek Harness plugin'i için DeepSeek Harness (gereksinimler reponun `plugins/stashdock-dsh/README.md` belgesinde).
- Sayfa kaydetmek için isteğe bağlı olarak Chrome.

## Kurulum

README kurulum için komut vermiyor: hazır paketi indirip açarsın. README'deki indirme tablosu (v1.1.0; hepsi GitHub sürüm sayfasında):

- Windows Desktop: `StashDock_1.1.0_x64-setup.exe` · ChatGPT plugin'i: `stashdock-plugin-1.1.0-win32-x64.zip`
- Mac Desktop: `StashDock_1.1.0_aarch64.dmg` · ChatGPT plugin'i: `stashdock-plugin-1.1.0-darwin-arm64.zip`
- Chrome uzantısı: Chrome Web Store'daki "Add to Chrome" bağlantısı; kurulum rehberi https://stashdock.app/guide#install-browser

README'ye göre ChatGPT plugin'ini, Desktop uygulamasını ya da ikisini birden kurabilirsin; ikisi aynı bilgisayardaysa aynı kütüphaneyi kullanır. Chrome uzantısının çalışması için Desktop'u ya da plugin'i bir kez kurup açman gerekir; sonra Desktop ve yapay zekâ uygulaması kapalıyken de sayfa kaydı çalışır.

## İlk çalıştırma

1. Desktop uygulamasını aç. Chrome, Edge, Firefox ya da Safari yer imlerini içe aktar (README: yer imi aktarmak için uzantı gerekmez) ya da link, yerel dosya ve not ekle.
2. Masaüstünde duran yüzen klasörün üstüne gel: hızlı arama açılır. Bir kelime yaz, kartı sohbet kutusuna sürükle ya da **Copy** ile kopyalayıp yapıştır. Klasöre tıklarsan bütün kütüphane açılır.
3. ChatGPT plugin'ini kurduysan kütüphane sohbetin yanında açılır: kartları seç, **Add to chat** ile sohbete ekle.

README bunun ötesinde adım adım bir örnek vermiyor; ayrıntılı kullanım https://stashdock.app/guide adresinde.

## Sık takılınan yerler

- İlk açılışta Windows "Windows protected your PC" derse README'ye göre **More info → Run anyway**.
- Mac açmayı engellerse **System Settings → Privacy & Security → Open Anyway**, sonra **Open** ile onayla (README).
- Kütüphane bilgisayarlar arasında eşitlenmez (README'nin Local storage bölümü).

## Bağlantılar

- Repo: https://github.com/StashDock/StashDock
- Site ve rehber: https://stashdock.app · https://stashdock.app/guide
- Sürümler: https://github.com/StashDock/StashDock/releases
- Issues: https://github.com/StashDock/StashDock/issues
- DeepSeek Harness plugin kurulumu: https://github.com/StashDock/StashDock/blob/main/plugins/stashdock-dsh/README.md
- Lisans: AGPL-3.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-16-4 videosu için hazırlandı: https://www.youtube.com/shorts/zjQ91uvH0Nc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
