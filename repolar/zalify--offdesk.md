---
repo: zalify/offdesk
url: https://github.com/zalify/offdesk
lisans: MIT
surum: v2026.1229.0 (2026-12-29)
readme_tarihi: 2026-12-27
dogrulama: denenmedi
bolum: 2026-W53-2
ozet: Claude Code, Codex ve Antigravity agent'larını kendi bilgisayarında bir ekip gibi çalıştırıp telefondan yönetmeni sağlayan açık kaynak uygulama.
---

# Offdesk — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulum betiğinin ayrıntıları reponun docs/self-hosting.md belgesinden (30 Aralık 2026'da okundu).

## Ne işe yarar

Offdesk, kendi bilgisayarlarında bir agent ekibi çalıştırıyor. Her agent'ın bir rolü, kuralları ve belleği var; işi zaten kurduğun Claude Code, Codex ya da Antigravity ile, kendi aboneliğinle yapıyor. Agent'lar birbirine iş devrediyor; belge, tablo ve çizim alanı üretiyor. Hepsini bilgisayardan ya da telefondan açıyorsun. Yerel ağda hesap gerekmiyor. Lisansı MIT; Offdesk Cloud ayrı ve kapalı kaynaklı bir hizmet, uygulama onsuz da çalışıyor.

## Gereksinimler

- Açık kalan bir bilgisayar: macOS, Linux ya da Windows (Windows 10 1809 ve üstü ya da 11).
- Kurulu ve oturum açılmış en az bir coding agent: Claude Code, Codex ya da Antigravity.
- Linux'ta ana sunucu (Hub) için tmux.
- Telefon için iPhone'da TestFlight, Android'de APK.

## Kurulum

Masaüstü uygulaması:

- macOS: https://offdesk.so/mac
- Windows: https://offdesk.so/windows (yalnız istemci; Hub için aşağıdaki PowerShell satırı)
- Linux: https://offdesk.so/linux

Masaüstü uygulaması olmadan, NAS ya da ekransız sunucuda:

```bash
# macOS, Linux
curl -fsSL https://offdesk.so/install | sh
```

```powershell
# Windows 10 1809+ and 11, no WSL
irm https://offdesk.so/install.ps1 | iex
```

Betik Hub'ı, node'u ve komut satırı aracını kuruyor, bunları servis olarak başlatıyor, bilgisayarı kaydediyor ve QR kodlu bir oturum açma bağlantısı yazdırıyor.

## İlk çalıştırma

1. Offdesk'i açık kalacak bilgisayara kur.
2. Bir agent oluştur: adı, rolü ve kuralları.
3. QR kodunu telefonunla tara ve sohbetten ilk görevi yaz.

Bağlantıyı ve kodu yeniden görmek için (self-hosting belgesi):

```bash
offdesk-hub link
```

Terminalden yeni bir agent başlatıp izlemek için README'nin örneği:

```bash
# Start an engine in a new terminal and follow it
offdesk start studio --agent codex --cwd ~/work/app --prompt "Fix the failing tests"
offdesk runs --waiting
```

## Sık takılınan yerler

- Oturum açma bağlantısı elinde olan herkesi içeri alıyor; ortak ekranda gösterme.
- Tam yetkili token, kayıtlı her bilgisayarda komut çalıştırabilmek demek; SSH özel anahtarı gibi sakla.
- Agent'lar senin kullanıcınla ve izinlerinle çalışıyor. Offdesk varsayılan olarak ayrı bir sandbox eklemiyor.
- Ağının dışından bağlanmadan önce docs/setup-public.md belgesini oku. README şifrelemenin bağımsız denetimden geçmediğini belirtiyor.

## Bağlantılar

- Repo: https://github.com/zalify/offdesk
- Site: https://offdesk.so
- Kendi sunucunda kurulum: https://github.com/zalify/offdesk/blob/main/docs/self-hosting.md
- Yerel ağ: https://github.com/zalify/offdesk/blob/main/docs/setup-lan.md
- Komut satırı: https://github.com/zalify/offdesk/blob/main/docs/cli.md

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-2 bölümü](../bolumler/2026-W53-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Yn4V899kyTY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
