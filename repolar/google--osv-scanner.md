---
repo: google/osv-scanner
url: https://github.com/google/osv-scanner
lisans: Apache-2.0
surum: v2.8.1 (2026-12-22)
readme_tarihi: 2026-12-21
dogrulama: denenmedi
bolum: trend-short/t2027-01-01-8
ozet: Projenin kullandığı paketlerdeki bilinen güvenlik açıklarını OSV veritabanıyla bulan komut satırı aracı.
---

# osv-scanner — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OSV-Scanner, projendeki paket dosyalarını okur ve OSV.dev veritabanında bilinen açığı olan bağımlılıkları listeler. C/C++, Go, Java, JavaScript, PHP, Python, Ruby ve Rust gibi dilleri; npm, pip, Maven, Cargo ve NuGet gibi paket yöneticilerini destekler. Container image'larını ve paket lisanslarını da denetler, hangi sürüme yükseltileceğini önerir. Lisansı Apache-2.0.

## Gereksinimler

- Hazır dosyayla kurulumda ek gereksinim yazılmıyor.
- Kaynaktan kurmak için Go.
- İnternet bağlantısı (çevrimdışı kullanım için veritabanını bir kez indirmek yeterli).

## Kurulum

README, sistemine uygun hazır dosyayı Releases sayfasından indirmeni öneriyor: https://github.com/google/osv-scanner/releases

Kaynaktan kurmak istersen:

```bash
CGO_ENABLED=0 go install github.com/google/osv-scanner/v2/cmd/osv-scanner@latest
```

## İlk çalıştırma

Bir proje klasörünü alt klasörleriyle taramak (README'deki baştaki `$` işareti komutun parçası değil):

```bash
$ osv-scanner scan source -r /path/to/your/dir
```

Container image taramak:

```bash
$ osv-scanner scan image my-image-name:tag
```

Paket lisanslarının özeti:

```bash
osv-scanner --licenses path/to/repository
```

Çevrimdışı tarama:

```bash
osv-scanner --offline --download-offline-databases ./path/to/your/dir
```

npm için yükseltme önerisi:

```bash
$ osv-scanner fix \
    --max-depth=3 \
    --min-severity=5 \
    --ignore-dev  \
    --strategy=in-place \
    -L path/to/package-lock.json
```

`fix` komutunu çalıştırmadan önce değişikliklerini commit'le ki farkı görebilesin (bu bizim önerimiz).

## Bağlantılar

- Repo: https://github.com/google/osv-scanner
- Belgeler: https://google.github.io/osv-scanner/
- Desteklenen diller ve dosyalar: https://google.github.io/osv-scanner/supported-languages-and-lockfiles/
- Veritabanı: https://osv.dev
- Issues: https://github.com/google/osv-scanner/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-01-8 videosu için hazırlandı: https://www.youtube.com/shorts/ThsJzbSTA3o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
