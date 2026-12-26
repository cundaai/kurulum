---
repo: google-gemini/demolab
url: https://github.com/google-gemini/demolab
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-18
dogrulama: denenmedi
bolum: 2026-W52-3
ozet: Google Gemini ekibinin derin araştırma, web tasarımı, kaydırmalı hikâye sitesi ve araştırma görselleri için hazırladığı dört agent skill'i.
---

# Gemini DemoLab — kurulum ve ilk örnek

> **Bu belge, README'nin 18 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Gemini DemoLab, Gemini ekibinin yazıp denediği agent skill'lerini topluyor. Skill, coding agent'ına bir işi nasıl yapacağını yalnız gerektiğinde anlatan küçük bir yönerge paketi. Repoda dört skill var:

- `deep-research`: karmaşık bir konuyu paralel alt agent'larla araştırır, birincil kaynakları doğrular ve kaynaklı bir rapor yazar.
- `gemini-frontend-design`: verdiğin brife göre web sitesi ve web uygulaması tasarlar (düzen, renk, yazı tipi, görsel, metin, hareket).
- `nano-banana-parallax`: Gemini Nano Banana 3 ile, kaydırdıkça katmanları hareket eden hikâye siteleri kurar.
- `research-visuals`: `deep-research` skill'inin eşlikçisi; doğrulanmış bilgiyi grafik, şema, çizim ve haritaya çevirir.

Lisansı Apache-2.0.

## Gereksinimler

- Skill destekleyen bir coding agent. README şunlar için kurulum veriyor: Antigravity, Claude Code, Cursor, OpenAI Codex.
- `npx` komutları için Node.js.
- `nano-banana-parallax` ve `research-visuals` Gemini Nano Banana 3 görsel modelini kullanıyor; bunun için modele erişimin olmalı.

## Kurulum

Tek tek skill kurmak (README'nin önerdiği yol, Vercel skills CLI):

```sh
npx skills add google-gemini/demolab --skill deep-research
npx skills add google-gemini/demolab --skill gemini-frontend-design
npx skills add google-gemini/demolab --skill nano-banana-parallax
npx skills add google-gemini/demolab --skill research-visuals
```

Listeye bakıp seçmek için:

```sh
npx skills add google-gemini/demolab --list
```

Claude Code'da plugin olarak (dört skill birden):

```sh
/plugin marketplace add google-gemini/demolab
/plugin install demolab@demolab
```

OpenAI Codex:

```sh
codex plugin marketplace add https://github.com/google-gemini/demolab
codex plugin add demolab@demolab
```

Antigravity (AGY CLI):

```sh
agy plugin install https://github.com/google-gemini/demolab
```

Cursor'da düzenleyici komutu: `/add-plugin google-gemini/demolab`

## İlk çalıştırma

README hazır bir örnek prompt vermiyor. Skill'i kurduktan sonra agent'ını proje klasöründe aç ve işi düz cümleyle anlat; skill'in adını yazarsan hangisini istediğin açık olur. Örneğin (bu cümle bizim örneğimiz):

```text
deep-research skill'ini kullanarak ev tipi güneş panellerini karşılaştıran, kaynaklı bir rapor hazırla.
```

## Sık takılınan yerler

- README'ye göre `gemini-frontend-design` özellikle Gemini 4 modelleri için yazılmış; başka modelde sonuç farklı olabilir. README'deki ölçümler Gemini ekibinin kendi değerlendirmeleri.
- `deep-research` aynı anda birden çok alt agent çalıştırıyor; token kullanımın buna göre artar.

## Bağlantılar

- Repo: https://github.com/google-gemini/demolab
- Skill'ler: https://github.com/google-gemini/demolab/tree/main/skills
- Agent skill'leri hakkında: https://agentskills.io/
- Issues: https://github.com/google-gemini/demolab/issues
- Video: Haftanın Popüler Repoları, 23–25 Aralık 2026 bölümü (listenin 1. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-3 bölümü](../bolumler/2026-W52-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=fX9iKjDZyYU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
