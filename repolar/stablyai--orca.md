---
repo: stablyai/orca
url: https://github.com/stablyai/orca
lisans: MIT
surum: v1.4.293 (2026-12-06)
readme_tarihi: 2026-12-07
dogrulama: denenmedi
bolum: 2026-W49
ozet: Kendi Claude Code, Codex ya da başka CLI agent'ınla çalışan bot'ları masaüstü, telefon ve uzak makinelerden tek yerden yöneten açık kaynak agent IDE'si.
---

# orca — kurulum ve ilk örnek

> **Bu belge, README'nin 7 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Orca, agent'larını çalıştırdığın açık kaynak bir masaüstü uygulaması (README'nin deyişiyle "bots inside your agent IDE"). Kendi aboneliğinle kullandığın Claude Code ya da Codex gibi agent'ları, kendi yerel ya da uzak makinelerinde çalıştırır. README'ye göre öne çıkanlar:

- **Orca Bots:** Slack, Linear ya da GitHub'dan bir bot'a hata düzeltmesini sorarsın; iş bitince test edilmiş bir pull request bulursun. İşi Orca'da açıp inceleyebilir ya da araya girebilirsin.
- **Chat ya da terminal:** her agent'ı sohbet arayüzünde ya da ham CLI olarak çalıştırır, konuşmayı ikisi arasında bağlamı kaybetmeden taşırsın.
- **Agent'ları yönetme:** büyük bir işi tek agent'a verirsin; agent işi böler, kendi çalışma alanlarında worker agent'lar başlatır ve sonuçları sana getirir.
- **Her yerde çalışma:** uzak bir Orca sunucusu, herhangi bir SSH makinesi ya da worktree başına bir bulut sanal makinesi; dizüstü uyusa da agent'lar çalışmaya devam eder.
- **Telefon uygulaması:** agent seni beklediğinde bildirim alır, sohbetten cevap verirsin.
- Diff inceleme, satıra not bırakma, commit mesajı ve pull request taslağı, paralel worktree'ler, `orca` CLI ve plugin'ler.

README'ye göre terminalde çalışan her CLI agent Orca'da çalışır (Claude Code, Codex, Grok, Cursor, GitHub Copilot, OpenCode, Amp, Antigravity, Pi, Hermes Agent, Devin, Goose, Cline, Kiro, Qwen Code ve daha fazlası). Lisansı MIT.

## Gereksinimler

- macOS (Apple Silicon ya da Intel), Windows ya da Linux: masaüstü uygulaması. Telefon için iOS ve Android uygulaması var; masaüstü uygulamasıyla eşleştirilir.
- Kurulu ve kullanıma hazır en az bir CLI agent (Claude Code, Codex vb.). Orca agent'ları kendi aboneliğinle çalıştırır; agent'ın kendi kurulumu ve oturum açması Orca'nın dışında yapılır.
- Homebrew ile kurulum için macOS'ta Homebrew, Arch Linux'ta AUR yardımcısı (`yay`).
- Orca anonim kullanım verisi topluyor; neyin toplandığı ve nasıl kapatılacağı README'nin bağlantı verdiği privacy & telemetry belgesinde.

## Kurulum

Masaüstü uygulaması: https://orca.dev/download adresinden indir ya da doğrudan bir derlemeyi al (README'deki bağlantılar): macOS Apple Silicon `.dmg`, macOS Intel `.dmg`, Windows `.exe`, Linux AppImage; hepsi https://github.com/stablyai/orca/releases/latest altında.

Paket yöneticisiyle (README'deki blok olduğu gibi):

```bash
# macOS (Homebrew)
# Always use the full name; bare `orca` is an unrelated Plotly cask.
brew install --cask stablyai/orca/orca
# Upgrade an existing install
brew upgrade --cask stablyai/orca/orca
# Release candidates (conflicts with the stable cask; uninstall it first)
brew install --cask stablyai/orca/orca@rc

# Arch Linux (AUR) — or stably-orca-git to build from source
yay -S stably-orca-bin
```

Telefon: iOS'ta App Store, Android'de Google Play ya da Releases sayfasındaki APK (README'de APK 0.0.73; kurulum rehberi https://orca.dev/docs/android-apk). Sonra uygulamayı masaüstü uygulamasıyla eşleştir.

Kaynaktan çalıştırmak ya da katkı vermek için README yalnız `.github/CONTRIBUTING.md` belgesine yönlendiriyor; komutları orada.

## İlk çalıştırma

README adım adım bir ilk görev örneği vermiyor; her özelliğin ayrıntısı orca.dev belgelerinde. README'deki anlatıma göre akış şöyle:

1. Masaüstü uygulamasını aç ve kullandığın CLI agent'ı (örneğin Claude Code ya da Codex) seç.
2. Agent'ı sohbet arayüzünde ya da ham CLI olarak çalıştır; konuşmayı istediğinde ikisi arasında taşı.
3. Agent'ın yaptığı değişikliklerin diff'ini incele, değişen satırlara not bırak ve geri bildirimi agent'a gönder; commit mesajı ve pull request taslağını diff'ten hazırlat.
4. İstersen işi uzak bir makinede çalıştır (Remote Orca Server, SSH makinesi ya da worktree başına bulut sanal makinesi): https://orca.dev/docs/ways-to-run
5. Bot'ları Slack, Linear ya da GitHub'dan kullanmak için: https://orca.dev/docs/bots (güvenlik notları: https://orca.dev/docs/bots/security)

## Sık takılınan yerler

- Homebrew'da paketin tam adını yaz: README'ye göre yalnız `orca` yazınca Plotly'nin ilgisiz bir paketi kurulur (`brew install --cask stablyai/orca/orca`).
- Release candidate paketi (`orca@rc`) kararlı paketle çakışır; README'ye göre önce kararlı olanı kaldır.

## Bağlantılar

- Repo: https://github.com/stablyai/orca
- Site ve indirme: https://orca.dev · https://orca.dev/download
- Belgeler: https://orca.dev/docs/ways-to-run (çalışma yerleri) · https://orca.dev/docs/bots (bot'lar) · https://orca.dev/docs/cli/overview (Orca CLI) · https://orca.dev/docs/telemetry (kullanım verisi ve kapatma)
- Plugin'ler: https://orca.dev/plugins
- Sürümler: https://github.com/stablyai/orca/releases (son sürüm v1.4.293, 6 Aralık 2026)
- Issues: https://github.com/stablyai/orca/issues · Discord: https://discord.gg/fzjDKHxv8Q
- Video: Haftanın Popüler Repoları, 30 Kasım – 6 Aralık 2026 bölümü (listenin 1. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49 bölümü](../bolumler/2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Y82whhqAo7k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
