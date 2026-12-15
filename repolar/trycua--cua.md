---
repo: trycua/cua
url: https://github.com/trycua/cua
lisans: MIT
surum: cua-spaces-v0.41.71 (2026-12-11)
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: 2026-W50
ozet: Agent'lara tam masaüstü veren Cua Spaces uygulamasını, masaüstü uygulamalarını süren Cua Driver'ı, Lume sanal makinelerini ve sandbox SDK'sını bir arada sunan computer-use araç seti.
---

# Cua — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README'de "Install" ya da "Getting started" adlı tek bir kurulum bölümü yok; her parçanın kurulum komutu kendi başlığının altında veriliyor ve ayrıntılı adımlar cua.ai/docs altındaki quickstart sayfalarına bırakılmış. Aşağıdaki komutlar bu başlıklardan olduğu gibi alındı.

## Ne işe yarar

Cua, AI agent'larının bilgisayar kullanması (computer-use) için bir araç seti. Repoda birkaç ayrı parça var:

- **Cua Spaces**: agent'lara tam bir masaüstü veren masaüstü uygulaması. Her masaüstü bir "Space": Mac'inde yerel kurulan bir macOS sanal makinesi ya da bir Linux veya Omarchy imajı. Space'ler kendi Mac'inde, sahip olduğun başka bilgisayarlarda ya da kendi bulut hesabında (AWS, Google Cloud, Modal) çalışır. Oturum açılmış bir uygulamayı (Chrome, Slack gibi) Space'e "teleport" edebilir, agent'la aynı masaüstünde ayrı imleçlerle çalışabilirsin.
- **Cua Driver**: agent'ın macOS, Windows ve Linux'ta masaüstü uygulamalarını ve tarayıcıları incelemesi ve kullanması için araçlar; CLI, MCP ya da SDK ile bağlanır. Spaces ya da sanal makine gerektirmez.
- **Lume**: Apple Silicon'da Apple'ın Virtualization.Framework'üyle yerel macOS ve Linux sanal makineleri.
- **Cua SDK ve `cua` komutu**: yerel sanal makineler ve container'lar için tek SDK (Python, TypeScript, Rust).
- **CUA-S1**: form doldurma gibi kısa kararlar için küçük, özel modeller (erken araştırma sürümü).
- **Cua Bench**: computer-use görevleri kurup agent'ları değerlendirmek için.

Kendi agent'ını ve modelini getirirsin; Cua bilgisayarı ve otomasyon araçlarını sağlar.

## Gereksinimler

- Cua Spaces uygulaması: macOS 26 ya da üstü.
- Cua Driver: macOS, Linux ya da Windows; izinler ve agent bağlantısı quickstart sayfasında anlatılıyor.
- Lume: Apple Silicon'lu Mac.
- Cua Bench: Python 3.12 ya da 3.13 ve uv.
- Lisans (README): repo büyük ölçüde MIT, ama Cua Spaces uygulaması ve parçaları (cua-spacesd, Cua Keyvault, teleport vb.) FSL-1.1-MIT lisanslı "kaynağı açık" yazılım; her sürüm iki yıl sonra MIT olur. Spaces bireyler için ücretsiz; Pro ve Teams planları ücretli (fiyatlar cua.ai/pricing sayfasında).

## Kurulum

Cua Spaces ve `cua` komutu (macOS'ta kurucu varsayılan olarak Spaces uygulamasını seçer ve `cua` komutunu ekler):

```sh
curl -fsSL https://cua.ai/install.sh | sh
```

Windows'ta PowerShell ile `cua` komutu:

```powershell
irm https://cua.ai/install.ps1 | iex
```

README'ye göre kurucu önce Cua Spaces'in ne olduğunu anlatır; `cua` komutu her zaman kurulur, Spaces uygulaması (varsayılan açık) ve Cua Driver (varsayılan kapalı) için seçim sorar. Ardından `cua auth login` çalışır: oturum açtırır ve Claude Code, Codex, Cursor gibi coding agent'larını kurmayı önerir. Cua Driver'ı eklemek için `sh -s -- --select cua-driver`, yalnız onu kurmak için `--only cua-driver` (kurucu seçenekleri scripts/install/README.md belgesinde). Spaces için imzalı `.dmg` ve `.pkg` dosyaları da Releases sayfasında.

Yalnız Cua Driver, macOS ve Linux:

```sh
/bin/bash -c "$(curl -fsSL https://cua.ai/driver/install.sh)"
```

Windows (PowerShell):

```powershell
irm https://cua.ai/driver/install.ps1 | iex
```

Lume:

```bash
/bin/bash -c "$(curl -fsSL https://cua.ai/lume/install.sh)"
```

Cua Bench:

```bash
uv tool install 'cua-bench[browser]'
uv tool run --from 'cua-bench[browser]' playwright install chromium
```

SDK paketleri (README): Python için `pip install cua`, TypeScript için `@trycua/cua`, Rust için `cua-sdk`.

## İlk çalıştırma

`cua` komutuyla yerel bir sandbox aç, içinde komut çalıştır, ekran görüntüsü al ve sil (README'nin örneği; ilk kullanımda bir gVisor container'ı hazırlanır):

```sh
cua sb create ubuntu --name dev          # a gVisor container, set up on first use
cua sb exec dev uname -a
cua sb screenshot dev
cua sb rm dev
```

Aynı sandbox Python'dan:

```python
from cua_sandbox import Image, Sandbox

async with Sandbox.ephemeral(Image.linux(), local=True) as sb:
    print((await sb.shell.run("uname -a")).stdout)
```

Öbür parçalar için README'nin "ilk sonuç" önerileri (adımları quickstart sayfalarında):

- Cua Driver: agent'ını bağla, Calculator'da 6 × 7'yi hesaplamasını iste ve ekranda 42 yazdığını doğrulamasını söyle.
- Lume: Apple'ın geri yükleme imajından boş bir macOS Tahoe sanal makinesi kur, başlat ve SSH ile bağlan.
- Cua Bench: küçük bir görev oluştur, örnek çözümünü çalıştır ve değerlendiricinin `1.0` ödül verdiğini doğrula; sanal makine, Docker ya da model API anahtarı gerekmez.
- Cua Spaces: uygulamayı kur ve ilk Space'ini aç (Spaces quickstart).

## Sık takılınan yerler

- README'nin uyarısı: eski `cuabot` npm paketini çalıştırma; bilinen güvenlik sorunları var. Kuruluysa durdurup kaldır, yerine Cua Driver ya da `cua` komutunu kullan. `cua-computer`, `cua-agent`, `lumier` gibi eski paketler de artık bakım almıyor; yerlerine ne kullanılacağı README'deki "Deprecated packages" tablosunda.
- Cua Driver'a ek olarak kurulan isteğe bağlı `cua-perception` uzantısı MIT değil, AGPL-3.0 parçalar içeriyor; dağıtmadan ya da sunucuda sunmadan önce README'nin bağladığı üçüncü taraf notlarını oku.
- Cua Driver, uygun olduğunda imlecini oynatmadan ve odağı almadan arka planda çalışır; hangi uygulama ve platformda mümkün olduğu "platform support" sayfasında.
- `cua host setup`, bilgisayarını port yönlendirmesi olmadan cua.ai aktarma sunucusu üzerinden erişilebilir yapar; yalnız gerçekten istiyorsan çalıştır.

## Bağlantılar

- Repo: https://github.com/trycua/cua
- Belgeler: https://cua.ai/docs · Spaces quickstart: https://cua.ai/docs/spaces/quickstart · Cua Driver quickstart: https://cua.ai/docs/cua-driver/quickstart · Lume quickstart: https://cua.ai/docs/lume/quickstart · SDK quickstart: https://cua.ai/docs/cua-sdk/quickstart · Cua Bench quickstart: https://cua.ai/docs/cua-bench/quickstart
- Agent bağlantıları (Claude Code, Codex, Cursor…): https://cua.ai/docs/cua-driver/guides/connect-your-agent
- Fiyatlar: https://cua.ai/pricing
- Sürümler: https://github.com/trycua/cua/releases (son sürüm cua-spaces-v0.41.71, 11 Aralık 2026)
- Issues: https://github.com/trycua/cua/issues · Discord: https://discord.com/invite/mVnXXpdE85
- Video: Haftanın Popüler Repoları, 7–13 Aralık 2026 Pazartesi bölümü (listenin 2. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50 bölümü](../bolumler/2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=uBaBwABImDU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
