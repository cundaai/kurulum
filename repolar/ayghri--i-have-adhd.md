---
repo: ayghri/i-have-adhd
url: https://github.com/ayghri/i-have-adhd
lisans: MIT
surum: v0.5.0 (2026-12-06)
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: 2026-W49
ozet: Coding agent'ının cevabı lafın arasına gömmesini önleyen, önce yapılacak işi söyleten ve adımları numaralandıran bir skill ve plugin.
---

# i-have-adhd — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulumun ayrıntıları reponun kendi INSTALL.md belgesinden (7 Aralık 2026'da okundu).

## Ne işe yarar

i-have-adhd, coding agent'ının cevap verme biçimini değiştiren bir skill (README: "ADHD-friendly outputs. No ADHD diagnosis needed!"). Agent önce yapılacak işi söyler, adımları numaralandırır, "Umarım yardımcı olur!" gibi kapanışları bırakır. README'deki on kural (tam metni `skills/i-have-adhd/SKILL.md` dosyasında):

1. Önce bir sonraki eylemi söyle.
2. Çok adımlı işleri numaralandır.
3. Tek bir somut sonraki adımla bitir.
4. Konu dışına çıkma.
5. Her turda durumu yeniden söyle.
6. Süreleri somut ver (dakika, "biraz" değil).
7. Başarıyı görünür kıl.
8. Hataları sakin ve net söyle.
9. Listeleri 5 maddeyle sınırla.
10. Giriş, özet ve kapanış cümlesi yok.

Claude Code, Codex, Gemini CLI, Grok, Antigravity, GitHub Copilot, OpenCode, Cursor ve Agent Skills okuyan başka araçlarla çalışır. Lisansı MIT.

## Gereksinimler

- Desteklenen bir coding agent: INSTALL.md'de Antigravity, AstronClaw, Claude Code, Codex, Grok, Gemini CLI, GitHub Copilot (VS Code ve Copilot CLI), Hermes, Kimi Code CLI, OpenCode, Pi, Oh My Pi, Qwen Code, Zed ve "Cursor, Amp ve diğer agent-skills araçları" için ayrı bölümler var.
- `npx skills` yolu için Node.js; Gemini CLI eklenti yolu için `git`.

## Kurulum

README'nin önerdiği en kısa yol: aşağıdaki metni agent'ının CLI'ına yapıştır, agent reponun AGENTS.md dosyasındaki talimatla kendini kursun:

```text
Install the i-have-adhd skill/plugin from https://github.com/ayghri/i-have-adhd, refer to the repo's AGENTS.md for instructions.
```

Elle kurulum (INSTALL.md'den, en sık kullanılan üç araç):

Claude Code:

```bash
claude plugin marketplace add ayghri/i-have-adhd
claude plugin install i-have-adhd@i-have-adhd
```

Codex:

```bash
codex plugin marketplace add ayghri/i-have-adhd --ref main
codex plugin add i-have-adhd@i-have-adhd
```

Cursor, Amp ve Agent Skills okuyan diğer araçlar (`-a <agent>` yerine kendi aracını yaz):

```bash
npx skills add ayghri/i-have-adhd                  # this workspace
npx skills add ayghri/i-have-adhd -g               # all projects
npx skills add ayghri/i-have-adhd -a cursor -y     # one agent only
npx skills add ayghri/i-have-adhd -a opencode -y
```

Gemini CLI, Grok, Antigravity, GitHub Copilot, OpenCode, Pi, Qwen Code, Zed ve diğerlerinin komutları INSTALL.md'de, her araç için ayrı açılır bölümde.

## İlk çalıştırma

1. Kurduktan sonra skill'i açıkça çağır: Claude Code, Qwen Code ve Grok'ta `/i-have-adhd`, Codex'te `$i-have-adhd` (INSTALL.md). Claude Code ve Codex'te kurmak tek başına bir şeyi değiştirmez; çağırmadıkça skill devreye girmez.
2. Kurulumu denetle; Claude Code'da:

```bash
claude plugin list
```

3. Agent'a bir soru sor ve cevabın önce eylemle başlayıp adımları numaralandırdığına bak. Kurallar o oturum boyunca açık kalır; "stop adhd mode" ya da "normal mode" yazınca kapanır.
4. İstersen Claude Code'da her oturumda kendiliğinden açılmasını sağla (bir `SessionStart` hook'u yalnız bu dosya varken çalışır):

```bash
touch ~/.claude/.i-have-adhd-always
```

   Eski hâline dönmek için:

```bash
rm ~/.claude/.i-have-adhd-always
```

Kuralları kendine göre değiştirmek istersen README'nin "Tune it" bölümü: repoyu fork'la, `skills/i-have-adhd/SKILL.md` dosyasını düzenle ve kendi kopyanı kur.

## Sık takılınan yerler

- Claude Code'da `claude plugin update` sürümü (`version`) değişmemiş plugin'i atlar; fork'ta kuralları değiştirdiysen `.claude-plugin/plugin.json` içindeki `version`'ı artır (INSTALL.md). Güncellemeden sonra Claude Code'u yeniden başlat.
- Fork'unu kurmadan önce asıl kopyayı kaldır; fork ve asıl repo aynı adları paylaşır (README, "Tune it").
- Bazı araçlar (Claude Code, Qwen Code, Codex ve Grok dışındakiler) bütün skill açıklamalarını açılışta okuyup skill'i kendiliğinden devreye sokabilir (INSTALL.md, "How activation works").

## Bağlantılar

- Repo: https://github.com/ayghri/i-have-adhd
- Kurulum talimatları: https://github.com/ayghri/i-have-adhd/blob/main/INSTALL.md
- Kuralların tam metni: https://github.com/ayghri/i-have-adhd/blob/main/skills/i-have-adhd/SKILL.md
- Türkçe README: https://github.com/ayghri/i-have-adhd/blob/main/.github/readme/README.tr.md
- Sürümler: https://github.com/ayghri/i-have-adhd/releases (son sürüm v0.5.0, 6 Aralık 2026)
- Issues: https://github.com/ayghri/i-have-adhd/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 6 Aralık 2026 bölümü (listenin 5. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49 bölümü](../bolumler/2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Y82whhqAo7k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
