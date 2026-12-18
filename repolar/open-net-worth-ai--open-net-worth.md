---
repo: open-net-worth-ai/open-net-worth
url: https://github.com/open-net-worth-ai/open-net-worth
lisans: AGPL-3.0
surum: 0.1.87 (2026-12-16)
readme_tarihi: 2026-11-10
dogrulama: denenmedi
bolum: trend-short/t2026-12-17-4
ozet: Hesap defterini, bütçeni ve yatırımlarını kendi bilgisayarında tutan, içindeki yapay zekâ agent'ının bunları senin onayınla okuyup değiştirebildiği açık kaynak kişisel finans uygulaması.
---

# Open Net Worth — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Open Net Worth, kişisel finans için açık kaynak bir agent uygulaması: çok para birimli bir hesap defteri, bütçeler ve yatırım takibi, üstüne bunları okuyup değiştirebilen bir yapay zekâ asistanı (Lucius). README'ye göre asistan, arayüzün kullandığı aynı korumalı yazma yollarıyla çalışan araçlar kullanıyor; her aracın bir izin düzeyi var (her zaman izin ver, onay iste ya da engelle) ve varsayılan "onay iste". Senin yapılandırdığın çağrılar (yapay zekâ sağlayıcısı, fiyat verisi, isteğe bağlı bir connector) dışında hiçbir şey makineden çıkmıyor, telemetri yok. Lisansı AGPL-3.0.

Bu belge kurulumu anlatır; yatırım ya da finans tavsiyesi değildir.

## Gereksinimler

- Masaüstü uygulaması: Apple Silicon'lu macOS, Windows 10/11 (x64) ya da Linux (x86_64, AppImage ya da `.deb`). Kendi Python'unu içinde getirir. Intel Mac ve arm64 Linux için masaüstü sürümü henüz yok.
- Kaynaktan sunucu çalıştırmak için: Python 3.12+ ve Node.js 22+.
- Bir yapay zekâ modeli (ilk çalıştırma atlatmadan sorar): Anthropic, OpenAI ya da OpenAI uyumlu bir endpoint için API anahtarı; aynı makinede oturum açılmış Claude Code, Codex ya da Antigravity CLI; ya da Ollama üzerinden yerel bir model.

## Kurulum

**Seçenek A — masaüstü uygulaması (README'nin önerdiği).** https://opennetworth.ai adresinden ya da https://github.com/open-net-worth-ai/open-net-worth-releases/releases/latest sayfasından indir. Terminalden kurulum, macOS ve Linux:

```bash
curl -fsSL https://opennetworth.ai/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://opennetworth.ai/install.ps1 | iex
```

**Seçenek B — sunucu** (macOS ve Linux; sistemde Python ya da Node.js gerekmez):

```bash
curl -fsSL https://github.com/open-net-worth-ai/open-net-worth-releases/releases/latest/download/install-server.sh | sh
```

`onw` komutunun `PATH`'e eklendiğini söylerse gösterdiği `source` satırını çalıştır (zsh için `source ~/.zshenv`) ya da yeni bir terminal aç.

**Seçenek C — Docker.** Compose dosyasını boş bir klasöre indir:

```bash
curl -fsSLO https://github.com/open-net-worth-ai/open-net-worth-releases/releases/latest/download/docker-compose.yml
```

En az 8 karakterli bir parola seçip başlat (parolasız başlamaz):

```bash
AUTH_PASSWORD='pick a password' docker compose up -d
```

Sonra http://localhost:8080 adresini aç ve o parolayla giriş yap.

## İlk çalıştırma

Masaüstü uygulamasında ilk açılış ekranı sırayla sorar: defterin nerede duracak (yerel bir klasör ya da var olan bir sunucu), giriş bilgilerin, temel para birimi; sonra ilk hesabını eklemen için seni Lucius'a bırakır. Veriler varsayılan olarak `~/.open-net-worth/` klasöründe, uygulamanın dışında durur; güncelleme ya da yeniden kurma onlara dokunmaz.

Sunucu kurulumunda başlatmak (tarayıcı uygulamayı açar, ilk çalıştırma oradan sürer):

```bash
onw start --open
```

Açılışta başlasın, çökünce yeniden başlasın ve imzalı yeni sürümleri kursun istersen önce Ctrl+C ile durdurup:

```bash
onw start --autostart --auto-upgrade
```

Diğer komutlar (README): `onw stop`, `onw restart`, `onw status`, `onw logs`, `onw upgrade`, `onw reset-password`, `onw version`.

## Sık takılınan yerler

- Windows yükleyicisi henüz kod imzalı değil; SmartScreen uyarısında More info → Run anyway. `install.ps1` indirmeyi sürümün `SHA256SUMS` dosyasıyla doğrular; imzasız yükleyiciyi reddetmek için `-RequireSigned` ekle (README).
- Docker'da parola zorunlu: tarayıcın container'a Docker köprüsünden ulaştığı için "aynı makine, girişsiz" kısayolu geçerli olmuyor (README).
- Sunucu çalışırken Claude Desktop, Cursor ya da ChatGPT gibi başka yapay zekâ uygulamaları da defterini kullanabilir; ayrıntı repodaki docs/product/operations/connect-ai-apps.md.

## Bağlantılar

- Repo: https://github.com/open-net-worth-ai/open-net-worth
- Site ve indirme: https://opennetworth.ai
- Sürümler: https://github.com/open-net-worth-ai/open-net-worth-releases/releases (son sürüm 0.1.87, 16 Aralık 2026)
- Kurulum ayrıntıları: docs/product/getting-started/installation.md (repoda), Windows farkları docs/WINDOWS.md
- Issues: https://github.com/open-net-worth-ai/open-net-worth/issues
- Video: Haftanın Popüler Repoları, 17 Aralık 2026 tek repoluk Short

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-17-4 videosu için hazırlandı: https://www.youtube.com/shorts/Ix3jVhUPQrs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
