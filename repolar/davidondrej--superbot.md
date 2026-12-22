---
repo: davidondrej/superbot
url: https://github.com/davidondrej/superbot
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-11-15
dogrulama: denenmedi
bolum: trend-short/t2026-12-21-2
ozet: Kendi VPS'inde çalışan, her birinin adı, işi ve hafızası olan yapay zekâ Bot ekibi kuran açık kaynak sistem.
---

# Superbot — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Superbot, senin için çalışan bir yapay zekâ Bot ekibi kurar. Her Bot'un bir adı, tek bir işi, kendi sohbeti ve kendi hafızası var; onlara takım arkadaşına yazar gibi mesaj atarsın. Ana Bot olan SuperBot işi Developer, Researcher ya da Inbox gibi odaklı Bot'lara dağıtır. Bot'lar kurallarını ve tercihlerini düz dosyalara kaydeder, kendi cron işlerini kurar, birbirinden yardım ister. Her Bot senin seçtiğin coding agent üzerinde çalışır (Claude Code, Codex ya da Pi) ve hepsi VPS'indeki tek bir Linux bilgisayarını paylaşır. README'ye göre onay adımı, bilgisayar kullanımı, skill'ler ve Slack henüz planlı. Lisansı MIT.

## Gereksinimler

- Rust araç zinciri (`cargo`), çünkü README kurulumu kaynaktan derleyerek anlatıyor.
- Bir Linux sunucusu (VPS) ya da Linux bilgisayar.
- Kullanmak istediğin agent CLI'ları (`claude`, `codex`, `pi`), `botd`'yi çalıştıran kullanıcıyla kurulu ve oturum açılmış olmalı.
- `.env` dosyasındaki ayarlar (`.env.example` dosyasından başlanır).

## Kurulum

README'nin "Quick start" bölümünden olduğu gibi:

```sh
cargo build --release          # makes target/release/botd and target/release/botctl
cp .env.example .env           # fill it in
set -a; . ./.env; set +a
./target/release/botd
```

`.env` içindeki değerleri `.env.example` dosyasına bakarak doldur. VPS'e kurulum için reponun `docs/backend.md` belgesine bak.

## İlk çalıştırma

1. `botd` çalışırken web uygulamasını aç ve SuperBot'a selam ver.
2. Agent CLI'larını (`claude`, `codex`, `pi`) `botd`'yi çalıştıran kullanıcıyla kurup oturum aç.
3. Yeni bir Bot oluştururken 12 robot biçiminden ve 11 renkten birini seç, ona bir iş ver.
4. Hafızayı denemek için bir Bot'a "What do you remember about me?" diye sor.

## Bağlantılar

- Repo: https://github.com/davidondrej/superbot
- VPS kurulumu: https://github.com/davidondrej/superbot/blob/main/docs/backend.md
- Issues: https://github.com/davidondrej/superbot/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-21-2 videosu için hazırlandı: https://www.youtube.com/shorts/lBsZHPzPIWY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
