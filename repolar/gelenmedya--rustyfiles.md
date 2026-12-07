---
repo: gelenmedya/rustyfiles
url: https://github.com/gelenmedya/rustyfiles
lisans: MIT
surum: v1.1.4 (2026-12-07)
readme_tarihi: 2026-12-05
dogrulama: denenmedi
bolum: trend-short/t2026-12-07-1
ozet: Windows ve macOS için Rust ile yazılmış, yavaş diskte bile donmayan; sekmeli, çift panelli, arşivleri klasör gibi açan hızlı dosya yöneticisi.
---

# rustyfiles — kurulum ve ilk örnek

> **Bu belge, README'nin 5 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

rustyfiles, Windows'taki File Explorer'ın ve macOS'taki Finder'ın yerine kullanılabilen, sıfırdan Rust ile yazılmış bir dosya yöneticisi. README'ye göre listeleme, simgeler, küçük resimler, sağ tık menüsü ve kopyalama pencerenin thread'i dışında çalışır; yavaş bir ağ paylaşımı ya da 100.000 dosyalı bir klasör pencereyi dondurmaz. README'deki ölçümde 100.000 dosyalı klasör, uygulama arka planda açıkken 105 ms'de, soğuk başlangıçta 211 ms'de açılıyor; File Explorer'da 1,15 sn. Bu rakamları uygulamadaki Settings › Speed test ile kendi bilgisayarında ölçebilirsin.

README'nin saydığı özelliklerden bazıları:

- Sürüklenip ayrı pencereye çıkarılabilen sekmeler, kaydedilen oturumlar, çift panel; ayrıntı, ızgara, liste ve sütun görünümleri.
- ZIP, 7z, RAR, tar ve ISO arşivleri klasör gibi açılır; ZIP, 7z ve tar içinde ekleme, silme, yeniden adlandırma yapılır.
- Geri al / yinele, toplu yeniden adlandırma, isteğe bağlı klasör boyutu, treemap ile disk kullanımı, Explorer'ın tam sağ tık menüsü.
- Sürücülerin ad dizini ile anında arama ve Alt+Space hızlı araması (uygulamalar, dosyalar, yer imleri, Windows ayarları).
- DirectLook: dosyayı seçip Space'e basınca video, ses, görsel, metin, kod ve arşiv içeriği önizlemesi.
- Ferry: aynı ağdaki öbür bilgisayarlarına, AirDrop'a benzer şekilde uçtan uca şifreli dosya gönderme (varsayılan kapalı).
- Türkçe dahil 49 dil; arayüz Türkçe ve İngilizce yazılmış.

Hesap, reklam ve telemetri yok; README'ye göre bir şey dışarı gönderilmez. Lisansı MIT. Tek kişinin yaptığı, genç bir proje: macOS uygulaması ilk beta, Linux planlanıyor.

## Gereksinimler

- Windows: README'ye göre Windows 11 gerekiyor (Windows 10 denenmemiş). ARM64 için ayrı kurulum dosyası var. Yönetici parolası gerekmez.
- macOS (beta): macOS 26 (Tahoe) yüklü Apple silicon ya da Intel Mac.
- Linux: henüz yok, planlanıyor.
- Kaynaktan derlemek için (yalnız Windows): Rust 1.95 ya da üstü (https://rustup.rs) ve "Desktop development with C++" iş yüküyle Visual Studio Build Tools (README: bir bağımlılık, zstd, C kodu derliyor).

## Kurulum

README'nin uyarısı: rustyfiles'ı yalnız bu reponun Releases sayfasından, https://rustyfiles.com adresinden, winget'ten ya da Scoop'tan indir. rustyfiles.org ve benzer adlı siteler projenin değil; README'ye göre rustyfiles.org gizli kripto para madencisi içeren bir kopya dağıtıyor (issue #1204).

**Windows:** https://github.com/gelenmedya/rustyfiles/releases/latest/download/rustyfiles-win-Setup.exe dosyasını (yaklaşık 50 MB) indirip aç. Windows "Windows protected your PC" derse **More info**, sonra **Run anyway**'e tıkla; README'ye göre kurulum dosyası henüz kod imzalı değil ve her sürüm VirusTotal'de taranıyor (raporlar sürüm notlarının sonunda). rustyfiles kendiliğinden açılır ve Başlat menüsüne eklenir; güncellemeler arka planda kurulur.

**macOS (beta):** https://github.com/gelenmedya/rustyfiles/releases/latest/download/rustyfiles-mac.dmg dosyasını indir, aç ve rustyfiles'ı Applications klasörüne sürükle. README'ye göre Apple tarafından imzalı ve notarize edilmiş, her Mac uygulaması gibi açılır.

**Scoop ile (Windows):**

```powershell
scoop bucket add rustyfiles https://github.com/gelenmedya/scoop-rustyfiles
scoop install rustyfiles/rustyfiles
```

**Taşınabilir sürüm ya da ARM64:** taşınabilir zip ve ARM64 kurulum dosyası (`rustyfiles-win-arm64-Setup.exe`) Releases sayfasında.

**Kaynaktan derleme (Windows):**

```powershell
git clone https://github.com/gelenmedya/rustyfiles
cd rustyfiles
.\scripts\install.ps1            # builds, then installs for your user
.\scripts\install.ps1 -Default   # also makes it the default file manager
.\scripts\install.ps1 -Uninstall
```

Kurmadan çalıştırmak için: `cargo run --release -p rf-app --bin rustyfiles`. macOS uygulamasının kodu `macos/` ve `crates/rf-mac` klasörlerinde, Windows çalışma alanının dışında.

## İlk çalıştırma

README adım adım bir ilk kullanım anlatmıyor; aşağıdaki adımlar README'nin özellik ve ayar açıklamalarından çıkarıldı.

1. Kurulumdan sonra rustyfiles kendiliğinden açılır (Windows). Bir klasöre gir, yeni sekme aç; çift panel ve görünüm seçenekleri pencerede.
2. Bir dosyayı seçip **Space**'e bas: DirectLook önizlemesi açılır, ok tuşlarıyla klasörde gezersin.
3. Bir ZIP ya da 7z dosyasına çift tıkla; klasör gibi açılır.
4. **Alt+Space** ile hızlı aramayı dene.
5. Adres çubuğunda komut: **Ctrl+L**'ye bas, `cmd`, `powershell`, `wt` ya da `code .` yaz ve **Enter**'a bas; program açık klasörde başlar (Settings › Files and folders › Behaviors altından kapatılabilir).
6. İstersen varsayılan dosya yöneticisi yap: Settings › Advanced › Set as default file manager. Bundan sonra klasörler ve **Win+E** rustyfiles'ta açılır; istediğin an kapatabilirsin.
7. Hızı kendin ölçmek için: Settings › Speed test.

## Sık takılınan yerler

- Sahte siteler: yalnız README'nin saydığı kaynaklardan indir (Releases, rustyfiles.com, winget, Scoop); rustyfiles.org projenin değil (issue #1204).
- Windows SmartScreen uyarısı: README'ye göre beklenen bir durum; **More info** → **Run anyway**.
- Kaldırma: Windows Ayarlar › Uygulamalar'dan her uygulama gibi kaldırılır; README'ye göre rustyfiles'ın değiştirdiği her şey File Explorer'a geri döner.
- Kaldırmadan dosyaları silindiyse (virüs tarayıcısı, bozuk güncelleme) öbür uygulamaların Aç/Kaydet pencereleri hata verebilir ya da çökebilir. README'ye göre rustyfiles'ı yeniden başlatmak düzeltir; artık açılmıyorsa README'deki şu PowerShell komutu Windows'un kendi pencerelerini geri getirir:

```powershell
Remove-Item -Recurse "HKCU:\Software\Classes\CLSID\{DC1C5A9C-E88A-4dde-A5A1-60F82A20AEF7}", "HKCU:\Software\Classes\CLSID\{C0B4E2F3-BA21-4773-8DBA-335EC946EB8B}"
```

- Ferry kullanırken Windows Firewall izin sorabilir; README özel ağlar için izin vermeyi söylüyor.
- macOS sürümünde Dock, masaüstü, HyperSearch ve DirectLook henüz yok (README: şimdilik Windows'ta). HyperGlass, Dock ve masaüstü Windows'ta da deneysel ve varsayılan kapalı.

## Bağlantılar

- Repo: https://github.com/gelenmedya/rustyfiles
- Site: https://rustyfiles.com
- Sürümler: https://github.com/gelenmedya/rustyfiles/releases (son sürüm v1.1.4, 7 Aralık 2026)
- Issues: https://github.com/gelenmedya/rustyfiles/issues
- Gizlilik politikası (yapabildiği bağlantılar ve nasıl kapatılacakları): https://github.com/gelenmedya/rustyfiles/blob/main/PRIVACY.md
- Discord: https://discord.gg/K2banZ36zJ
- Lisans: MIT (https://github.com/gelenmedya/rustyfiles/blob/main/LICENSE)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-07-1 videosu için hazırlandı: https://www.youtube.com/shorts/SWOYMhfbeXo. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
