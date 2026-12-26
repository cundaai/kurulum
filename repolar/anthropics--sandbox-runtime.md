---
repo: anthropics/sandbox-runtime
url: https://github.com/anthropics/sandbox-runtime
lisans: Apache-2.0
surum: v0.0.84 (2026-12-18)
readme_tarihi: 2026-12-16
dogrulama: denenmedi
bolum: 2026-W52-3
ozet: Bir komutun, agent'ın ya da MCP sunucusunun hangi dosyalara ve hangi sitelere erişebileceğini container kurmadan sınırlayan araç.
---

# Sandbox Runtime (srt) — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

`srt`, önüne yazıldığı komutu işletim sistemi düzeyinde sınırlıyor: komut yalnız izin verdiğin klasörlere yazabiliyor ve yalnız izin verdiğin alan adlarına bağlanabiliyor. Container gerekmiyor; macOS'ta `sandbox-exec`, Linux'ta `bubblewrap` kullanıyor, ağ trafiğini de bir proxy'den geçirip süzüyor. Agent'ları, yerel MCP sunucularını ve shell komutlarını kısıtlamak için düşünülmüş. Anthropic bunu Claude Code için geliştirmiş; README araştırma önizlemesi (beta) olduğunu, API ve ayar biçiminin değişebileceğini söylüyor. Lisansı Apache-2.0.

## Gereksinimler

- Node.js ve npm.
- macOS: ek bağımlılık yok.
- Linux: `bubblewrap`, `socat` ve `ripgrep`. Ubuntu/Debian'da:

```bash
apt-get install bubblewrap
apt-get install socat
apt-get install ripgrep
```

- Windows: destek alfa düzeyinde; bir kerelik yönetici onaylı kurulum adımı gerekiyor (aşağıda).

## Kurulum

```bash
npm install -g @anthropic-ai/sandbox-runtime
```

Yalnız Windows'ta, makine başına bir kez:

```powershell
npx @anthropic-ai/sandbox-runtime windows-install
```

Bu adım ayrı bir yerel kullanıcı hesabı ve ağ süzgeci kurar, kullanıcı profilini de (kimlik bilgisi depoları hariç) sandbox'taki komutlara okunur yapar. Çalıştırmadan önce README'nin Windows bölümünü oku. Geri almak için: `npx @anthropic-ai/sandbox-runtime windows-uninstall`.

## İlk çalıştırma

1. Bir komutu sandbox içinde çalıştır:

```bash
srt echo "hello world"
```

2. Ayar dosyası yokken ağ erişimi tamamen kapalıdır, varsayılan yazma yolları dışına yazılamaz, okuma ise serbesttir. İzinleri `~/.srt-settings.json` dosyasında ver. README'nin GitHub'a izin veren örneği:

```json
{
  "network": {
    "allowedDomains": [
      "github.com",
      "*.github.com",
      "lfs.github.com",
      "api.github.com"
    ],
    "deniedDomains": []
  },
  "filesystem": {
    "denyRead": [],
    "allowWrite": ["."],
    "denyWrite": []
  }
}
```

3. Başka bir ayar dosyasıyla çalıştırmak için:

```bash
srt --settings /path/to/srt-settings.json npm install
```

4. Bir MCP sunucusunu sınırlamak için `.mcp.json` dosyasında komutu `srt` yap, asıl komutu argümanlara taşı:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "srt",
      "args": ["npx", "-y", "@modelcontextprotocol/server-filesystem"]
    }
  }
}
```

## Sık takılınan yerler

- Okuma varsayılan olarak serbest. `~/.ssh` gibi klasörleri kapatmak için `filesystem.denyRead` listesine kendin ekle.
- Ayar dosyası varsa ama boş ya da bozuksa `srt` varsayılana dönmez, hata verip çıkar.
- Jest çalıştırırken `--no-watchman` ekle: `srt "jest --no-watchman"`.
- Ubuntu 24.04 ve üstünde AppArmor kısıtı `bubblewrap`'i engelleyebilir. README iki yol veriyor: kısıtı `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` ile bütün sistemde kapatmak ya da yalnız ilgili programlara izin veren bir AppArmor profili eklemek. İkincisi daha dar kapsamlı.
- `github.com` gibi geniş alan adlarına izin vermek veri sızdırmaya açık kapı bırakabilir (README uyarısı). `/var/run/docker.sock` için izin vermek de sandbox'ı fiilen etkisiz kılar.
- `srt`'yi yazma izni verdiğin proje klasörünün içine değil, dışına kur; yoksa sandbox'taki komut onu değiştirebilir.

## Bağlantılar

- Repo: https://github.com/anthropics/sandbox-runtime
- Sürümler: https://github.com/anthropics/sandbox-runtime/releases (son sürüm v0.0.84, 18 Aralık 2026)
- Claude Code sandbox belgesi: https://docs.claude.com/en/docs/claude-code/sandboxing
- Issues: https://github.com/anthropics/sandbox-runtime/issues
- Video: Haftanın Popüler Repoları, 23–25 Aralık 2026 bölümü (listenin 2. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-3 bölümü](../bolumler/2026-W52-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=fX9iKjDZyYU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
