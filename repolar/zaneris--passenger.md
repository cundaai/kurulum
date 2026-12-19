---
repo: Zaneris/passenger
url: https://github.com/Zaneris/passenger
lisans: MIT
surum: v0.5.7 (2026-12-16)
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: 2026-W51-3
ozet: C# ve .NET için geri adımlı hata ayıklama, Hot Reload, profiler ve agent'ların kullanabildiği MCP sunucusu getiren ücretsiz, açık kaynak IDE.
---

# passenger — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Passenger, C# ve .NET için Windows, macOS ve Linux'ta çalışan ücretsiz, açık kaynak bir IDE. README'ye göre genelde ücretli IDE'lerde ya da eklentilerde bulunan araçlar içinde geliyor: her durma noktasından geriye doğru adım atabildiğin hata ayıklayıcı (step back debugging), program çalışırken kodu değiştiren Hot Reload, CPU ve bellek profiler'ı, veritabanı aracı (DB Deck), yazdıkça güncellenen XAML önizlemesi, Godot oyunları, Aspire ve container desteği. Coding agent'ın (Claude Code, Codex, GitHub Copilot, Antigravity…) MCP üzerinden IDE'yi senin gibi kullanabilir: build, test, breakpoint, Hot Reload, profil. Hesap, lisans anahtarı ve telemetri yok; lisansı MIT.

## Gereksinimler

README'nin "Installing" bölümüne göre Passenger şunları ister:

- Açtığın projeler için bir .NET SDK (.NET 8 ya da üstü). Passenger'ın kendi dil sunucusu ve hata ayıklayıcısı yanında getirdiği .NET ile çalışır.
- Sürüm kontrolü için Git.
- JavaScript, TypeScript, HTML, CSS, JSON, Dockerfile ve YAML için Node.js (ya da onu kullanan klasörde Bun). C#, XAML, GDScript ve shader'lar bunlarsız çalışır.
- Godot oyunları için Godot 4 (C# için .NET sürümü); README Godot 4.7 ve 4.8 ile denendiğini söylüyor.
- Blazor WebAssembly hata ayıklaması için Chrome, Edge ya da başka bir Chromium tarayıcı.
- Container'lar için Linux container çalıştıran bir motor (Docker Desktop, Colima, OrbStack, Rancher Desktop, Podman ya da uzak bir motor).
- Linux'ta gereken kütüphaneler https://passenger-ide.net/linux sayfasında.

## Kurulum

Her sistemin indirme dosyası https://passenger-ide.net/#download adresinde.

- **macOS:** Apple Silicon ya da Intel için disk görüntüsü; Passenger'ı Applications klasörüne sürükle. Komut satırı için menüden Tools | Add the passenger-ide Command… seç (`~/.local/bin/passenger-ide` bağlantısını kurar). Ya da Homebrew ile (komutu PATH'e de ekler):

```sh
brew install passenger-ide
```

- **Windows:** x64 ya da Arm64 kurulum dosyası; yönetici izni istemeden yalnız senin için kurar ve `passenger-ide` komutunu Path'e ekler (kurulumdan sonra yeni bir terminal aç). Ya da WinGet ile:

```sh
winget install PassengerIDE.Passenger
```

- **Linux:** x64 ya da Arm64 arşivi. Arşivi aç ve içindeki `install.sh` dosyasını çalıştır; herkes için kurmak istersen `--system` ekle. Komut `~/.local/bin` (herkes için `/usr/local/bin`) altına bağlanır.
- **Taşınabilir:** Windows ya da macOS için zip, Linux için aynı arşiv. İstediğin yere aç ve verdiği Passenger klasörünün içinde `data` adında bir klasör oluştur; o kopya ayarlarını orada tutar ve kendini güncellemez.

Kurulum dosyası, disk görüntüsü ya da `install.sh` ile kurulan kopya kendini günceller.

## İlk çalıştırma

1. Terminalde bir klasörü, solution'ı ya da dosyayı Passenger'da aç (README'den):

```sh
passenger-ide [folder, solution or file]
```

   Bir dosyayı belirli satırda açmak için README'nin örneği: `passenger-ide . --file Program.cs --caret 12:5`. Git reposu içinde `passenger-ide --worktree NAME` o dalın worktree'sini açar. Komutun adı her sistemde `passenger-ide`; `passenger` değil (o ad Phusion Passenger'a ait).
2. Coding agent'ı bağla: Passenger bilgisayarındaki agent'ları bulur ve tek tıkla bağlamayı önerir; Settings | Agents sayfasında her biri için Connect ve Disconnect var. Elle kurmak için README'deki komutlar (yol macOS'a göre):

```sh
# Claude Code
claude mcp add passenger -- /Applications/Passenger.app/Contents/MacOS/Passenger --mcp-attach
# Codex CLI
codex mcp add passenger -- /Applications/Passenger.app/Contents/MacOS/Passenger --mcp-attach
```

   `--mcp-attach` açık penceredeki klasöre katılır; pencere agent'ı içeri almadan önce ve değişiklik yapan her araç çağrısından önce sana sorar. `--mcp FOLDER` ise penceresiz, kendi başına çalışan ve hiçbir şey sormayan bir Passenger başlatır. Passenger'ın yolu Windows'ta `%LOCALAPPDATA%\PassengerIDE\current\Passenger.exe`, Linux'ta `~/.local/bin/passenger-ide`.

README adım adım bir "ilk proje" örneği vermiyor; yukarıdaki akış Installing ve "Your coding agent" bölümlerinden çıkarıldı.

Kaynaktan derlemek istersen README'nin "Building" bölümü: .NET 11 SDK (11.0.101 ya da sonraki 11.0) ve `just` komut çalıştırıcısı gerekir; `just build` derler, `just run [PATH]` bir klasör ya da solution üzerinde çalıştırır, `just test` testleri koşar.

## Sık takılınan yerler

- Windows'ta kurulumdan önce açık olan terminal eski Path'i kullanır; `passenger-ide` bulunamazsa yeni bir terminal aç (README).
- Proje açılmıyorsa makinede .NET SDK eksik olabilir; Passenger eksik olanın adını söyler (README).
- Linux'ta yazı tipi yoksa `install.sh` dağıtımının yazı tipi paketinin adını yazar (README).
- `just` dışında (`dotnet build`, başka bir IDE) derlerken README, Avalonia'nın derleme bilgisini göndermemesi için `AVALONIA_TELEMETRY_OPTOUT=1` değişkenini kendin ayarlamanı söylüyor.

## Bağlantılar

- Repo: https://github.com/Zaneris/passenger
- Site ve indirme: https://passenger-ide.net · https://passenger-ide.net/#download
- Linux sayfası: https://passenger-ide.net/linux · Agent kurulumları: https://passenger-ide.net/agents#setup
- Sürümler: https://github.com/Zaneris/passenger/releases (son sürüm v0.5.7, 16 Aralık 2026)
- Issues: https://github.com/Zaneris/passenger/issues
- Video: Haftanın Popüler Repoları, 18 Aralık 2026 bölümü (listenin 1. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-3 bölümü](../bolumler/2026-W51-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=8n7nA_wZIxs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
