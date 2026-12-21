---
repo: gridaco/grida
url: https://github.com/gridaco/grida
lisans: Apache-2.0
surum: v0.18.0 (2026-12-17)
readme_tarihi: 2026-12-05
dogrulama: denenmedi
bolum: yerine/y2026-W51
ozet: Görselleri, yazıyı ve vektörleri aynı tuvalde birleştiren; macOS, Windows ve Linux'ta masaüstü uygulaması olarak çalışan açık kaynak tasarım tuvali.
---

# Grida — kurulum ve ilk örnek

> **Bu belge, README'nin 5 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Grida, tasarım ve yaratıcı işler için açık kaynak bir tuval; repo konu etiketlerinde kendini Figma alternatifi olarak işaretliyor. Grida Desktop'ta görselleri, yazıyı ve vektörleri aynı tuvalde birleştirirsin; Library'den referans bulabilir ya da yapay zekâyla slayt hazırlayabilirsin. Galeriden bir iş akışı seçip bir agent'tan onu projene uyarlamasını isteyebilirsin. Film oluşturma ve düzenleme tarafı teknik önizleme aşamasında. Projelerin kendi klasörlerinde durur; yapay zekâ için kendi sağlayıcı anahtarını getirirsin ya da Ollama ile desteklenen yerel metin modellerini kullanırsın. Lisansı Apache-2.0.

## Gereksinimler

- macOS, Windows ya da Linux (README: "Available for macOS, Windows, and Linux").
- Video önizlemesi için Apple Silicon Mac, Windows x64 ya da Linux x64; Film Chat yalnız Apple Silicon Mac ve Linux x64'te.
- Yapay zekâ özellikleri için isteğe bağlı olarak kendi sağlayıcı anahtarın (`<API_ANAHTARI>`) ya da Ollama ile desteklenen yerel bir metin modeli.

## Kurulum

README kurulum anlatmıyor: komut vermiyor, masaüstü uygulaması için indirme sayfasına yönlendiriyor: https://grida.co/downloads

Hazır kurulum dosyaları reponun GitHub Releases sayfasında da duruyor (v0.18.0, 17 Aralık 2026): macOS için DMG ve ZIP (Apple Silicon ve Intel), Windows için kurucu (`.exe`), Linux için `.deb` ve `.rpm` (x64 ve arm64).

Kaynaktan derlemek ya da katkı vermek istersen README seni repodaki iki rehbere gönderiyor: `REPOSITORY.md` (repo rehberi) ve `CONTRIBUTING.md`.

## İlk çalıştırma

README'de adım adım bir ilk proje örneği yok; ayrıntılar belgelerde (https://grida.co/docs). README'den çıkan akış:

1. Grida Desktop'ı aç; projelerin kendi klasörlerinde tutulur.
2. Tuvale görsel, yazı ve vektör ekleyerek tasarla; referans için Library'ye bak ya da yapay zekâyla slayt oluştur.
3. Yapay zekâ özellikleri için kendi sağlayıcı anahtarını kullan ya da Ollama ile desteklenen yerel bir metin modeli seç.

Terminalden çalışmak istersen README Grida CLI'ı anıyor: terminalden, script'lerden ya da kendi agent'ından medya üretir, masaüstü uygulamasının açık olması gerekmez. Komutları README'de değil, CLI belgesinde: https://grida.co/docs/cli

## Sık takılınan yerler

- Video tarafı teknik önizlemede; Film Chat yalnız Apple Silicon Mac ve Linux x64'te var.
- README'ye göre Grida AI Gateway'in ayrı servisi henüz yayında değil ("coming soon").
- Kurulum komutu README'de yok; indirme sayfasını ya da GitHub Releases'i kullan.

## Bağlantılar

- Repo: https://github.com/gridaco/grida
- Site ve indirme: https://grida.co · https://grida.co/downloads
- Belgeler: https://grida.co/docs · CLI: https://grida.co/docs/cli
- Sürümler: https://github.com/gridaco/grida/releases/latest (son sürüm v0.18.0, 17 Aralık 2026)
- Issues: https://github.com/gridaco/grida/issues
- Topluluk: https://grida.co/join-slack

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki ["Boşuna para ödeme" derlemesi y2026-W51](../bolumler/yerine-y2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=31J2iOBSddw. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
