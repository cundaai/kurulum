---
repo: openclaw/openclaw
url: https://github.com/openclaw/openclaw
lisans: MIT
surum: v2026.12.4 (2026-12-07)
readme_tarihi: 2026-11-27
dogrulama: denenmedi
bolum: trend-short/t2026-12-07-9
ozet: Kendi bilgisayarında çalışan, WhatsApp, Telegram, Slack, Discord gibi zaten kullandığın sohbet kanallarından konuşup iş yaptırdığın açık kaynak AI asistanı.
---

# OpenClaw — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenClaw, kendi bilgisayarında çalışan açık kaynak bir AI asistanı. README'ye göre seni zaten kullandığın kanallarda karşılar: Discord, iMessage, Slack, Teams, Telegram, WhatsApp ve 20'den fazla başka servis; ayrıca macOS, iOS, Android, Windows ve Linux için uygulamaları var. Merkezde bir Gateway çalışır: oturumları, araçları, olayları ve kanal bağlantılarını yönetir; Control UI, CLI ve TUI buna bağlanır. Aynı Gateway dizüstünde kişisel asistan olarak ya da birden çok kişinin kullandığı ortak asistan olarak çalışır, fark yalnız ayardadır. Durum, hafıza ve kimlik bilgileri senin donanımında kalır. Modeller ve agent harness'leri (Claude, Codex, yerel modeller) plugin olarak takılıp değiştirilir; tools, skills ve plugins ile yetenek eklenir. Proje bağımsız bir vakıf (OpenClaw Foundation) tarafından yürütülüyor; README'ye göre ücretli katmanı, barındırılan servisi ya da token'ı yok. Lisansı MIT.

## Gereksinimler

- macOS, Linux (WSL2 dahil) ya da Windows. Kurulum betiği gerekirse uygun Node.js sürümünü kendisi kurar.
- Node.js'i kendin yönetiyorsan: Node 24.x'te 24.16.0 ve üstü ya da 26.1.0 ve üstü (README güvenlik için 24.22.1+ / 26.12.1+ sürümlerini şiddetle öneriyor).
- Kullanacağın model sağlayıcısına erişim (barındırılan ya da yerel model); onboarding sihirbazı model erişimini denetler.
- Sohbet kanallarına bağlanmak için ilgili servisin hesabı; kanal kurulumu getting started kılavuzunda.

## Kurulum

macOS / Linux / WSL2:

```bash
# macOS / Linux / WSL2
curl -fsSL https://openclaw.ai/install.sh | bash
```

Windows PowerShell:

```powershell
# Windows PowerShell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

Node.js'i zaten yönetiyorsan yayımlanan paketi kur:

```bash
npm install -g openclaw@latest --allow-scripts=openclaw
```

Bu komut npm 12 ya da npm 11.16 ve üstü için; npm 11.15 ve öncesinde `--allow-scripts=openclaw` kısmını çıkar. Docker, Nix ve diğer kurulum yolları kurulum kılavuzunda: https://docs.openclaw.ai/install

## İlk çalıştırma

1. Yeni kurulumda kurulum betikleri onboarding sihirbazını kendiliğinden başlatır; açılan sihirbazı tamamla. Paketi npm, pnpm ya da Bun ile doğrudan kurduysan sihirbazı kendin başlat:

```bash
openclaw onboard --install-daemon
```

   Onboarding model erişimini doğrular, çalışma alanını oluşturur ve Gateway'i yapılandırır.
2. Onboarding bitince Gateway'in durumuna bak ve Control UI'ı aç:

```bash
openclaw gateway status
openclaw dashboard
```

3. Control UI'da asistana bir mesaj gönder; cevap geliyorsa kurulum çalışıyor demektir.
4. WhatsApp, Telegram gibi kanalları bağlamak için getting started kılavuzuna ve Channels belgesine geç.

## Sık takılınan yerler

- Gelen mesajları güvenilmez girdi say. Doğrudan mesaj alan kanallar tanımadığın göndericiyi varsayılan olarak eşleştirme isteğine düşürür; isteği onaylamak için README'nin komutu: `openclaw pairing approve <channel> <code>`.
- Ayrıca sandbox kurmadıysan ana oturumda araçlar doğrudan senin bilgisayarında çalışır. Başka kullanıcıları bağlamadan ya da Gateway'i dışarı açmadan önce README güvenlik, exposure runbook ve sandboxing belgelerini okumanı istiyor.
- Günlük güncelleme denetimi varsayılan olarak açık; vakfın güncelleme servisi sürüm ve platform bilgisini kaydeder, istekten yaklaşık konum çıkarır. Gateway'in güncelleme telemetrisini ve otomatik güncellemeyi kapatmak için ayarda `update.checkOnStart: false` (README). Anonim özellik istatistikleri isteğe bağlı.
- Kaynaktan çalıştıracaksan repo bir pnpm workspace; kök klasörde düz `npm install` desteklenmiyor (README "Development" bölümü: `pnpm install`, `pnpm build`, `pnpm ui:build`).

## Bağlantılar

- Repo: https://github.com/openclaw/openclaw
- Site: https://openclaw.ai · Belgeler: https://docs.openclaw.ai
- Başlangıç kılavuzu (kanal kurulumu ve sorun giderme): https://docs.openclaw.ai/start/getting-started
- Kurulum kılavuzu: https://docs.openclaw.ai/install
- Güvenlik: https://docs.openclaw.ai/gateway/security · Sandboxing: https://docs.openclaw.ai/gateway/sandboxing
- Kanallar: https://docs.openclaw.ai/channels · Skill ve plugin paylaşımı: https://clawhub.ai
- Sürümler: https://github.com/openclaw/openclaw/releases (son sürüm v2026.12.4, 7 Aralık 2026)
- Issues: https://github.com/openclaw/openclaw/issues/new/choose · Destek: https://community.openclaw.ai

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-07-9 videosu için hazırlandı: https://www.youtube.com/shorts/r_tsRhGI7vY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
