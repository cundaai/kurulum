---
repo: agentverse-os/AgentVerse-OS
url: https://github.com/agentverse-os/AgentVerse-OS
lisans: Apache-2.0
surum: sürüm etiketi yok (README'deki paket v0.2.0)
readme_tarihi: 2026-11-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-09-4
ozet: Tek sunucuda çalışan, tarayıcıdan her cihazla kullanılan, her projeye VS Code ve AI agent'lı ayrı container veren kişisel bulut işletim sistemi.
---

# AgentVerse OS — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

AgentVerse OS, bir geliştirici ve AI agent'ları için tek sunucuda çalışan kişisel bir bulut işletim sistemidir. Temiz bir Ubuntu'ya tek komutla kurulur; sonrası tarayıcıda: pencereli bir masaüstü, her proje için kendi container'ı (içinde VS Code ve Claude Code, Codex, Gemini CLI, pi, Antigravity CLI, Oh My Pi), kendi barındırabileceğin uygulamalar mağazası, yedekleme ve güncelleme. Aynı masaüstü dizüstünde, tablette ve telefonda açılır; agent karar beklediğinde telefona bildirim gelir. Sunucu internete açılmaz, erişim Tailscale üzerindendir. README'ye göre proje alfa aşamasında, tek kişilik kişisel sunucu olarak çalışıyor; kullanıcı hesapları ve izinler henüz yok. Lisansı Apache-2.0.

## Gereksinimler

- Temiz bir Ubuntu 22.04 ve üstü (26.04'te denenmiş), en az 8 GB RAM.
- Tercihen ZFS için ayrı bir disk.
- Bir Tailscale hesabı.
- Kaynaktan derlemek için Node.js/npm ve Rust (cargo).

## Kurulum

Hazır paketten (derleme yok):

```bash
curl -LO https://github.com/agentverse-os/AgentVerse-OS/releases/download/v0.2.0/agentverse-os-0.2.0-x86_64.tar.gz
mkdir agentverse-os && tar xzf agentverse-os-0.2.0-x86_64.tar.gz -C agentverse-os && cd agentverse-os
sudo DISKS="/dev/disk/by-id/<disk for ZFS>" bootstrap/install.sh
```

`<disk for ZFS>` yerine ZFS'e ayıracağın diskin kimliğini yaz. Kaynaktan derleme adımları README'nin "Quick start" bölümünde.

Kurulum adım adım ilerler: sunucu denetimleri, ZFS, Docker ve Incus, Tailscale (düğümü onaylaman için bağlantı ve QR kod gösterir, onayını bekler, MagicDNS ve HTTPS sertifikalarını denetler), Coder, Komodo ve öbür bileşenler; sonunda adresleri özetler.

## İlk çalıştırma

Kurulum bitince tarayıcıda `https://<node>.<tailnet>.ts.net/` adresini aç; ilk açılış sihirbazı kurulumu tarayıcıda tamamlar. Güncellemeler Updates penceresinden ya da şu komutla gelir:

```bash
sudo agentverse-update
```

## Sık takılınan yerler

- Proje alfa aşamasında; README'nin "Status" bölümü neyin bitip neyin bitmediğini yazıyor.
- Tailscale adımında düğümü onaylamadan kurulum ilerlemez.

## Bağlantılar

- Repo: https://github.com/agentverse-os/AgentVerse-OS
- Sürümler: https://github.com/agentverse-os/AgentVerse-OS/releases
- Issues: https://github.com/agentverse-os/AgentVerse-OS/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-09-4 videosu için hazırlandı: https://www.youtube.com/shorts/ek0x8t5gGZ0. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
