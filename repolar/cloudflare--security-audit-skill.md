---
repo: cloudflare/security-audit-skill
url: https://github.com/cloudflare/security-audit-skill
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-13-5
ozet: Coding agent'ını güvenlik denetçisine çeviren, bütün kod tabanını ve her değişikliği doğrulanmış bulgularla denetleyen Cloudflare skill'i.
---

# Security Audit Skill — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bu skill coding agent'ını bir güvenlik denetçisine çevirir: bütün kod tabanını denetler, CI'da her değişikliği bu denetimin sonucuna göre inceler ve istersen kum havuzunda bulguları yeniden üreten altı aşamalı, birbirinden yalıtılmış agent'larla daha derine iner. Sonuç, her güvenlik açığı için koddaki saldırı yolunu, etkisini ve düzeltmesini içeren bir rapor. README'ye göre Cloudflare'in açık bulma düzeneğinin başlangıç noktası bu skill. Lisansı MIT.

## Gereksinimler

- Tool use ve paralel sub-agent destekleyen bir model ile çalışan coding agent (diff incelemesi için tek agent ve tool use yeter). README'nin denediği harness'ler: OpenCode, Claude Code, Codex, Pi / oh-my-pi.
- Script'ler için Node 18 ya da üstü ve git; başka bağımlılık yok.
- CI'da diff incelemesi için merge base'e kadar git geçmişi ve salt okunur araçlarla çalışabilen headless bir agent komutu.
- Altı aşamalı denetim için işletim sisteminin uyguladığı, dış ağı kapatan ve kaynak sınırı koyan bir sandbox; yoksa hedef kod çalıştırılmaz, bulgu `needs_validation` olarak kalır.

## Kurulum

Repoyu klonla:

```bash
git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill
```

Skill klasörünü harness'inin skills klasörüne kopyala (bağlantı vermeden, kopyalayarak). Klasörler: OpenCode `~/.config/opencode/skills/`, Claude Code `~/.claude/skills/`, Codex `~/.codex/skills/`, Pi / oh-my-pi `~/.omp/agent/skills/`.

```bash
SKILLS=~/.config/opencode/skills   # the directory of your harness, from the table
mkdir -p "$SKILLS"
rm -rf "${SKILLS:?}/security-audit" && cp -rL ~/src/security-audit-skill/skills/security-audit "$SKILLS/security-audit"
ls "$SKILLS/security-audit/SKILL.md"   # check: the harness reads this file
```

Sonra yeni bir oturum açıp agent'a hangi skill'leri olduğunu sor; listede `security-audit` olmalı. Güncellemek için `git pull` yapıp yeniden kopyala.

## İlk çalıştırma

Agent'ı denetlemek istediğin kod tabanında başlat ve iste:

```
security audit this codebase
```

Tek bir değişikliği incelemek için:

```
security review of this branch against main
```

Agent ajanları başlatmadan önce `advise.cjs` çalıştırır; adımları, agent sayısını, süreyi ve sorularını gösterir. Agent başlatmadan, bağımlılık denetiminde paket adlarını OSV'ye göndermeden ve bir bağımlılığın kaynağını indirmeden önce izin ister. Kodun yalnız harness'inin model sağlayıcısına gider.

## Sık takılınan yerler

- İlk iş tam denetim: diff incelemesinin ve artımlı denetimin kullandığı baseline'ı o yazar (README).
- Tek çalıştırma her şeyi bulmaz; README'ye göre bir çalıştırma, tekrarlı çalıştırmaların toplam bulduğunun yaklaşık yarısını buluyor. Önemli kodda ikinci birim geçişi iste ya da denetimi iki kez çalıştır.
- Raporu ve baseline'ı gizli tut: düzeltilmemiş açıkları listeler (README).
- Codex'te sürücü `--sandbox danger-full-access` ister; ayrıntı `DELEGATION.md` dosyasında.

## Bağlantılar

- Repo: https://github.com/cloudflare/security-audit-skill
- Harness notları: https://github.com/cloudflare/security-audit-skill/blob/main/DELEGATION.md
- Issues: https://github.com/cloudflare/security-audit-skill/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-13-5 videosu için hazırlandı: https://www.youtube.com/shorts/DFXeWsOCiGM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
