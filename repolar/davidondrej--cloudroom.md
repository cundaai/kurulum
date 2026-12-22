---
repo: davidondrej/cloudroom
url: https://github.com/davidondrej/cloudroom
lisans: Apache-2.0
surum: gui-v215 (2026-12-20)
readme_tarihi: 2026-11-25
dogrulama: denenmedi
bolum: 2026-W51
ozet: Claude Code, Codex, Pi ve OpenCode gibi coding agent'larını bulutta ayrı sandbox'larda çalıştıran ve süren oturumu Mac ile bulut arasında taşıyan masaüstü uygulaması ve Rust çekirdeği.
---

# Cloudroom — kurulum ve ilk örnek

> **Bu belge, README'nin 25 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Coding agent'ları (Claude Code, Codex) bir terminalde, bir bilgisayarda çalışır ve bilgisayar uyuyunca durur. Cloudroom her agent'ı kendi komut satırı programı olarak bulutta, ayrı bir sandbox'ta ve kendi Git dalında çalıştırır. README'ye göre bugün 7 agent bu şekilde çalışıyor; Cloudroom her agent'ın oturumunu kaydettiği için süren bir oturum "Teleport" ile dondurulup Mac ile bulut arasında taşınabilir ve aynı sohbet, model ve ayarla devam eder. Repoda masaüstü uygulaması (`gui/`), agent'ları çalıştıran Rust servisi (`core/`) ve her agent'la gelen skill'ler (`skills/`) var. Lisansı Apache-2.0.

## Gereksinimler

- Masaüstü uygulaması için Apple Silicon Mac (macOS 13+), Linux x64 ya da Windows 11.
- Çekirdeği kendin barındıracaksan Ubuntu 24.04 bir sunucu.
- Kaynaktan derlemek için Rust 1.89+.
- Kullanacağın agent'ın kendi hesabı ya da aboneliği (agent kendi girişini korur).

## Kurulum

README'nin "Get started" bölümü üç yol verir:

1. **Uygulamayı kullan:** https://github.com/davidondrej/cloudroom/releases/latest adresinden macOS, Windows ya da Linux için indir; kendini günceller. Barındırılan çekirdek cloudroom.dev'de.
2. **Çekirdeği kendin barındır** (Ubuntu 24.04):

```sh
curl -fsSL https://cloudroom.dev/install.sh -o install.sh
sudo bash install.sh
```

   Sonra uygulamayı sunucunun adresi ve belirteciyle bağla (`core/docs/setup.md`, "Connect the desktop app").

3. **Kaynaktan derle:** uygulama için `gui/README.md`; çekirdek için:

```sh
cd core
cargo build --locked --release
cargo test --locked --all-targets
```

## İlk çalıştırma

README adım adım bir ilk görev anlatmıyor. Akış README'den: uygulamada bir thread aç, agent'ı seç; her bulut thread'i çekirdeği agent'ın yanında çalıştıran kendi sandbox'ını alır ve uygulama onunla doğrudan konuşur. Kendi sunucunda aynı çekirdek senin makinende çalışır. Ayrıntılar `core/docs/setup.md`, `core/docs/harnesses.md` ve `core/docs/session-lifecycle.md` belgelerinde.

## Sık takılınan yerler

- Masaüstü uygulaması kullanım istatistiği gönderir (açılışlar, thread ve mesaj sayıları, token toplamları, eklenti kullanımı, temizlenmiş hatalar); README'ye göre prompt, kod ve dosya gönderilmez. Kapatmak için Settings → General → Privacy & diagnostics, ya da `CLOUDROOM_TELEMETRY=false` veya `DO_NOT_TRACK=1`.
- Kurulum betiğini çalıştırmadan önce indirip oku: `sudo` ile çalışır.

## Bağlantılar

- Repo: https://github.com/davidondrej/cloudroom
- Site: https://www.cloudroom.dev
- Kendi sunucuna kurulum: repodaki `core/docs/setup.md`; HTTP API: `core/docs/api.md`
- Sürümler: https://github.com/davidondrej/cloudroom/releases
- Issues: https://github.com/davidondrej/cloudroom/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51 bölümü](../bolumler/2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=BwmwCLxhRsc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
