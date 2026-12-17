---
repo: beenuar/AiSOC
url: https://github.com/beenuar/AiSOC
lisans: AGPL-3.0
surum: v24.4.0 (2026-12-08)
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: 2026-W51-2
ozet: Güvenlik kayıtlarını toplayıp tehditleri yakalayan, her olayı kaydı tutulan bir yapay zekâ agent'ıyla inceleyen ve insan onayına yanıt öneren, kendi sunucunda kurulan açık kaynak güvenlik operasyon merkezi.
---

# AiSOC — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

AiSOC, kendi sunucunda kurulan açık kaynak bir yapay zekâ destekli güvenlik operasyon merkezidir (SOC). Güvenlik araçlarından gelen kayıtları alır, normalleştirir, kural kütüphanesiyle tarar, tetiklenenleri olaylara gruplar ve her olayı bir yapay zekâ agent'ıyla inceler; agent'ın her prompt'u ve araç çağrısı kaydedilir. Önerilen yanıt bir insan onaylamadan hiçbir ürüne gitmez. README'ye göre temel kurulum hiçbir anahtar istemez: CISA KEV tehdit akışı ve yerel bir model (Ollama ile yaklaşık 2 GB'lık `llama3.2:3b`) birlikte gelir. Claude, Cursor ve Continue için bir MCP sunucusu da var. Lisansı AGPL-3.0.

## Gereksinimler

- Docker Compose v2; Docker sanal makinesinde 8 GB bellek ve 20 GB boş disk (temel profil).
- `python3` (3.9+) ve `bash`. `make doctor` hepsini denetler.
- İlk çalıştırma yaklaşık 2 GB'lık bir model indirir.

## Kurulum

README'deki hızlı başlangıç:

```bash
git clone https://github.com/beenuar/AiSOC && cd AiSOC
make up
```

`make up` bir `.env` dosyası oluşturur, içindeki gizli değerleri senin makinende üretir, bir yönetici hesabı açar ve parolasını yalnız bir kez ekrana yazar. Parolayı kaybedersen: `make bootstrap ARGS=--reset-password`.

Docker olmadan, tek bir uyarıyı çevrimdışı olarak agent hattından geçiren deneme (README):

```bash
pip install aisoc-sandbox && aisoc-sandbox demo
```

Kurulu hiçbir şey olmayan bir makinede önkoşulları da kuran tek satırlık script'ler README'de (Windows için `install.ps1`, Linux ve macOS için `install.sh`); GitHub Codespaces'te de `make up` çalışır.

## İlk çalıştırma

1. Kurulumun çalıştığını kanıtla: `make smoke` bir olayı ingest API'ına gönderir ve uyarıya dönüşene kadar her aşamayı PASS ya da FAIL olarak yazar.
2. `make up`'ın yazdığı adreste oturum aç. Hiçbir kaynak bağlı değilse bir kurulum sihirbazı açılır.
3. Sihirbazda **Load sample data** düğmesine bas: beş senaryo gerçek bir bağlayıcının yolundan geçip uyarıya dönüşür.

Daha büyük profiller: `make up-full` (22 servis, yaklaşık 12 GB), `make up && make demo` (etiketli sentetik veri).

## Sık takılınan yerler

- Bir port doluysa kurulum durmaz; README'ye göre AiSOC boş bir port seçer ve konsol adresini ona göre yazar.
- Takıldığında `make doctor`.
- README dürüstçe söylüyor: birlikte gelen yerel model büyük bir model değil; barındırılan sağlayıcılarla hiç denenmemiş.

## Bağlantılar

- Repo: https://github.com/beenuar/AiSOC
- Belgeler: https://beenuar.github.io/AiSOC/docs/installation
- Teknik rehber (PDF): https://raw.githubusercontent.com/beenuar/AiSOC/main/apps/web/public/papers/aisoc-technical-guide.pdf
- Sürümler: https://github.com/beenuar/AiSOC/releases (son sürüm v24.4.0, 8 Aralık 2026)
- Issues: https://github.com/beenuar/AiSOC/issues
- Lisans: AGPL-3.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-2 bölümü](../bolumler/2026-W51-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=e1xgP7voLEc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
