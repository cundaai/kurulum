---
repo: citrolabs/ego-lite
url: https://github.com/citrolabs/ego-lite
lisans: MIT
surum: v2.3.0 (2026-12-08)
readme_tarihi: 2026-12-19
dogrulama: denenmedi
bolum: 2026-W53-3
ozet: Sen kendi sekmelerinde gezerken agent'ların aynı tarayıcıda ayrı alanlarda çalıştığı tarayıcı.
---

# ego lite — kurulum ve ilk örnek

> **Bu belge, README'nin 19 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

ego lite, senin ve agent'larının birlikte kullandığı bir tarayıcı. Her agent kendi yalıtılmış alanında (Space) çalışıyor; sen gezinirken sekmelerine karışmıyor. Claude Code, Codex ve Cursor gibi agent'lar tarayıcıya `ego-browser` skill'iyle bağlanıyor. Hangi alanda agent çalıştığını görüyor, istediğinde devralıyor ya da durduruyorsun. Repodaki içerik MIT lisanslı; README'ye göre tarayıcının kendisi ayrı, ücretsiz bir indirme.

## Gereksinimler

- macOS (Apple Silicon ya da Intel) ya da Windows. Linux yol haritasında.
- Claude Code, Codex ya da Cursor gibi bir agent.
- `npx` yolu için Node.js.

## Kurulum

Uygulamayı indirmek için README'deki düğmeleri ya da https://lite.ego.app adresini kullan. Kurulum, `ego-browser` skill'ini bilgisayarındaki agent'lara kendisi ekliyor.

Yalnız skill'i kurmak için:

```bash
npx skills add citrolabs/ego-lite
```

İlk tarayıcı görevinde agent seni uygulamanın kurulumuna yönlendirir.

Kurulumu agent'a yaptırmak istersen README'nin verdiği metin:

```
Set up ego lite for me: https://github.com/citrolabs/ego-lite

Read `skills/ego-browser/references/install.md` and follow the steps to install ego lite.
```

## İlk çalıştırma

İlk açılışta Chrome verilerini taşımak isteyip istemediğini soruyor. Evet dersen oturumların, çerezlerin, uzantıların ve yer imlerin taşınıyor; agent da bu oturumlara erişiyor.

Sonra agent'ında `/ego-browser` yaz, boşluk bırak ve işi düz cümleyle anlat. README'nin örneği:

```
ego-browser follow @ego_lite on x.com for me
```

## Sık takılınan yerler

- Chrome verilerini taşırsan agent açık hesaplarında işlem yapabilir. Önce taşımadan, önemsiz bir hesapla dene.
- README'ye göre tarama verileri cihazında kalıyor; uygulama sınırlı kullanım bilgisi topluyor (örneğin varsayılan tarayıcı yapıp yapmadığın).

## Bağlantılar

- Repo: https://github.com/citrolabs/ego-lite
- Site: https://lite.ego.app
- Belgeler: https://lite.ego.app/document/
- Tartışmalar: https://github.com/citrolabs/ego-lite/discussions

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-3 bölümü](../bolumler/2026-W53-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=CVk_HqmWe7o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
