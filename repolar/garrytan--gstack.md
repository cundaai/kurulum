---
repo: garrytan/gstack
url: https://github.com/garrytan/gstack
lisans: MIT
surum: v1.111.2.0 (2026-12-13)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: 2026-W50
ozet: Claude Code, Codex CLI ve başka coding agent'lara inceleme, tarayıcıda test, tehlikeli komut koruması ve kanıtlı pull request açan slash komutları ekleyen skill paketi.
---

# gstack — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

gstack, agent'ın yazdığı koda güvenmeni kolaylaştırmak için yapılmış bir skill paketi. Claude Code, Codex CLI (orada `$` ile çağrılır) ve başka coding agent'ların içine slash komutuyla çalışan roller ekler: `/office-hours` fikrine itiraz edip bir tasarım belgesi yazar, `/review` diff'indeki ciddi hataları arar, `/qa` gerçek bir tarayıcıda test eder, `/gstack-ship` inceleme panelini ve testleri çalıştırıp pull request açar. Claude Code'da tehlikeli shell komutlarını yakalayan bir koruma da gelir. README kendi ölçümlerini ayrıntılı veriyor (Kasım 2026): örneğin `/gstack-ship` inceleme paneli yerleştirilen hataların %78,9'unu yakalamış, tek düz okuma %42,2; çalıştırma başına maliyet yaklaşık 2,4 kat. Ölçülerde kazanç göstermeyen skill'ler paketten çıkarılıyor. Garry Tan (Y Combinator) yazmış; ücretsiz, lisansı MIT.

## Gereksinimler

- Kurulu bir coding agent: Claude Code ya da Codex CLI (başka agent'lar için reponun docs/hosts.md belgesi).
- Git ve Bun v1.4.2+; Windows'ta ayrıca Node.js. macOS'ta isteğe bağlı olarak Aside tarayıcısı.
- Kurulum betiği 1.3.3'ten eski Bun'ı reddeder. Bun yoksa ya da eskiyse `--yes` verirsen, `GSTACK_INSTALL_BUN=1` tanımlarsan ya da sorusuna evet dersen sabitlenmiş ve sağlama toplamı denetlenmiş bir Bun kurar.

## Kurulum

En kolay yol: agent'ını aç ve README'deki cümleyi aynen yaz; agent kendisi kurar.

```text
Install gstack from https://github.com/garrytan/gstack
```

Elle kurulum, Claude Code için (skill'ler `~/.claude/skills/gstack` altına iner):

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
```

Etkileşimsiz bir shell'de Bun eksikse ya da 1.3.3'ten eskiyse `./setup` komutuna `--yes` ekle (README).

Claude Code plugin olarak: `/plugin marketplace add garrytan/gstack` ve `/plugin install gstack@gstack` (Claude Code 2.1.275 ve üstünde `/plugin install gstack --marketplace garrytan/gstack`), sonra Claude Code içinde `/gstack:gstack-setup` çalıştır.

OpenAI Codex CLI için:

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/gstack && cd ~/gstack && ./setup --host codex
```

Claude Code için zaten kurduysan bunun yerine `~/.claude/skills/gstack/setup --host codex` yeter.

`./setup` bilgisayarında şunları değiştirir (README):

- Varsayılan "Core-10" skill'lerini (`/office-hours`, `/autoplan`, `/plan-ceo-review`, `/plan-eng-review`, `/review`, `/qa`, `/gstack-ship`, `/careful`, `/freeze`, `/unfreeze`) ve `/gstack-upgrade` komutunu `~/.claude/skills/` altına bağlar.
- `~/.claude/settings.json` dosyasına sormadan iki hook ekler: tehlikeli komut koruması (Bash/PowerShell için `PreToolUse`) ve oturum zaman çizelgesi temizliği (`Stop`). İstemezsen `--no-destructive-guard` ya da `--no-timeline-stop-hook` ile kapatılır.
- Ek paketler sonradan eklenir: `~/.claude/skills/gstack/setup --pack <name>` ya da `--pack full`.

## İlk çalıştırma

README'nin önerisi: herhangi bir yerel diff üzerinde `/review` ile başla, pull request açmaya hazır olduğunda `/gstack-ship` çalıştır. README'deki örnek akış yeni bir fikirden başlar:

1. Fikrini yaz, sonra `/office-hours`: agent fikrine itiraz eder ve sonraki skill'lerin okuyacağı bir tasarım belgesi yazar.
2. `/autoplan`: planı ürün, tasarım ve mühendislik açısından inceler; sana yalnız zevk kararlarını sorar.
3. Planı onayla ve agent'a yaptır.
4. `/review`: bazı sorunları kendisi düzeltir, bazıları için onayını ister.
5. `/qa <adres>`: gerçek bir tarayıcı açar, hatayı yeniden üretir, düzeltir ve test ekler.
6. `/gstack-ship`: testleri çalıştırır, sonuçlarıyla birlikte pull request açar.

Codex CLI'da aynı skill'ler `$review`, `$gstack-ship`, `$office-hours` gibi çağrılır.

## Sık takılınan yerler

- Bir şey ters giderse önce doctor'ı çalıştır; ücretsizdir ve her sorunun çözümünü yazar: `~/.claude/skills/gstack/bin/gstack-doctor` (başka agent'larda yolunu `./setup --status` gösterir). Mesajların açıklaması docs/troubleshooting.md belgesinde.
- Gizlilik (README): telemetri sen açmadıkça kapalı. Güncelleme denetimi ve ikinci model incelemesi ise varsayılan olarak açık; ikinci model incelemesi kodunu kendi oturumunla Codex'e ya da Claude Code'a gönderir. Her biri tek ayarla kapanır (docs/privacy.md).
- İsteğe bağlı `browser` paketini kurarsan README, projenin `CLAUDE.md` dosyasına gezinme kuralı eklemeni istiyor (kural metni README'de).
- README'nin kendi notu: ölçümler Kasım 2026'da, 2 Aralık'taki Core-10 varsayılanından ve `/review` düzeltmelerinden önce yapıldı; yeni varsayılanlar henüz yeniden ölçülmedi. Plan inceleme skill'leri de henüz ölçülmüş bir kazanç göstermedi.

## Bağlantılar

- Repo: https://github.com/garrytan/gstack
- Kurulum ayrıntıları: https://github.com/garrytan/gstack/blob/main/docs/install.md · Başka agent'lar: https://github.com/garrytan/gstack/blob/main/docs/hosts.md · Kaldırma: https://github.com/garrytan/gstack/blob/main/docs/uninstall.md
- Skill listesi: https://github.com/garrytan/gstack/blob/main/docs/skills.md · Gizlilik: https://github.com/garrytan/gstack/blob/main/docs/privacy.md
- Ölçümler: https://github.com/garrytan/gstack-evals
- Sürümler: https://github.com/garrytan/gstack/releases (son sürüm v1.111.2.0, 13 Aralık 2026)
- Issues: https://github.com/garrytan/gstack/issues
- Video: Haftanın Popüler Repoları, 7–13 Aralık 2026 Pazartesi bölümü (listenin 1. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50 bölümü](../bolumler/2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=uBaBwABImDU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
