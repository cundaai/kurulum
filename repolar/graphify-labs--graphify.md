---
repo: Graphify-Labs/graphify
url: https://github.com/Graphify-Labs/graphify
lisans: Apache-2.0
surum: v0.9.129 (2026-12-09)
readme_tarihi: 2026-12-07
dogrulama: denenmedi
bolum: 2026-W50-3
ozet: Projendeki kodu ve belgeleri, coding agent'ının sorgulayabildiği bir bilgi haritasına çeviren skill.
---

# graphify — kurulum ve ilk örnek

> **Bu belge, README'nin 7 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

graphify, kod tabanını, belgeleri, SQL şemalarını ve PDF'leri sorgulanabilir bir bilgi haritasına (knowledge graph) çevirir. Agent dosyaları tek tek okumak yerine bu haritaya sorar: hangi parça neye bağlı, iki parça arasında hangi yol var. Kod yerelde, model kullanılmadan çözümlenir ve bilgisayarından çıkmaz; belge, PDF, görsel ve video için kullandığın agent'ın modeli ya da verdiğin bir API anahtarı kullanılır. Her bağlantı `EXTRACTED` (kaynakta açıkça var) ya da `INFERRED` (çıkarım) diye işaretlenir. Lisansı Apache-2.0.

## Gereksinimler

- Python 3.11.5 ile 3.14 arası.
- `uv` (önerilen) ya da `pipx`.
- Bir coding agent: Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot ve 20'den fazlası. macOS, Linux ve Windows.

macOS'ta gereksinimleri kurmak için:

```bash
brew install python@3.12 uv
```

Windows'ta:

```powershell
winget install astral-sh.uv
```

## Kurulum

Dikkat: PyPI'daki resmî paketin adı çift y ile `graphifyy`; benzer adlı öbür paketler bu projeye ait değil. Komutun adı yine `graphify`.

```bash
uv tool install graphifyy      # install the CLI (or: pipx install graphifyy)
graphify install               # sets up Claude Code (the default)
```

Başka bir agent kullanıyorsan:

```bash
graphify cursor install              # Cursor
graphify install --platform codex    # Codex (invoke with $graphify, not /graphify)
```

Skill'i yalnız bu projeye kurmak için `graphify install --project`.

## İlk çalıştırma

Proje klasöründe agent'ını aç ve yaz:

```
/graphify .
```

`graphify-out/` klasöründe üç dosya oluşur: tarayıcıda açılan `graph.html`, özet rapor `GRAPH_REPORT.md` ve haritanın kendisi `graph.json`. Sonra terminalden de sorabilirsin; README'deki örnekler:

```text
$ graphify explain "APIRouter"
$ graphify path "FastAPI" "ModelField"
```

Düz cümleyle sormak için `graphify query "<question>"`.

## Sık takılınan yerler

- Kurulumdan sonra `graphify` bulunamıyorsa: `uv tool update-shell`.
- PDF, Office, video gibi türler ek paket ister; örneğin `uv tool install "graphifyy[pdf]"`.
- Codex'te komut `/graphify` değil `$graphify`.

## Bağlantılar

- Repo: https://github.com/Graphify-Labs/graphify
- Site: https://graphify.com
- Belgeler: https://docs.graphify.com
- Sorun giderme: https://docs.graphify.com/troubleshooting
- Sürümler: https://github.com/Graphify-Labs/graphify/releases
- Issues: https://github.com/Graphify-Labs/graphify/issues
- Video: Haftanın Popüler Repoları, 9–11 Aralık 2026 Cuma bölümü (listenin 4. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-3 bölümü](../bolumler/2026-W50-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=m2JY2KerDI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
