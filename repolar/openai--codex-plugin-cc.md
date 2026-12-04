---
repo: openai/codex-plugin-cc
url: https://github.com/openai/codex-plugin-cc
lisans: Apache-2.0
surum: v1.0.6 (2026-07-08)
readme_tarihi: 2026-06-23
dogrulama: denenmedi
bolum: 2026-W49-3
ozet: Claude Code içinden OpenAI Codex'e kod incelemesi yaptırmayı ve görev devretmeyi sağlayan resmî plugin.
---

# codex-plugin-cc — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Haziran 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenAI'ın Claude Code için yazdığı plugin: Claude Code'dan çıkmadan Codex'e kod incelemesi yaptırırsın ya da bir işi Codex'e devredersin. Gelen slash komutları:

- `/codex:review`: değişikliklerin üzerinde salt okunur, normal bir Codex incelemesi (Codex içindeki `/review` ile aynı kalite).
- `/codex:adversarial-review`: seçilen tasarımı ve varsayımları sorgulayan, odak metni verilebilen inceleme.
- `/codex:rescue`: bir görevi `codex:codex-rescue` subagent'ı üzerinden Codex'e verir (hata araştırma, düzeltme deneme, önceki görevi sürdürme).
- `/codex:transfer`: Claude Code oturumunu Codex'te devam edilebilecek bir thread'e çevirir.
- `/codex:status`, `/codex:result`, `/codex:cancel`: arka planda çalışan işleri izleme, sonucu okuma ve iptal.

Plugin ayrı bir Codex çalıştırmaz; aynı makinedeki Codex CLI'ı, aynı oturum bilgisini ve aynı repo checkout'unu kullanır. Lisansı Apache-2.0.

## Gereksinimler

- ChatGPT aboneliği (ücretsiz plan dahil) ya da OpenAI API anahtarı. Kullanım Codex kullanım sınırlarından düşer.
- Node.js 18.18 ya da üstü.
- Claude Code (komutlar Claude Code içinde yazılır).
- Codex CLI: yoksa `/codex:setup` npm varsa kurmayı teklif eder.

## Kurulum

Claude Code içinde marketplace'i ekle:

```bash
/plugin marketplace add openai/codex-plugin-cc
```

Plugin'i kur:

```bash
/plugin install codex@openai-codex
```

Plugin'leri yeniden yükle:

```bash
/reload-plugins
```

Sonra çalıştır:

```bash
/codex:setup
```

`/codex:setup` Codex'in hazır olup olmadığını söyler; Codex eksikse ve npm varsa kurmayı teklif eder. Codex'i kendin kurmak istersen:

```bash
npm install -g @openai/codex
```

Codex kurulu ama oturum açılmamışsa:

```bash
!codex login
```

Kurulumdan sonra slash komutlarını ve `/agents` içinde `codex:codex-rescue` subagent'ını görmelisin.

## İlk çalıştırma

README'nin önerdiği basit ilk deneme: incelemeyi arka planda başlat, durumuna bak, sonucu oku.

```bash
/codex:review --background
/codex:status
/codex:result
```

Bir dala göre inceleme için `/codex:review --base main`. Bir işi Codex'e vermek için örneğin:

```bash
/codex:rescue investigate why the tests started failing
```

Varsayılan modeli ya da reasoning effort'u değiştirmek için `~/.codex/config.toml` (kullanıcı) ya da projede `.codex/config.toml` dosyasına README'deki örnek:

```toml
model = "gpt-5.4-mini"
model_reasoning_effort = "high"
```

Proje düzeyindeki ayar yalnız proje güvenilir (trusted) olarak işaretliyse okunur.

## Sık takılınan yerler

- Çok dosyalı değişikliklerde inceleme uzun sürebilir; README arka planda (`--background`) çalıştırmayı öneriyor.
- Review gate (`/codex:setup --enable-review-gate`) her Claude yanıtından sonra Codex incelemesi çalıştırır; README uyarıyor: uzun bir Claude/Codex döngüsü oluşturup kullanım sınırını hızla bitirebilir, yalnız oturumu izlerken aç. Kapatmak için `/codex:setup --disable-review-gate`.
- `/codex:transfer` için kaynak dosya `~/.claude/projects` altında olmalı; oturum içe aktarmayı desteklemeyen eski Codex sürümleri önce güncellenmeli.

## Bağlantılar

- Repo: https://github.com/openai/codex-plugin-cc
- Sürümler: https://github.com/openai/codex-plugin-cc/releases (son sürüm v1.0.6, 8 Temmuz 2026)
- Codex kullanım ve fiyat: https://developers.openai.com/codex/pricing
- Codex CLI: https://developers.openai.com/codex/cli/ · Ayar başvurusu: https://developers.openai.com/codex/config-reference
- Issues: https://github.com/openai/codex-plugin-cc/issues
- Video: Haftanın Popüler Repoları, 2–4 Aralık 2026 Cuma bölümü (listenin 1. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-3 bölümü](../bolumler/2026-W49-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=_J1YrJsOimE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
