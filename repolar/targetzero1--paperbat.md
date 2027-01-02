---
repo: TargetZero1/paperbat
url: https://github.com/TargetZero1/paperbat
lisans: MIT
surum: v1.1.7 (2026-12-28)
readme_tarihi: 2027-01-01
dogrulama: denenmedi
bolum: trend-short/t2027-01-02-1
ozet: PDF'leri internete yüklemeden bilgisayarında düzenleyen, birleştiren, imzalayan ve dönüştüren açık kaynak masaüstü uygulaması.
---

# paperbat — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Ocak 2027 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Paperbat, PDF'leri bilgisayarında düzenleyen bir masaüstü uygulaması. Var olan yazıya ya da görsele tıklayıp değiştirebilir, sayfaları sürükleyerek sıralayabilir, dosyaları birleştirip bölebilir, sıkıştırabilir ve imzalayabilirsin. Word, Markdown, HTML ve görsel olarak dışa aktarır; taranmış belgeyi çevrimdışı OCR ile aranabilir yapar. README'ye göre hesap, dosya yükleme ve telemetri yok. Arayüz 21 dilde, Türkçe de listede. Aynı çekirdeği kullanan bir CLI ve agent'lar için bir MCP server da var. Lisansı MIT.

## Gereksinimler

- Windows (x64) ya da Linux (x86_64; AppImage için Ubuntu 22.04 ve üstü).
- macOS için hazır `.dmg` henüz yok; README yerelde `scripts/build-macos.sh` ile derlemeyi öneriyor.
- **Yalnız resmî sayfadan indir:** https://github.com/TargetZero1/paperbat/releases/latest. README, adını ya da simgesini kullanan başka repoların (örneğin `paperbat-app/paperbat`) kendileriyle ilgisi olmadığını, resmî sürümün `.7z` arşivi dağıtmadığını ve issue yorumlarındaki PowerShell komutlarını çalıştırmanı hiç istemediğini yazıyor.

## Kurulum

Windows, Scoop ile:

```powershell
scoop bucket add extras
scoop install paperbat
```

Windows, Winget ile (README'nin bu tarihli hâlinde paket henüz onay bekliyordu):

```powershell
winget install TargetZero1.Paperbat
```

Doğrudan indirme (v1.1.7, Releases sayfasından):

- Windows kurulum dosyası: `Paperbat_1.1.7_x64-setup.exe` ya da `Paperbat_1.1.7_x64_en-US.msi`
- Windows, kurulumsuz: `Paperbat-Portable.exe`
- Linux: `Paperbat_1.1.7_amd64.AppImage` ya da `Paperbat_1.1.7_amd64.deb`
- Yalnız CLI ve MCP: `paperbat-cli.exe` (Windows), `paperbat-cli-x86_64-unknown-linux-gnu.tar.gz` (Linux)

İndirdiğin dosyayı aynı sayfadaki `SHA256SUMS.txt` ile karşılaştır. Windows:

```powershell
Get-FileHash .\Paperbat_1.1.7_x64-setup.exe -Algorithm SHA256
```

Linux:

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## İlk çalıştırma

README adım adım bir ilk kullanım anlatmıyor; aşağıdaki sıra araç listesinden ve ekran görüntülerinden çıkarıldı.

1. Uygulamayı aç, `Ctrl+O` ile bir PDF seç.
2. Yazıyı değiştirmek için Edit PDF aracını aç ve metne tıkla.
3. Sayfaları sıralamak için Organize Pages aracında sayfaları sürükle.
4. `Ctrl+Shift+S` ile farklı kaydet. `Ctrl+K` bütün araçları arayabileceğin paleti açar.

CLI örnekleri (README'den):

```sh
paperbat merge -o combined.pdf a.pdf b.pdf
paperbat compress heavy.pdf -o small.pdf --preset balanced
paperbat ocr scan.pdf -o searchable.pdf --lang auto --dpi 300
```

MCP server'ı Claude Code'a eklemek için:

```sh
claude mcp add --scope user paperbat -- /path/to/paperbat-cli.exe mcp --read-root /path/to/pdfs --write-root /path/to/pdfs/out
```

## Sık takılınan yerler

- Windows dosyaları henüz kod imzalı değil; SmartScreen ya da antivirüs "Unknown publisher" uyarısı verebilir. README, dosyanın gerçek olduğunu SHA-256 ile doğrulamanı öneriyor.
- MCP server'da `--read-root` ve `--write-root` verilmezse 1.1 serisinde klasör sınırı olmaz; agent bağlamadan önce ikisini de belirt, yazma gerekmiyorsa `--read-only` ekle.
- PDF izin ayarları (yazdırma, kopyalama yasağı) tavsiye niteliğinde; uygulanması PDF'i açan programa bağlı.
- Linux'ta NVIDIA sürücüsü ve Wayland ile çıkışta çökme olursa README şu komutu öneriyor, yalnız etkilenen sistemler için:

```sh
WEBKIT_DISABLE_DMABUF_RENDERER=1 paperbat
```

## Bağlantılar

- Repo: https://github.com/TargetZero1/paperbat
- Sürümler: https://github.com/TargetZero1/paperbat/releases/latest
- Güvenlik: https://github.com/TargetZero1/paperbat/blob/main/SECURITY.md
- macOS sürümünün durumu: https://github.com/TargetZero1/paperbat/issues/15
- Issues: https://github.com/TargetZero1/paperbat/issues · Tartışmalar: https://github.com/TargetZero1/paperbat/discussions

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-02-1 videosu için hazırlandı: https://www.youtube.com/shorts/8IPeVsjfe2E. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
