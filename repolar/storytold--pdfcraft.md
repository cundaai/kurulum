---
repo: storytold/pdfcraft
url: https://github.com/storytold/pdfcraft
lisans: Apache-2.0
surum: v0.23.2 (2026-12-02)
readme_tarihi: 2026-12-12
dogrulama: denenmedi
bolum: trend-short/t2026-12-15-1
ozet: Rust ile sıfırdan yazılmış, hesap ve bulut gerektirmeyen açık kaynak PDF okuyucu ve düzenleyici.
---

# pdfcraft — kurulum ve ilk örnek

> **Bu belge, README'nin 12 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

PdfCraft, README'ye göre tamamen Rust ile yazılmış açık kaynak bir PDF okuyucu ve düzenleyici. PDF okur, sayfaları düzenler (döndürme, silme, boş sayfa ekleme, başka dosyadan sayfa alma), birden çok PDF'i birleştirir, bölür, şifreli belgeleri açar ve şifreler. Arapça, İbranice, Japonca (dikey yazı dahil), Korece gibi yazı sistemlerini ve renkli emojiyi doğru gösterir; açık ve koyu tema, iki sayfalı okuma kipi, yer imleri ve yazarken arama vardır. Formlar, yorumlar, katmanlar ve ekler desteklenir; Scan & OCR ile taranmış sayfalar aranabilir metne çevrilir.

Hesap, telemetri ve bulut yok: belgeler bilgisayarından çıkmaz. Aynı motor `pdfcraft-cli` komut satırı aracından ve isteğe bağlı bir MCP server'dan da kullanılabilir (AI agent'lar için; kendiliğinden açılmaz).

README'nin kendi değerlendirmesi: proje **alfa** aşamasında. Var olan metni güvenilir biçimde düzenleme, ofis belgesi içe/dışa aktarma ve Latin dışı yazılarda OCR henüz zayıf ya da eksik.

## Gereksinimler

- Hazır sürüm için: macOS (Apple silicon ve Intel için tek paket), Windows (x64, x86, ARM64), Linux (glibc 2.35 ya da daha yenisi; RISC-V paketleri için 2.39), FreeBSD 15.1 ya da daha yenisi, ya da tarayıcı (WebAssembly).
- Kaynaktan derlemek için: Rust 1.95 ya da daha yenisi ve git.

## Kurulum

README'nin önerdiği en kolay yol: uygulamayı getartcraft.com üzerindeki PdfCraft sayfasından indirmek (https://getartcraft.com/apps/pdfcraft).

Belirli bir paket istersen GitHub'daki son sürüm sayfasında (https://github.com/storytold/pdfcraft/releases/latest) hepsi var; dosya adlarındaki `<ver>` sürüm numarasıdır, `SHA256SUMS.txt` her dosyanın sağlama değerini verir:

- Windows: `pdfcraft-<ver>-windows-x64.msi` (kurulum) ya da `pdfcraft-<ver>-windows-x64-portable.zip` (taşınabilir). ARM ve 32 bit için `arm64` ve `x86` adlı dosyalar.
- macOS: `pdfcraft-<ver>-macos-universal.dmg` (imzalı ve notarize edilmiş).
- Linux: AppImage, Flatpak, `.deb`, `.rpm` ya da tarball. Flatpak için README'deki komut: `flatpak install --user <file>`.
- Yalnız komut satırı aracı (sunucu, CI ve agent'lar için): `pdfcraft-cli-<ver>-linux-x86_64.tar.gz` ve `pdfcraft-cli-<ver>-macos-universal.zip`.

Windows'ta kurulumu sessiz yapmak için README'deki örnek (masaüstü kısayolu olmadan):

```powershell
msiexec /i "pdfcraft-<ver>-windows-x64.msi" /qn /norestart INSTALLDESKTOPSHORTCUT=0
```

Kaynaktan derlemek için README'deki komutlar:

```sh
git clone https://github.com/storytold/pdfcraft
cd pdfcraft
cargo xtask models                                # fetch the OCR models Scan & OCR needs (release builds include them)
cargo run --release -p pdfcraft -- some.pdf     # desktop app
```

## İlk çalıştırma

1. Uygulamayı aç ve bir PDF seç. Komut satırından iki sayfalı görünümle açmak için README'deki örnek:

```sh
pdfcraft --two-paged file.pdf
```

2. README'ye göre ⌘K ile bütün araç ve komutlarda arama yapabilir ya da **All tools** listesinden **Organize pages**, **Combine files** gibi araçları açabilirsin.
3. Komut satırından birleştirme, sayfa çıkarma ve bölme için README'deki örnekler:

```sh
pdfcraft-cli combine report.pdf appendix.pdf --out combined.pdf
pdfcraft-cli extract report.pdf --pages 1,3,5-8 --out highlights.pdf
pdfcraft-cli split   report.pdf --every 10 --out-dir parts/
```

4. Belge bilgisi ve okuma sırasıyla metin çıkarma:

```sh
pdfcraft-cli info  form.pdf                                  # structure as JSON
pdfcraft-cli text  paper.pdf --page 3                        # reading-order text
```

Arayüz dili **Menu → Edit → Preferences…** bölümünden seçilir.

## Sık takılınan yerler

- Windows'ta uygulama donmuş bir pencereyle açılırsa README, reponun `docs/windows-renderer-startup.md` belgesindeki adımlarla bir başlangıç günlüğü toplamanı ve Discord'da paylaşmanı öneriyor.
- MCP server isteğe bağlıdır ve ağ portu açmaz; agent'ın MCP ayarına `pdfcraft-cli` dosyasının tam yoluyla eklenir. Ayrıntı reponun `docs/mcp.md` belgesinde.
- Proje alfa: README'ye göre özellikle var olan metni düzenleme, ofis belgesi dönüştürme ve web sürümünden yazdırma henüz eksik.
- ArtCraft adı ve logoları açık kaynak değildir; çatallanmış ya da değiştirilmiş sürümlerden çıkarılmalıdır (README, `docs/brand/LICENSE-brand.txt`).

## Bağlantılar

- Repo: https://github.com/storytold/pdfcraft
- README: https://github.com/storytold/pdfcraft#readme
- Sürümler: https://github.com/storytold/pdfcraft/releases
- Sorunlar: https://github.com/storytold/pdfcraft/issues
- Site: https://getartcraft.com/apps/pdfcraft
- Lisans: Apache-2.0 (https://github.com/storytold/pdfcraft/blob/main/LICENSE)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-15-1 videosu için hazırlandı: https://www.youtube.com/shorts/nmFQ-svdwb0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
