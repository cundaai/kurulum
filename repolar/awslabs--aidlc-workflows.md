---
repo: awslabs/aidlc-workflows
url: https://github.com/awslabs/aidlc-workflows
lisans: MIT-0
surum: v2.12.0 (2026-12-09)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: 2026-W52
ozet: Coding agent'lara gereksinimden teste kadar onay adımlı bir geliştirme süreci ekleyen AWS Labs aracı.
---

# aidlc-workflows — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

AI-DLC (AI-Driven Development Life Cycle), yapay zekâ kodlama araçlarını adımları belli bir yazılım sürecine sokar. Gereksinimler, kararlar, kod ve testler tek bir denetlenebilir akışta tutulur; agent eksik kararları sorar ve onay noktalarında durur. README'ye göre 5 aşama, 33 adım, 14 agent ve 11 iş akışı profili var. Claude Code, Kiro, Codex CLI, Cursor, opencode ve GitHub Copilot ile çalışır. Lisansı MIT-0.

## Gereksinimler

- macOS, Linux, WSL ya da Windows (PowerShell).
- Desteklenen araçlardan biri kurulu ve oturumu açık. README'nin verdiği en düşük sürümler: Codex CLI 0.145.0, opencode 1.18.29, GitHub Copilot CLI 1.0.74, Kiro IDE 1.1.70.
- Bun ya da Node.js gerekmez; yalnız elle kopyalama yolunda Bun gerekir.

## Kurulum

macOS, Linux ya da WSL:

```bash
curl -fsSL https://github.com/awslabs/aidlc-workflows/releases/latest/download/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://github.com/awslabs/aidlc-workflows/releases/latest/download/install.ps1 | iex
```

Sonra proje klasöründe kullandığın aracı seç:

```bash
cd /path/to/your-project
aidlc config --harness claude
aidlc doctor
```

`claude` yerine `kiro`, `kiro-v2`, `codex`, `cursor`, `opencode` ya da `copilot` yazılabilir.

## İlk çalıştırma

Aracını bu projede aç ve işi tarif et:

```text
/aidlc Build a REST API for inventory management
```

Codex CLI'da `/aidlc` yerine `$aidlc` yazılır. Kiro IDE'de önce sohbet panelinden **aidlc** agent'ı seçilir. AI-DLC isteğe uygun iş akışını seçer, eksik kararları sorar ve onay noktalarında bekler.

## Sık takılınan yerler

- `aidlc` komutu bulunamıyorsa yeni bir terminal aç; macOS, Linux ve WSL'de kurulumun yazdığı PATH yönergesini uygula.
- Windows'ta kurulumu normal PowerShell penceresinde çalıştır; yönetici penceresi uyarı verir.
- Kiro IDE klasöre güvenip güvenmediğini sorar. Yalnız kendi projende ya da incelediğin projede güven, çünkü klasördeki hook'lar bilgisayarında komut çalıştırabilir.
- README, üretilen çıktıyı ve maliyeti uygulamadan önce gözden geçirmeni istiyor.

## Bağlantılar

- Repo: https://github.com/awslabs/aidlc-workflows
- Belgeler: https://awslabs.github.io/aidlc-workflows/
- Başlangıç rehberi: https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/01-getting-started.md
- Sürümler: https://github.com/awslabs/aidlc-workflows/releases

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52 bölümü](../bolumler/2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=6VXiO5Xqcy4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
