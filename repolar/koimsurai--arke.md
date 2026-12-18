---
repo: Koimsurai/Arke
url: https://github.com/Koimsurai/Arke
lisans: AGPL-3.0
surum: v0.13.2 (2026-12-15)
readme_tarihi: 2026-12-15
dogrulama: denenmedi
bolum: trend-short/t2026-12-17-1
ozet: Windows için Rust ile yazılmış, ekran kartıyla çizilen ve büyük klasörlerde bile donmayan açık kaynak dosya gezgini.
---

# Arke — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Arke, Windows için bir dosya gezgini. Rust ile yazılmış, arayüzü ekran kartıyla çiziliyor ve tek küçük exe olarak geliyor. README'ye göre listeleme, sıralama, küçük resimler, arama ve dosya işlemleri arayüzden ayrı çalıştığı için çevrimdışı bir ağ paylaşımı ya da 100.000 dosyalık bir klasör kaydırmayı, yazmayı ve sekme değiştirmeyi durdurmuyor. Yerel disklerdeki dosya adlarının dizinini tutuyor, aradığını anında buluyor. Dikey kenar çubuğunda sekmeler, çalışma alanları ve birlikte gezinen ya da içeriklerini karşılaştıran iki bölme var. README'deki ölçümler: 20.000 dosyayı Geri Dönüşüm Kutusu'na 0,2 saniyede gönderme (Windows Dosya Gezgini 47 sn), 100.000 dosyalık klasörü 0,7 saniyede açma (Dosya Gezgini 2–3 sn). Telemetri, hesap ve reklam yok. Lisansı AGPL-3.0.

## Gereksinimler

- Windows (README'nin kaynaktan derleme bölümü Windows 10 ya da 11 diyor). Çoğu bilgisayar için x64 sürümü (README: "Most PCs are x64").
- İsteğe bağlı: [Scoop](https://scoop.sh) paket yöneticisi.
- Linux için önizleme sürümü var (X11 ve Wayland, x86_64 ve ARM64); şimdilik sürüm adaylarıyla geliyor.
- Kaynaktan derlemek için: Windows 10 ya da 11, MSVC build tools ve rustup.

## Kurulum

**Önemli (README):** Arke yalnız GitHub Releases sayfasında ve Scoop bucket'ında yayımlanıyor, SourceForge'da da bir yansısı var. Başka indirme siteleri geliştiricinin değil; README'ye göre arke-explorer.com ve github.com/arke-file-explorer zararlı yazılım dağıtıyor. Her sürüm SHA-256 sağlama toplamlarını listeliyor; indirdiğin dosyayı bunlarla karşılaştır. Arke ilk açılışta yönetici izni istemez.

İki indirme seçeneği aynı Arke'dir:

- **Installer**: Arke'yi Başlat menüsüne ve Ayarlar › Uygulamalar'a ekler; yönetici onayı olmadan yalnız senin hesabına ya da bütün kullanıcılara kurulabilir.
- **Portable**: her klasörden çalışan tek exe. Kaldırmak için Settings › About and updates › **Remove Arke from this PC**.

İkisi de https://github.com/Koimsurai/Arke/releases sayfasında.

Scoop ile (Scoop sonra güncel tutar):

```bash
scoop bucket add arke https://github.com/Koimsurai/scoop-bucket
scoop install arke/arke
```

Linux önizlemesi (ev klasörüne, root gerekmeden kurar):

```bash
curl -fsSL https://github.com/Koimsurai/Arke/releases/latest/download/install.sh | sh
```

Kaynaktan derleme:

```bash
cargo arke                     # run
cargo nextest run --workspace  # tests
```

## İlk çalıştırma

README ayrı bir "ilk çalıştırma" adımı anlatmıyor: kurduktan sonra Arke'yi Başlat menüsünden ya da portable exe'ye çift tıklayarak aç. İlk açılışta Windows SmartScreen onay isteyebilir (aşağıya bak). Arama için dosya adı dizini yerel diskler için tutulur ve README'ye göre açtığın anda günceldir. Arke saatte bir kez GitHub'da yeni sürüm olup olmadığına bakar ve yalnız kendi anahtarıyla imzalanmış dosyaları kurar.

## Sık takılınan yerler

- exe dosyaları Windows için kod imzalı değil; bu yüzden SmartScreen ilk seferde onay isteyebilir (README).
- Sahte indirme siteleri: yalnız GitHub Releases, Scoop bucket ve SourceForge yansısı resmî (README).
- Linux sürümü önizleme; neyin çalıştığı ve paketler için README'nin gösterdiği issue: https://github.com/Koimsurai/Arke/issues/65

## Bağlantılar

- Repo: https://github.com/Koimsurai/Arke
- Sürümler: https://github.com/Koimsurai/Arke/releases (son sürüm v0.13.2, 15 Aralık 2026)
- Scoop bucket: https://github.com/Koimsurai/scoop-bucket
- Katkı ve mimari: CONTRIBUTING.md ve docs/architecture.md (repoda)
- Issues: https://github.com/Koimsurai/Arke/issues
- Video: Haftanın Popüler Repoları, 17 Aralık 2026 tek repoluk Short

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-17-1 videosu için hazırlandı: https://www.youtube.com/shorts/rHbRLCQ2mJM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
