---
repo: AgnesAI-Labs/agnes-harness
url: https://github.com/AgnesAI-Labs/agnes-harness
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: 2026-W51-2
ozet: Şirket içi agent kurulumlarında her müşteriye özel işi plugin'lere koyan, komutları onaya bağlayıp her adımı kaydeden açık kaynak agent harness'ı (geliştirici önizlemesi).
---

# agnes-harness — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Agnes Harness (AGH), yapay zekâ agent'larını bir şirketin gerçek sistemlerine bağlayan ekipler (README'de Forward Deployed Engineering) için yazılmış açık kaynak bir agent harness'ıdır. Modeli, araçları, görev durumunu ve iş arayüzlerini birbirine bağlar; her kuruluma özel farkları plugin'lere koyarsın ve doğrulanmış plugin'i sonraki kurulumda yeniden kullanırsın. Komut çalıştırmak varsayılan olarak onay ister; Trace görünümü model çağrılarını, araçları ve onayları zaman çizelgesinde tutar. Web, CLI, terminal arayüzü ve SDK aynı oturumları paylaşır; MCP ve webhook desteği var. Lisansı Apache-2.0.

README açıkça söylüyor: barındırılan bir hizmet değil, kaynaktan derlenen bir geliştirici önizlemesi (pre-alpha); API'lar ve plugin arayüzleri değişebilir.

## Gereksinimler

- Node.js 24.10+ (kaynak derlemesi `.node-version`'daki sürümü mise ile kullanır).
- mise, pnpm 10.34.5 ve platformunun yerel derleme araçları (repodaki docs/guide/install.md).
- Bir model hesabı. README uyarıyor: gerçek modelle yapılan denemeler ücretlendirilebilir.

## Kurulum

README'ye göre çalıştırmadan önce güvenlik belgesini (docs/guide/security.md) oku. Repoyu klonla, sonra repo kökünde:

```sh
mise trust
mise install
mise exec -- node tools/toolchain/run.mjs install --frozen-lockfile
mise exec -- node tools/toolchain/run.mjs --filter @agnes/cli build:local
mise exec -- node agnes.mjs serve
```

## İlk çalıştırma

1. `serve` komutunun yazdığı yerel adresi tarayıcıda aç. İlk çalıştırma rehberi (docs/guide/getting-started.md) hesap kurulumu, model seçimi ve ilk oturumu anlatır; her adım atlanabilir.
2. README'nin önerdiği ilk istek: "Read this project and describe its main directories. Do not modify files or run installation commands."
3. `serve` açıkken başka bir terminalde aynı `AGH_HOME` ve `AGNES_PROFILE` ile `node agnes.mjs` terminal arayüzünü açar.

## Sık takılınan yerler

- Önceki üründen gelenler: oturumlar, plugin'ler ve ayarlar taşınmaz. Yükseltme rehberine (docs/guide/upgrade-from-previous.md) göre eski ortamı yedekleyip temiz başla.
- `E_HOME_VERSION` hatası ev klasörü düzeninden; `E_DATA_DIR_STALE` / `E_DATA_DIR_NEWER` için install belgesindeki veri biçimi kurtarma adımları (README).
- README'ye göre sıradan backend plugin'leri güvenilir kod olarak aynı süreçte çalışır; plugin'i kurmadan önce kaynağını incele.

## Bağlantılar

- Repo: https://github.com/AgnesAI-Labs/agnes-harness
- Belgeler: docs/README.md (repoda; İngilizce ve Çince)
- Hızlı başlangıç: docs/guide/quickstart.md · Güvenlik: docs/guide/security.md
- Issues: https://github.com/AgnesAI-Labs/agnes-harness/issues
- Lisans: Apache-2.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-2 bölümü](../bolumler/2026-W51-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=e1xgP7voLEc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
