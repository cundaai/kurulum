---
repo: KKKKhazix/khazix-skills
url: https://github.com/KKKKhazix/khazix-skills
lisans: MIT
surum: v1.4.3 (2026-12-09)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: 2026-W50
ozet: Claude Code, Codex ve Agent Skills standardını destekleyen 40'tan fazla agent için yedi skill'lik açık kaynak paket: çok modelli iş birliği, hedef yazma, disk temizliği, proje belgelerini toparlama ve araştırma raporu.
---

# Khazix Skills — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README Çince yazılmış (repoda ayrıca README.en.md adında İngilizce bir hâli var); aşağıdaki açıklamalar Türkçe özet, komutlar ve agent'a söylenecek cümleler README'deki gibi bırakıldı.

## Ne işe yarar

Çinli içerik üreticisi "数字生命卡兹克" (Khazix) her gün kullandığı skill'leri bu repoda açık kaynak paylaşıyor. Her skill, agent'ın doğrudan yükleyebildiği yapılandırılmış bir talimat seti ve Agent Skills açık standardına uyuyor; Claude Code, Codex, Cursor, Qoder, Kimi Code gibi bu standardı destekleyen 40'tan fazla agent'a kurulabiliyor. Yedi skill var:

- **agent-cast**: kullandığın AI asistanının, bilgisayarında kurulu başka AI araçlarını (Codex, Claude Code, Gemini CLI, OpenCode…) çağırıp ayrı bir çözüm yazdırmasını, planını eleştirtmesini, ayrı bir klasörde iş yaptırmasını ya da değişikliklerini inceletmesini sağlar.
- **leader**: aklındaki bulanık bir isteği, agent'ın saatlerce kendi başına çalışabileceği net bir hedef belgesine çevirir (Claude Code ve Codex'teki `/goal` kipi için). En çok "neyin yapılmaması gerektiği" üzerinde durur.
- **storage-analyzer**: Mac, Windows ya da Linux'ta bütün diski tarar; tarayıcıda yeşil (silinebilir önbellek), sarı (kullanıcı verisi, yalnız çöp kutusuna) ve kırmızı (dokunulmaz) diye ayrılmış etkileşimli bir rapor açar.
- **aihot**: aihot.news sitesinden günlük AI haber bültenini ve son AI gelişmelerini getirir; API anahtarı gerekmez.
- **neat-freak**: bir işi bitirince `/neat` çalıştırırsın; projenin belgelerini, CLAUDE.md / AGENTS.md dosyalarını ve agent'ın hafızasını yapılan değişikliklerle uyumlu hâle getirir, kuralların gerçekten uygulanıp uygulanmadığını denetler.
- **hv-analysis**: bir ürünü, şirketi ya da kavramı tarihsel gelişimi (dikey) ve aynı dönemdeki rakipleri (yatay) açısından inceleyip kaynaklı, uzun bir PDF araştırma raporu yazar.
- **khazix-writer**: agent'ın, yazarın WeChat hesabındaki uzun makalelerinin üslubu ve ritmiyle yazmasını sağlar; kendi yasak kelime listesi ve öz denetim adımları var.

Lisansı MIT.

## Gereksinimler

- Agent Skills standardını destekleyen bir agent: Claude Code, Codex, Gemini CLI, GitHub Copilot vb. README'ye göre diski taramak, internette araştırmak ve dosya üretmek için agent'ın dosya okuma-yazma ve internet izni olmalı; yalnız web'deki sohbet kutusunda çalışmaz. Model ya da arama aracı fark etmiyor.
- agent-cast için Python 3.9+; çağıracağın araçların komut satırı sürümü kurulu ve oturum açılmış olmalı (yalnız web sürümü yetmez).
- Bazı skill'lerin içeriği Çince: aihot Çince haber sitesinden bilgi getirir, khazix-writer yazarın Çince makale üslubuna göre hazırlanmış.

## Kurulum

En kolay yol: Claude Code ya da Codex gibi Agent Skills destekleyen bir araçta agent'a README'deki cümleyi söyle, `<skill-name>` yerine istediğin skill'in adını yaz (örneğin `agent-cast`, `leader`, `neat-freak`). Agent klasörü doğru yere kendisi klonlar.

```
帮我安装这个 skill：https://github.com/KKKKhazix/khazix-skills/tree/main/<skill-name>
```

(Cümlenin anlamı: "Bu skill'i benim için kur: …")

Elle kurulum: skill'in bütün klasörünü agent'ın okuduğu skills klasörüne koy; yalnız `SKILL.md` dosyasını kopyalama, içindeki betikler ve kaynaklar da gerekli.

- Claude Code: tüm projeler için `~/.claude/skills/<skill-name>/`, tek proje için `.claude/skills/<skill-name>/`
- Codex, Gemini CLI, GitHub Copilot vb.: tüm projeler için `~/.agents/skills/<skill-name>/`, tek proje için `.agents/skills/<skill-name>/`

Yedi skill'in hepsini tek bir plugin olarak kurmak (sürümlerle birlikte güncellenir), Claude Code içinde:

```text
/plugin marketplace add KKKKhazix/khazix-skills
/plugin install khazix-skills@khazix-skills
```

Güncellemek için `/plugin` menüsünde Installed altında khazix-skills'i seçip Update now, ya da terminalde `claude plugin update khazix-skills@khazix-skills`. Üçüncü taraf plugin dizinleri varsayılan olarak kendiliğinden güncellenmez; istersen `/plugin` → Marketplaces altında khazix-skills için Enable auto-update aç.

Codex, terminalde:

```bash
codex plugin marketplace add KKKKhazix/khazix-skills
codex plugin add khazix-skills@khazix-skills
```

Güncellemek için `codex plugin marketplace upgrade khazix-skills`.

Plugin ile kurulan skill'lerin adı `khazix-skills:` ile başlar (örneğin `khazix-skills:leader`). Plugin ya da elle kurulumdan yalnız birini seç, ikisini birden kurma; yoksa listede aynı skill iki kez görünür. Sıkıştırılmış dosya ve eski sürümler Releases sayfasında.

## İlk çalıştırma

Skill'ler doğal dille tetiklenir; README örnek cümleleri Çince veriyor. Birkaçı (anlamları parantez içinde):

- neat-freak: bir işi bitirince

```
/neat
```

- storage-analyzer (İngilizcesi de README'de var):

```
帮我看看存储
storage analysis
```

  ("Depolamama bir bak"); tarayıcıda raporu açar.
- leader:

```
帮我给 agent 写个目标
```

  ("Agent için bir hedef yaz"); önce projeyi kendisi inceler, en çok 5 soru sorar, sonra hedef belgesini yazar. Bu belgeyi `/goal` kipine yapıştırırsın.
- hv-analysis:

```
帮我做个竞品分析
```

  ("Rakip analizi yap").
- agent-cast: "这块交给 Codex 来做" ("Bu kısmı Codex yapsın") gibi bir cümleyle başka bir aracı çağırır.

Her skill'in ayrıntısı kendi klasöründeki `SKILL.md` dosyasında.

## Sık takılınan yerler

README'deki uyarılar:

- agent-cast'te "yalnız okuma" kısıtı istem ve sonradan klasör karşılaştırmasıyla sağlanıyor, sistem düzeyinde bir yalıtım değil; kaynağı belirsiz dış kodu ya da tanımadığın repoları onunla inceletme.
- storage-analyzer yalnız okuyarak tarar; tarayıcıdaki her temizleme düğmesi ayrıca onay ister. Ama sohbette agent'a belirli öğeleri temizlemesini açıkça söylersen web sayfasına gitmeden doğrudan yapar. Temizleme servisi yalnız senin bilgisayarında, rastgele bir port ve tek seferlik parolayla çalışır; 30 dakika boşta kalınca kapanır. Linux'ta çoğunlukla Ubuntu + GNOME üzerinde denenmiş; çöp kutusu davranışına ilk kullanımda dikkat et.
- leader'ın yazdığı hedefi gece kendi başına çalıştırmak istersen agent'ın izin ayarını kendin değiştirmen gerekir; `/goal` izinleri değiştirmez ve onaylanmamış bir komutta durup bekler.
- Bazı üçüncü taraf skill pazarları geç güncelleniyor ya da betikleri ve kaynakları atlıyor; tam sürüm için bu repoyu ve Releases sayfasını esas al.
- Eski rehberlerde geçen `skill-manage` araçları artık bu repoda dağıtılmıyor.

## Bağlantılar

- Repo: https://github.com/KKKKhazix/khazix-skills
- İngilizce README: https://github.com/KKKKhazix/khazix-skills/blob/main/README.en.md
- Agent Skills standardı: https://agentskills.io
- aihot: https://aihot.news
- Sürümler: https://github.com/KKKKhazix/khazix-skills/releases (son sürüm v1.4.3, 9 Aralık 2026)
- Issues: https://github.com/KKKKhazix/khazix-skills/issues
- Video: Haftanın Popüler Repoları, 7–13 Aralık 2026 Pazartesi bölümü (listenin 5. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50 bölümü](../bolumler/2026-W50.md) videosu için hazırlandı: https://www.youtube.com/watch?v=uBaBwABImDU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
