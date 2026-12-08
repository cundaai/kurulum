---
repo: RinDig/icm-architect
url: https://github.com/RinDig/icm-architect
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-10-24
dogrulama: denenmedi
bolum: 2026-W49
ozet: Bir süreci, fikri ya da mevcut bir klasörü, agent'ların numaralı klasörler ve markdown dosyalarıyla yürüttüğü bir ICM çalışma alanına dönüştüren agent skill'i.
---

# icm-architect — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

icm-architect, açık Agent Skills biçiminde yazılmış bir agent skill'i: `SKILL.md` okuyan her agent'ta (Codex, Gemini CLI, Hermes Agent, Claude Code, Cursor, GitHub Copilot ve diğerleri) çalışır. Herhangi bir süreci, fikri ya da problemi bir **ICM çalışma alanına** (Interpretable Context Methodology) dönüştürür ya da var olan bir klasörü, repoyu veya not kasasını bu yapıya taşır.

ICM'nin fikri, orkestrasyon kodu yerine klasör yapısını kullanmak: numaralı klasörler sırayı, klasör hiyerarşisi bağlamın kapsamını, düz markdown dosyaları da durumu taşır. Doğru dosyaları doğru anda okuyan tek bir agent, çok agent'lı bir framework'ün işini görür; bir insan da herhangi bir klasörü açıp sistemin hangi aşamada olduğunu görebilir.

İki kipi var:

- **Build:** işini nasıl anlattığından aşamaları, denetimleri, neyin sabit neyin her çalıştırmada değiştiğini çıkarır ve bunu taşıyan en küçük çalışma alanını kurar.
- **Restructure:** var olan bir klasörü inceler, her dosyayı sınıflandırır, onay için bir taşıma haritası önerir, sonra taşır ve doğrular.

Her adım bir denetimle (bir kişi, bir script ya da küçük bir model) biter. Kurulan çalışma alanları düz klasörler ve markdown dosyalarıdır, giriş dosyası `AGENTS.md`. Yöntemin makalesi: Van Clief ve McDermott, arXiv:2603.16021. Lisansı MIT.

## Gereksinimler

- Skill okuyabilen bir agent (README'deki tabloda Codex, Gemini CLI, Hermes Agent, Claude Code, Claude uygulamaları, Cursor, GitHub Copilot; skill desteği olmayan agent'lara da klasör elle verilebilir).
- İsteğe bağlı: Python 3. `scripts/` klasöründeki yardımcı script'ler yalnız standart kütüphaneyi kullanır; bağlantıları denetler, çalışma alanını grafik olarak çizer, dizin üretir ve alıntıları kaynaklarıyla karşılaştırır. README'ye göre kabuk erişimi olmayan agent bunları atlayabilir.

## Kurulum

README klonlama ya da indirme komutu vermiyor; kurulum, repo klasörünü agent'ının skill klasörüne koymaktan ibaret. Tek kural: klasörün adı `icm-architect` kalmalı, çünkü skill'in adı klasör adıyla aynı olmak zorunda.

README'deki tabloya göre klasörün konacağı yer:

| Agent | `icm-architect/` klasörünü koy |
|---|---|
| Codex | `~/.agents/skills/` (bütün projeler) ya da bir repoda `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` ya da `~/.agents/skills/`; ya da `gemini skills install` ile bu reponun Git adresinden kur |
| Hermes Agent | `~/.hermes/skills/`; ya da ayarında `skills.external_dirs` altına `~/.agents/skills` ekle |
| Claude Code | `~/.claude/skills/` ya da bir projede `.claude/skills/` |
| Claude uygulamaları | klasörü zip'le (zip'in kökü klasörün kendisi olmalı) ve Customize → Skills altına yükle |
| Cursor, GitHub Copilot ve diğer Agent Skills istemcileri | o istemcinin skill klasörü |
| Başka bir agent ya da model | klasörü ver ve "use this skill" de; ya da `SKILL.md`'yi, ardından onun gösterdiği her dosyayı yapıştır |

`~/.agents/skills/` altındaki tek kopya hem Codex'e hem Gemini CLI'ya yeter; Hermes de oraya yönlendirilebilir.

## İlk çalıştırma

Skill kurulduktan sonra agent'ına README'deki ifadelerden birini yaz:

- "ICM this"
- "structure this for agents"
- "build me a workspace for X" (X yerine kendi sürecini yaz)

Var olan bir klasörü dönüştürmek için agent'ı o klasörde açıp "ICM this" demek Restructure kipini başlatır; agent önce bir taşıma haritası önerir ve senin onayını bekler. Yeni bir süreç için "build me a workspace for X" Build kipini başlatır.

README sonucun nasıl denetlendiğini de anlatıyor ("walk test"): belleği olmayan bir agent yalnız dosyalara bakarak yolunu bulabilmeli, işi yapabilmeli ve durumu raporlayabilmeli.

## Bağlantılar

- Repo: https://github.com/RinDig/icm-architect
- Skill'in kendisi: reponun `SKILL.md` dosyası (önce bu okunur), ayrıntılar `references/`, boş şablonlar `assets/templates/`
- Makale: https://arxiv.org/abs/2603.16021 (Interpretable Context Methodology: Folder Structure as Agent Architecture)
- Agent Skills biçimi: https://agentskills.io
- Topluluk: https://www.skool.com/cliefnotes
- Sürümler: repoda sürüm etiketi yok
- Issues: https://github.com/RinDig/icm-architect/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 6 Aralık 2026 bölümü (listenin 4. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49 bölümü](../bolumler/2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Y82whhqAo7k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
