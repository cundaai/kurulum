---
repo: DenisSergeevitch/ex-ussr-kinship-research
url: https://github.com/DenisSergeevitch/ex-ussr-kinship-research
lisans: MIT
surum: v1.90.0 (2026-12-27)
readme_tarihi: 2026-12-27
dogrulama: denenmedi
bolum: trend-short/t2026-12-28-8
ozet: Eski Sovyet ülkelerinin arşivlerinde aile geçmişini kaynak göstererek araştıran agent skill'i.
---

# ex-USSR Kinship Research — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bu skill, Claude Code ya da Codex gibi bir agent'ı eski SSCB, Sovyetler Birliği ve Rus İmparatorluğu için aile geçmişi araştırmacısına çevirir. Kilise defterlerini, nüfus, askerlik, sürgün ve baskı kayıtlarını, taranmış arşiv sayfalarını okur. Her bulguyu kaynağına bağlar ve kanıtlananı varsayımdan ayırır. Azerbaycan, Gürcistan, Ermenistan ve Orta Asya ülkeleriyle birlikte 15 ülkeyi kapsar. Cevap ve raporu senin dilinde yazar; README'nin Türkçe çevirisi de var. Lisansı MIT.

## Gereksinimler

- Skill destekleyen bir agent: Claude Code, Codex ya da benzeri.
- Script'lerin çoğu için Python 3.
- `npx` ile kurulum için Node.js.
- İsteğe bağlı: `scan_montage.py` için Pillow, PDF çıktısı için Chrome, Chromium ya da Edge.

## Kurulum

```bash
npx skills add https://github.com/DenisSergeevitch/ex-ussr-kinship-research
```

Bu komut varsayılan olarak bulunduğun projeye kurar; bütün projelerde kullanmak için `-g` ekle.

Ya da repoyu doğrudan agent'ının klasörüne al:

```bash
# Codex
git clone https://github.com/DenisSergeevitch/ex-ussr-kinship-research ~/.codex/skills/ex-ussr-kinship-research

# Claude Code (personal skills)
git clone https://github.com/DenisSergeevitch/ex-ussr-kinship-research ~/.claude/skills/ex-ussr-kinship-research
```

## İlk çalıştırma

1. Agent'ına aile sorunu anlat. README örneği:

```text
My great-grandfather was exiled to Kazakhstan in the 1930s. Help me find his parents in church records.
```

2. İstersen araştırma klasörünü kendin aç (komut skill klasöründen çalışır):

```bash
python3 scripts/init_case.py --case-dir ~/kinship-cases/my-case --research-question "Who were Maria's parents?" --subject-label "Maria"
```

3. Rapordan önce kayıtları denetle:

```bash
python3 scripts/audit_evidence.py --case-dir ~/kinship-cases/my-case             # check registers before the final report
```

Sonuç, soy ağacı, zaman çizelgesi ve kaynakları olan bir HTML raporudur.

## Sık takılınan yerler

- Aile bilgilerini skill'in git klasörünün dışında tut.
- Skill yaşayan kişilerin güncel adresini, telefonunu ya da hesaplarını aramayı reddeder.
- Belgelerin ve DNA verin açık onayın olmadan üçüncü taraf hizmetlere yüklenmez. Kullandığın agent'ın kendi veri koşullarına ayrıca bak.
- Arşiv sitelerine girişi ve gerekirse CAPTCHA adımını sen yaparsın.
- PDF varsayılan değildir; ayrıca istemen gerekir.
- Sık güncelleniyor. README, yeni sürüme geçmeden önce değişiklikleri incelemeni öneriyor.

## Bağlantılar

- Repo: https://github.com/DenisSergeevitch/ex-ussr-kinship-research
- Türkçe README: https://github.com/DenisSergeevitch/ex-ussr-kinship-research/blob/main/README.tr.md
- Sürümler: https://github.com/DenisSergeevitch/ex-ussr-kinship-research/releases
- Issues: https://github.com/DenisSergeevitch/ex-ussr-kinship-research/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-28-8 videosu için hazırlandı: https://www.youtube.com/shorts/9YLR0If4mwc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
