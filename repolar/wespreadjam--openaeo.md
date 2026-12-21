---
repo: wespreadjam/openaeo
url: https://github.com/wespreadjam/openaeo
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-01
dogrulama: denenmedi
bolum: trend-short/t2026-12-20-4
ozet: Ürününün ChatGPT, Claude, Gemini ve Perplexity gibi yapay zekâ cevaplarında önerilmesi için coding agent'ına AEO denetimi yaptıran skill ve yanındaki açık bilgi tabanı.
---

# OpenAEO — kurulum ve ilk örnek

> **Bu belge, README'nin 1 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenAEO, alıcılar ChatGPT, Claude, Gemini, Perplexity, Copilot ve Google AI'a "ne kullanayım" diye sorduğunda ürününün önerilmesi (AEO, answer engine optimization) için hazırlanmış açık kaynak bir paket. İki parçası var: coding agent'ının çalıştırdığı bir skill, ürününün ücretsiz araçlarla elle yapılan tam bir AEO denetimini yapar ve öncelik sırasına dizilmiş bir düzeltme listesiyle biter; bir de yöntemi, vaka çalışmalarını ve oyun planlarını anlatan bir bilgi tabanı (knowledge/). README'ye göre API anahtarı, ücretli araç ya da panel gerekmez. Lisansı MIT.

README'nin söylediği sınır: skill tek ve dikkatli bir geçiştir; yüzlerce soruyu bir takvimle çalıştırmaz, her motorun cevabını kendiliğinden toplamaz, geçmiş ve grafik tutmaz, düzeltmeler için pull request açmaz.

## Gereksinimler

- Claude Code ya da skill dosyasını izleyebilen başka bir coding agent.
- Yardımcı script'ler için Python 3 (başka bir şey gerekmez, README).
- Denetlenecek ürünün sitesi.

## Kurulum

Claude Code içinde:

```
/plugin marketplace add wespreadjam/openaeo
/plugin install openaeo@jam
```

Terminalden:

```bash
claude plugin marketplace add wespreadjam/openaeo
claude plugin install openaeo@jam
```

Öbür agent'lar: repoyu klonla, agent'ını `skills/openaeo/SKILL.md` dosyasına yönlendir ve onu izlemesini iste. Yardımcı script'lerin testleri:

```bash
python3 -I skills/openaeo/scripts/tests/test_scripts.py
```

## İlk çalıştırma

1. Claude Code'da şunu iste (README'nin örneği; `example.com` yerine kendi siteni yaz): "run an OpenAEO audit for example.com". Ya da `/openaeo:openaeo` yaz.
2. Denetim bitince sıralı düzeltmeler için `aeo/report.md` dosyasını, taslağını istediğin sayfalar, e-postalar ya da düzenlemeler için `aeo/fixes/` klasörünü aç.
3. Skill'siz de kullanılabilir: knowledge/ klasöründeki her şey tek başına okunur. Bir saatin varsa README ortak bulgular kontrol listesiyle başlamayı öneriyor.

## Bağlantılar

- Repo: https://github.com/wespreadjam/openaeo
- Skill dosyası: https://github.com/wespreadjam/openaeo/blob/main/skills/openaeo/SKILL.md
- Bilgi tabanı: https://github.com/wespreadjam/openaeo/tree/main/knowledge
- Issues: https://github.com/wespreadjam/openaeo/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-20-4 videosu için hazırlandı: https://www.youtube.com/shorts/QmoSSH4zhQ4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
