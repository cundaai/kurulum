---
repo: KeygraphHQ/shannon
url: https://github.com/KeygraphHQ/shannon
lisans: AGPL-3.0
surum: v3.7.0 (2026-12-02)
readme_tarihi: 2026-12-02
dogrulama: denenmedi
bolum: trend-short/t2026-12-16-5
ozet: Web uygulamalarının ve API'ların kaynak kodunu okuyup saldırı yollarını bulan ve açıkları gerçek exploit ile kanıtlayan, komut satırından yerelde çalışan açık kaynak yapay zekâ sızma testi aracı.
---

# shannon — kurulum ve ilk örnek

> **Bu belge, README'nin 2 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

> **Önemli (README'nin uyarısı):** Shannon gerçekten exploit çalıştırır. Yalnız sahibi olduğun ya da test etmek için açık yazılı iznin olan uygulama ve ortamlarda kullan. Canlı (production) sistemlerde çalıştırma.

## Ne işe yarar

Shannon, web uygulamaları ve API'lar için otonom bir yapay zekâ pentester'ıdır. README'ye göre kaynak kodu inceler, saldırı yollarını belirler ve açıkları üretime çıkmadan önce gerçek exploit'lerle kanıtlar: "exploit yoksa rapor da yok". Injection, XSS, SSRF, kimlik doğrulama ve yetkilendirme açıklarına odaklanır; PDF, Markdown, JSON ve SARIF rapor üretir; GitHub Actions ve GitLab CI/CD ile çalışabilir. Bu repo, komut satırından yerelde çalışan tam açık kaynak agent'tır. README, insan pentester'ların yerini tutmadığını ayrıca belirtiyor. Lisansı AGPL-3.0.

## Gereksinimler

README'nin Prerequisites bölümünden:

- **Docker:** worker container için gerekli.
- **Node.js 22 ya da yenisi:** önerilen `npx` akışı için.
- **Yapay zekâ sağlayıcı anahtarı:** Anthropic, OpenAI, AWS Bedrock ve kataloğundaki başka sağlayıcılar; kendi anahtarını getirirsin. README'ye göre Claude Pro/Max ve ChatGPT Plus/Pro abonelikleriyle de çalışabiliyor (reponun `docs/ai-providers.md` belgesi). xAI modelleri şu an desteklenmiyor.
- **Sağlayıcının siber güvenlik doğrulaması:** Anthropic ve OpenAI siber güvenlik işlerine anlık koruma uyguluyor; README ilk taramadan önce sağlayıcının meşru güvenlik testçileri için verdiği adımları tamamlamanı istiyor, yoksa tarama yarıda kesilebilir.

## Kurulum

Ayrı bir kurulum adımı yok; README `npx` ile çalıştırmayı öneriyor. Önce etkileşimli sihirbazla anahtarları ayarla:

```bash
npx @keygraph/shannon@latest setup
```

Kaynaktan derleme, oturum açmalı taramalar ve platform notları için README reponun Documentation bölümüne yönlendiriyor.

## İlk çalıştırma

Kaynak kodu elinde olan (ve test izni olan) bir hedefe karşı pentest başlatmak için README'deki örnek:

```bash
npx @keygraph/shannon@latest start \
  -u https://your-app.com \
  -r /path/to/your/repo
```

`-u` çalışan uygulamanın adresi, `-r` kaynak kodun klasörü. README'ye göre Shannon worker image'ını Docker Hub'dan çeker, gereken yerel altyapıyı başlatır, hedef repoyu geçici bir container'a salt okunur bağlar ve sonuçları yerel bir çalışma alanına yazar.

## Sık takılınan yerler

- Tarama yarıda kesiliyorsa: sağlayıcının siber güvenlik korumaları devreye girmiş olabilir; README'nin Prerequisites bölümündeki doğrulamayı tamamla.
- Yerel model (Ollama, vLLM, LM Studio) kullanılabiliyor ama README, talimatları güvenilir izlemeyen modellerin daha zayıf sonuç verdiğini söylüyor; katalogda olmayan model `--models-config` ile verilen bir ayar dosyasıyla tanımlanır.
- Tarama gerçek istekler gönderir ve veriyi değiştirebilir; README'nin "Safety and limitations" belgesi (reponun `docs/safety.md` dosyası) maliyet ve yan etkileri anlatıyor.

## Bağlantılar

- Repo: https://github.com/KeygraphHQ/shannon
- Site: https://keygraph.io/
- Sağlayıcı ayarları: https://github.com/KeygraphHQ/shannon/blob/main/docs/ai-providers.md
- Güvenlik ve sınırlar: https://github.com/KeygraphHQ/shannon/blob/main/docs/safety.md
- Sürümler: https://github.com/KeygraphHQ/shannon/releases
- Issues: https://github.com/KeygraphHQ/shannon/issues
- Lisans: AGPL-3.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-16-5 videosu için hazırlandı: https://www.youtube.com/shorts/VKukqODbxjo. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
