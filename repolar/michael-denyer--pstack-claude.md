---
repo: michael-denyer/pstack-claude
url: https://github.com/michael-denyer/pstack-claude
lisans: MIT
surum: v0.9.163 (2026-12-02)
readme_tarihi: 2026-12-01
dogrulama: denenmedi
bolum: 2026-W49-2
ozet: Lauren Tan'ın Cursor için yazdığı pstack skill yığınını Claude Code, Codex, Pi, Copilot ve başka agent'lara taşıyan, işi doğru akışa yönlendiren plugin.
---

# pstack-claude — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

pstack, Lauren Tan'ın Cursor için hazırladığı, agent'ların işini daha sıkı bir düzene sokan skill yığını. Bu repo onun Claude Code, Codex, Pi, GitHub Copilot, Muse, OMP, OpenCode, Grok Build, Antigravity, Kimi Code, MiniMax Code ve benzeri agent'lar için uyarlanmış hâli. Asıl giriş noktası `poteto-mode`: hedefini söylersin, iş türüne göre (hata düzeltme, planlama, yeni özellik, refactor, performans, inceleme, PR bakımı…) doğru akışı seçer; hatayı önce yeniden üretir, `how` ve `why` skill'leriyle araştırır, düzeltmeyi başka bir agent'a verir, sonra testle doğrular. Cursor'a özgü adları kurulumdan önce çevirdiği için agent'ın bunu çalışırken yapmasına gerek kalmaz; Claude Code'da görevleri `poteto-mode`'a yönlendiren bir SessionStart hook'u da ekler. README'ye göre sunucusu ve telemetrisi yok. Lisansı MIT.

## Gereksinimler

- Desteklenen bir agent: Claude Code (2.1.292 ya da üstü), Codex, Pi (1.5.1 ya da üstü), GitHub Copilot CLI, Muse, OMP, Kimi Code CLI, Grok Build, MiniMax Code, OpenCode 2, Antigravity; Gemini CLI, Prime Agent ve DeepSeek Harness ortak skill klasörü üzerinden. OpenCode 1 desteklenmiyor.
- Ortak kurulum aracı `open-pstack` için Node 20 ya da üstü (Homebrew ile kurulursa Node'u Homebrew getirir).
- Bazı yollar için `git` (repoyu klonlamak).
- PR araçları GitHub CLI oturumunu kullanır (README "Data handling").

## Kurulum

En kolay yol ortak kurulum aracı. Bilgisayarındaki agent'ları bulur, bir seçim listesi gösterir; Enter ile bulduklarına kurar ya da numara veya kimlikle başkalarını seçersin:

```shell
npx open-pstack
```

Bir kez kurup adıyla çalıştırmak için:

```shell
npm install -g open-pstack
open-pstack
```

Homebrew ile:

```shell
brew install michael-denyer/tap/open-pstack
```

README'deki seçenekler: `--only claude,pi` (seçim listesi olmadan yalnız adı verilen agent'lara), `--yes` (bulunan her agent'a sormadan), `--dry-run` (hiçbir şey yazmadan adımları yazdırır), `--list` (agent kimliklerini ve bulunup bulunmadığını gösterir). Önce `--dry-run` ile ne yapacağına bakmak iyi bir başlangıç.

Tek bir agent'a elle kurmak istersen README her biri için ayrı adım veriyor. Claude Code içinde:

```text
/plugin marketplace add michael-denyer/pstack-claude
/plugin install pstack@pstack-claude
```

Codex için terminalde:

```shell
codex plugin marketplace add michael-denyer/pstack-claude
codex plugin add pstack@pstack-claude
```

Pi için:

```shell
pi install git:github.com/michael-denyer/pstack-claude
```

GitHub Copilot için:

```shell
copilot plugin marketplace add michael-denyer/pstack-claude
copilot plugin install pstack@pstack-claude
```

Muse, OMP, Kimi Code, Grok Build, MiniMax Code, OpenCode 2, Antigravity ve ortak skill klasörü (Gemini CLI, Prime Agent, DeepSeek Harness) için adımlar README'nin "One harness at a time" bölümünde; hepsi için kısa yol `npx open-pstack --only <kimlik>`.

Güncellemek için kurucuyu güncelleyip yeniden çalıştır: `npm update -g open-pstack` ya da `brew upgrade open-pstack`, ardından `open-pstack`. Claude Code'da elle güncelleme: `claude plugin update pstack@pstack-claude`.

## İlk çalıştırma

1. Kurulumdan sonra agent'ta yeni bir oturum aç.
2. İsteğe bağlı: `setup-pstack` ile otomatik yönlendirmeyi aç ya da kapat, rollere göre model ve reasoning effort seç.
3. `poteto-mode`'a hedefini söyle. README'nin örneği:

```text
Use poteto-mode to fix the search filter resetting when I change pages.
```

   Bir hata için `poteto-mode` hatayı yeniden üretir, `how` ve `why` ile araştırır, düzeltmeyi başka bir agent'a verir ve başarısız olan durumu yeniden çalıştırır; düzeltme bir fonksiyon sınırını aşıyorsa önce `architect`'i devreye sokar. Sonunda düzeltmeyi ve önce/sonra kanıtını alırsın.

Skill'leri çağırma biçimi agent'a göre değişir: Codex'te `$poteto-mode`, Pi'de `/skill:<ad>`, Muse ve Grok Build'de `/poteto-mode`, Kimi'de `/skill:pstack:poteto-mode`.

## Sık takılınan yerler

- Ortak `~/.agents/skills` klasörü (kimlik `skills`) varsayılan olarak seçilmez: Codex ve OpenCode hem burayı hem kendi plugin'ini okuduğu için her skill iki kez yüklenir. Bu klasörü yalnız Gemini CLI, Prime Agent ya da DeepSeek Harness için seç (README).
- Claude Code üçüncü taraf marketplace'lerde otomatik güncellemeyi kapalı tutar; açmak için `/plugin` → Marketplaces → `pstack-claude` → Enable auto-update (README).
- Codex'te otomatik yönlendirme için hook'a `/hooks` üzerinden güven vermek, Muse'ta `muse plugins approve pstack` çalıştırmak gerekir (README "Configure").
- Copilot CLI 1.0.92'de `copilot -p` oturumları plugin skill'lerini listelemeyebilir ve "Skill not found" döner; etkileşimli oturumlar etkilenmez (README).
- OMP 18.16.0 tek plugin önbelleğini bütün kapsamlarla paylaşır; güncelleme ya da kaldırma başka kurulumları da etkileyebilir (README, OMP issue 16827).
- Grok Build'de yerel kurulumu `grok plugin update` yenilemez; README'deki kaldırıp yeniden kurma adımları gerekir.
- Skill'lerin agent'a okuttuğu her şey (oturum dökümleri dahil) model sağlayıcına gider; issue açarken anahtar, müşteri verisi ve özel depo bağlantılarını çıkar (README "Data handling").

## Bağlantılar

- Repo: https://github.com/michael-denyer/pstack-claude
- Ayrıntılı başvuru (skill'ler, kurulum, kaldırma, yönlendirme): https://github.com/michael-denyer/pstack-claude/blob/main/docs/reference.md
- Sürümler: https://github.com/michael-denyer/pstack-claude/releases (son sürüm v0.9.163, 2 Aralık 2026)
- Issues: https://github.com/michael-denyer/pstack-claude/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 2 Aralık 2026 Çarşamba bölümü (listenin 6. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-2 bölümü](../bolumler/2026-W49-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=tqC0qDgWUKs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
