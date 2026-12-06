---
repo: Kanaries/graphic-walker
url: https://github.com/Kanaries/graphic-walker
lisans: Apache-2.0
surum: v0.6.0 (2026-11-12)
readme_tarihi: 2026-11-17
dogrulama: denenmedi
bolum: yerine/y2026-W49
ozet: Sürükle bırakla veri keşfi ve grafik kurmayı sağlayan, tek bir React component'ı olarak uygulamaya gömülebilen açık kaynak görsel analiz aracı.
---

# graphic-walker — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Graphic Walker, GitHub açıklamasında kendini "An open source alternative to Tableau" diye tanıtıyor. README'ye göre veriyi sürükle bırakla ya da doğal dille sorarak inceleyip görselleştirmeye yarıyor. README farkını şöyle anlatıyor: tek bir React component'ı olarak uygulamana kolayca gömülüyor; amacı ağır bir BI platformu olmak değil, gömmesi kolay, hafif bir araç olmak.

README'nin saydığı başlıca özellikler: keşif amaçlı veri analizi için sürükle bırak arayüzü, bir örüntünün neden oluştuğunu inceleyen Data Explainer, hesaplamayı web worker'larla yaparak yalnız frontend uygulaması olarak kullanılabilme, sorguları kendi hesaplama servisine gönderebilme, açık ve koyu tema, GeoJSON ve TopoJSON ile harita görselleştirmesi, doğal dil ve sohbet arayüzü, vega-lite tabanlı grafik kurma ve elle yazılabilen grafik tanımı (TerseSpec). Lisansı Apache-2.0.

## Gereksinimler

- README ayrı bir gereksinim listesi vermiyor.
- Kurulumsuz denemek için bir tarayıcı; README çevrimiçi sürümü gösteriyor (https://graphic-walker.kanaries.net).
- Kendi uygulamana gömmek için bir React projesi ve `yarn` ya da `npm` (README'deki kurulum komutları bunlarla yazılmış).
- Bağımsız uygulama olarak derlemek için reponun bir kopyası ve `yarn`.

## Kurulum

Kurulum yapmadan kullanmak için README çevrimiçi sürümü öneriyor: https://graphic-walker.kanaries.net (örnekler: https://graphic-walker.kanaries.net/examples/).

Kendi uygulamana component olarak eklemek için (README'de "Method 2"):

```bash
yarn add @kanaries/graphic-walker

# or

npm i --save @kanaries/graphic-walker
```

Bağımsız uygulama olarak derlemek için (README'de "Method 1"). Komutlar reponun kopyasında çalıştırılır; README kopyalama adımını ayrıca yazmıyor:

```bash
yarn install

yarn workspace @kanaries/graphic-walker build
```

Yerelde geliştirme kipinde denemek için README'deki komut; ilk satır komutun `packages/graphic-walker` klasöründe çalıştırılacağını gösteriyor:

```bash
# packages/graphic-walker
npm run dev
```

## İlk çalıştırma

Kod yazmadan, README'nin "Usage for end users" bölümündeki adımlarla:

1. Çevrimiçi sürümü aç: https://graphic-walker.kanaries.net
2. **Create Dataset**'e tıkla; bir CSV ya da JSON dosyası bırak ya da örnek veri setlerinden birini seç. Önizlemeye bak, sonra **Use This Dataset**'e tıkla.
3. **Data** sekmesinde satırları ve alan türlerini gözden geçir.
4. **Visualization** sekmesinde bir alanı **X-Axis**'e, bir alanı **Y-Axis**'e sürükle. README'nin örneği Bike Sharing veri setini kullanıyor: `month` X eksenine, `registered` Y eksenine konuyor ve toplama işlevi **mean** seçiliyor.
5. Çalışmanı saklamak için **Save As File**'a tıkla; sonra yeniden açmak için **Import Graphic Walker File** kullanılır.

Kendi uygulamanda, README'deki örnek:

```typescript
import { GraphicWalker } from '@kanaries/graphic-walker';

const YourEmbeddingApp: React.FC<IYourEmbeddingAppProps> = props => {
    const { data, fields } = props;
    return <GraphicWalker
        data={data}
        fields={fields}
        chart={graphicWalkerSpec}
        i18nLang={langStore.lang}
        defaultTab="data"
    />;
}

export default YourEmbeddingApp;
```

README'ye göre `data` anahtar-değer nesnelerinden oluşan bir dizidir ve `fields` ile birlikte verilir.

## Sık takılınan yerler

- README'nin kendi ifadesiyle amaç ağır bir BI platformu olmak değil; gömmesi kolay, hafif bir araç. README ayrıca Graphic Walker'ın temelde elle veri keşfi yazılımı olduğunu söylüyor.
- Hesaplama varsayılan olarak tarayıcıda yapılır (README: çoğunlukla WebWorker ile). Sunucu tarafında hesaplama için `computation` özelliğine kendi işlevini verirsin; README bu durumda `fields` özelliğinin de verilmesini istiyor.
- Kendi veritabanına bağlamak isteyenleri README ayrı bir SDK'ye yönlendiriyor: https://github.com/Kanaries/gw-dsl-parser (README'ye göre grafik tanımını SQL'e çevirir).
- Arayüz dili: README'nin saydığı hazır diller İngilizce, Japonca ve Çince; `i18nLang` ile seçilir. Listede Türkçe yok; başka bir dil için kendi kaynaklarını `i18nResources` ile verirsin.
- Lisans: README, `LICENSE` dosyasının yanında Kanaries logoları için ayrı bir `LICENSE2` dosyasına bakılmasını söylüyor.

## Bağlantılar

- Repo: https://github.com/Kanaries/graphic-walker
- README: https://github.com/Kanaries/graphic-walker#readme
- Çevrimiçi sürüm: https://graphic-walker.kanaries.net
- Örnekler: https://graphic-walker.kanaries.net/examples/
- Site: https://kanaries.net/graphic-walker
- Sürümler: https://github.com/Kanaries/graphic-walker/releases
- Sorunlar: https://github.com/Kanaries/graphic-walker/issues
- Lisans: Apache-2.0 (https://github.com/Kanaries/graphic-walker/blob/main/LICENSE)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki ["Boşuna para ödeme" derlemesi y2026-W49](../bolumler/yerine-y2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=JuD9enENjDk. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
