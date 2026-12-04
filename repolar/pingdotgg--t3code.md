---
repo: pingdotgg/t3code
url: https://github.com/pingdotgg/t3code
lisans: MIT
surum: v0.1.13 (2026-11-26)
readme_tarihi: 2026-11-24
dogrulama: denenmedi
bolum: 2026-W45
ozet: Bilgisayarındaki coding agent'ları (Claude Code, Codex, Cursor…) masaüstü, web ve telefondan tek arayüzle yöneten açık kaynak kontrol düzlemi.
---

# t3code — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulumun ayrıntıları reponun kendi belgelerinden: docs/user/install.md (2 Aralık 2026) ve docs/user/remote-access.md (1 Aralık 2026).

## Ne işe yarar

T3 Code, bilgisayarında kurulu coding agent'ları tek bir hızlı arayüzden çalıştırır: masanda bir thread başlatır, sonraki adımı telefondan onaylarsın. README'ye göre Claude Code, Codex, Cursor, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx ve ACP destekleyen her agent ile çalışır; bilgisayarında kurulu olan her agent'ı yönetebilir. Token satmaz, zaten oturum açtığın aboneliklerini kullanır. Thread'in ortasında model değiştirebilir, Claude'un bir işi Codex'e devretmesini sağlayabilirsin. Tek sunucu, aynı thread'ler masaüstü, web ve telefon uygulamasında; her thread kendi git worktree'sinde çalışabilir, diff'i inceleyip tek düğmeyle commit, push ve pull request açılır. Lisansı MIT.

## Gereksinimler

- macOS, Windows ya da Linux: masaüstü uygulaması ya da `t3` komutu. Telefon için iOS ve Android uygulaması var.
- Kurulu ve oturum açılmış en az bir agent (README: "T3 Code needs one agent that is installed and signed in"): örneğin Claude Code kurup `claude auth login`, ya da Codex CLI kurup `codex login`. T3 Code'u önce açıp agent'ları Welcome sayfasından ya da Settings → Providers bölümünden de kurabilirsin (install belgesi).
- Kurmadan tek seferlik deneme için Node.js (`npx t3@latest`; her zaman son kararlı sürümü çalıştırır).
- Telefondan ya da başka makineden bağlanmak için T3 Connect (önerilen yol), aynı yerel ağ ya da Tailscale (remote access belgesi). Agent'ların çalıştığı bilgisayar bu sırada açık ve uyanık kalmalı.
- Intel Mac için `t3` komutunun hazır dosyası yok (install belgesi); masaüstü uygulaması var, komut satırı sunucusu kaynaktan derlenir.

## Kurulum

Masaüstü uygulaması: https://t3.codes/download adresinden indir ya da paket yöneticisiyle kur. README'deki tablo:

```bash
brew install --cask t3-code
```

Windows: `winget install T3Tools.T3Code` ya da `scoop install extras/t3code`. Arch Linux: `yay -S t3code-bin`. Nix: `nix profile add github:NixOS/nixpkgs/nixos-unstable#t3code`. Debian ve Ubuntu: Releases sayfasındaki `.deb` dosyası (`sudo apt install ./T3-Code-*.deb`). Linux AppImage: `chmod +x ./T3-Code-*.AppImage && ./T3-Code-*.AppImage`.

Masaüstü uygulaması `t3` komutunu içinde getirir ve ilk açılışta kurar (Settings → About → t3 command; gerekirse Add to PATH, sonra yeni bir terminal aç).

Komut satırı (`t3` komutunu `~/.local/bin` altına kurar; `t3` sunucuyu başlatıp web uygulamasını açar):

```bash
curl -fsSL https://t3.codes/install.sh | sh
```

Windows'ta PowerShell:

```powershell
irm https://t3.codes/install.ps1 | iex
```

Kurmadan tek seferlik deneme: `npx t3@latest`. Nightly sürüm için `T3CODE_CHANNEL=nightly`, belirli bir sürüm için `T3CODE_VERSION=<ver>` (install belgesi).

Telefon: App Store ya da Google Play'den T3 Code uygulamasını kur (QR kodları Settings → About → Mobile app altında), sonra remote access belgesine göre bilgisayarına bağla.

## İlk çalıştırma

1. Bir agent'ta oturum aç: Claude Code için `claude auth login`, Codex CLI için `codex login` (README'nin örnekleri). Öbür agent'ların adımları install belgesinin "Providers" tablosunda. Kurulum ve oturum açma her zaman agent'ların çalışacağı makinede yapılır.
2. Sunucuyu başlat ve web uygulamasını aç:

```bash
t3
```

   Belirli bir proje klasöründe başlamak için `t3 ./my-project`; tarayıcı açmadan yalnız sunucu için `t3 serve`. Masaüstü uygulamasında uygulamayı açman yeter; çalışan masaüstü uygulamasında bir klasör açmak için `t3 app` (ya da `t3 app ../my-project`).
3. Settings → Providers bölümünde ortamı seç ve kullandığın agent'ları etkinleştir.
4. Proje klasörünü seçip yeni bir thread başlat, agent'ı seç ve görevi yaz.
5. Telefondan onaylamak için T3 Connect (remote access belgesi): masaüstü uygulamasında Settings → Sharing & access bölümünde oturum aç ve T3 Connect'i aç; komut satırında `t3 up` çalıştır ve yazdırdığı oturum açma bağlantısını tamamla. Telefonda aynı T3 Connect hesabıyla oturum açıp ortamı seç. Yalnız yerel ağda: `t3 up --lan` (ya da `t3 serve --lan`), sonra `t3 pair` ile QR kodu üret.

README adım adım bir "ilk görev" örneği vermiyor; akış install ve remote access belgelerinden çıkarıldı. Komut tablosu (install belgesi): `t3`, `t3 serve`, `t3 up`, `t3 service install`, `t3 update`, `t3 doctor`, `t3 uninstall`; hepsi için `t3 --help`.

## Sık takılınan yerler

- `t3` bir sunucunun zaten çalıştığını söylerse `t3 pair` ile ona bağlan ya da ayrı bir `--base-dir` ver (install belgesi).
- Agent'ın komutu sunucunun `PATH`'inde değilse (sürüm yöneticilerinde sık görülür) provider ayarlarında Binary path alanını doldur (install belgesi).
- Çalışan bir agent hazırlık denetiminde zaman aşımına uğruyorsa süreyi artırıp yeniden başlat (install belgesi):

```bash
T3CODE_CODEX_PROBE_TIMEOUT_MS=60000 T3CODE_CLAUDE_PROBE_TIMEOUT_MS=60000 t3 serve
```

- Masaüstü uygulamasında son pencereyi kapatınca yerel sunucu durur; sen yokken de erişmek için arka plan servisini kur: `t3 service install` (remote access belgesi).
- Ücretsiz T3 Connect hesabı en çok 3 bilgisayar bağlar; telefonlar ve tarayıcılar sayılmaz (remote access belgesi).
- Varsayılan ayarda T3 Connect hesabına giren her cihaz bağlanabilir. Settings → Sharing & access bölümünde "Require approval for new devices" açılırsa yeni cihaz kısa bir kodla onay ister. Eşleştirme adreslerini ve kodlarını parola gibi sakla (remote access belgesi).
- Intel Mac'te komut satırı sunucusu yalnız kaynaktan derlenir (install belgesi):

```bash
git clone https://github.com/pingdotgg/t3code
cd t3code && vp i && vp run build:desktop
node apps/server/dist/bin.mjs
```

- Ubuntu 23.10 ve üstünde sunucu tarafındaki tarayıcı sekmeleri için bir kerelik `sudo t3 browser setup` gerekir; T3 sunucusunu root olarak çalıştırma (remote access belgesi).
- README "limited review capacity" diyor: özellik istekleri önce Ideas tartışmasında onay ister; hata bildirmeden önce CONTRIBUTING.md okunmalı.

## Bağlantılar

- Repo: https://github.com/pingdotgg/t3code
- Site ve indirme: https://t3.codes · https://t3.codes/download
- Belgeler: https://github.com/pingdotgg/t3code/blob/main/docs/README.md (kurulum: docs/user/install.md, uzaktan erişim: docs/user/remote-access.md, izin kipleri, kaynak kontrol, MCP ile dış agent'lar, SSS)
- Sürümler: https://github.com/pingdotgg/t3code/releases (son sürüm v0.1.13, 26 Kasım 2026)
- Issues: https://github.com/pingdotgg/t3code/issues · Ideas: https://github.com/pingdotgg/t3code/discussions/categories/ideas · Discord: https://discord.gg/jn4EGJjrvv
- Video: Haftanın Popüler Repoları, 2–8 Kasım 2026 bölümü (listenin 1. sırası)
- Kurulum videosu (17 Aralık 2026 12:30'dan itibaren yayında): https://www.youtube.com/watch?v=P7UmUQobChA

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W45 bölümü](../bolumler/2026-W45.md) videosu için hazırlandı: https://www.youtube.com/watch?v=AkiRwaGZDZA. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
