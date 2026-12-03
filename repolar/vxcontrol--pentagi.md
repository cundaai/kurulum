---
repo: vxcontrol/pentagi
url: https://github.com/vxcontrol/pentagi
lisans: MIT
surum: v2.2.0 (2026-10-05)
readme_tarihi: 2026-10-22
dogrulama: denenmedi
bolum: 2026-W49-2
ozet: Yetkili güvenlik testleri için hedefi ve amacı düz yazıyla alıp işi planlayan, araçları yalıtılmış Docker ortamında çalıştıran ve rapor çıkaran, kendi sunucunda barındırılan çok agent'lı sızma testi sistemi.
---

# pentagi — kurulum ve ilk örnek

> **Bu belge, README'nin 22 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

PentAGI, kendi sunucunda çalışan, açık kaynak, çok agent'lı bir sızma testi (penetration testing) sistemi. Hedefi ve amacı düz yazıyla anlatırsın; uzmanlaşmış AI agent'lardan oluşan bir ekip işi planlar, nmap, Metasploit ve sqlmap gibi 20'den fazla profesyonel aracı yalıtılmış bir Docker sandbox'ında çalıştırır, öğrendiklerini hatırlar ve sonunda rapor verir. README hedef kitleyi güvenlik mühendisleri, sızma testçileri, araştırmacılar ve red team'ler olarak tanımlıyor ve aracın yalnız yetkili testler için olduğunu açıkça yazıyor. **Yalnız sana ait ya da test etmek için yazılı izin aldığın sistemlerde kullan**; kabul edilebilir kullanım koşulları reponun `EULA.md` dosyasında.

Model seçimi sende: 10'dan fazla bulut LLM sağlayıcısı (OpenAI, Anthropic, Gemini, AWS Bedrock, DeepSeek, Mistral, xAI…), kendi OpenAI uyumlu ağ geçidin ya da Ollama veya vLLM ile yerel modeller. Sonuçlar ve işe yarayan yaklaşımlar PostgreSQL (pgvector) içinde saklanır; isteğe bağlı Neo4j bilgi grafiği bulguları izler. REST ve GraphQL API'leriyle otomatikleştirilebilir. Lisansı MIT.

## Gereksinimler

README'deki sistem gereksinimleri:

- Docker ve Docker Compose (ya da Podman; README'de ayrı bölümü var)
- En az 2 vCPU, 4 GB RAM ve 20 GB boş disk
- İmajları ve güncellemeleri indirmek için internet erişimi
- En az bir LLM sağlayıcısı (OpenAI, Anthropic, Gemini, AWS Bedrock ya da Ollama). Arama motoru anahtarları isteğe bağlı ama README daha iyi sonuç için öneriyor.
- Kurulum aracı Docker API'sine erişmek için yetki ister: ya `sudo` ile çalıştırılır ya da kullanıcı `docker` grubuna eklenir (README bu grubun root'a denk yetki verdiğini hatırlatıyor).

README, üretim ya da güvenliğin önemli olduğu ortamlarda, agent'ların çalıştırdığı işlerin ayrı bir sunucuda yalıtıldığı iki düğümlü kurulumu "strongly recommend" diye öneriyor (rehber: `examples/guides/worker_node.md`).

## Kurulum

README iki yol anlatıyor. Adım adım tek bir rehber de var: `examples/guides/installation_configuration.md`.

**1. Kurulum aracıyla (README'nin önerdiği yol).** Terminalde çalışan etkileşimli bir kurulum aracı; sistem kontrolü, `.env` dosyası, LLM sağlayıcısı, arama motorları, güvenli kimlik bilgileri ve SSL ayarlarını yapıp her şeyi docker-compose ile başlatır. Linux (amd64, arm64), Windows (amd64) ve macOS (Intel, M serisi) için ayrı dosyalar var; bağlantılar README'nin "Using Installer" bölümünde. Linux amd64 için README'deki komutlar:

```bash
# Create installation directory
mkdir -p pentagi && cd pentagi

# Download installer
wget -O installer.zip https://pentagi.com/downloads/linux/amd64/installer-latest.zip

# Extract
unzip installer.zip

# Run interactive installer
./installer
```

Docker soketine erişim için README'nin üretimde önerdiği yol aracı root olarak çalıştırmak:

```bash
sudo ./installer
```

**2. Elle kurulum.** Çalışma klasörü aç, örnek ayar dosyalarını indir:

```bash
mkdir pentagi && cd pentagi
```

```bash
curl -o .env https://raw.githubusercontent.com/vxcontrol/pentagi/master/.env.example
```

`docker-compose.yml` üç örnek sağlayıcı dosyasını konteynere bağlar; dosya yoksa Docker yerine klasör açar. Bu yüzden README onları da indirmeni istiyor:

```bash
curl -o example.custom.provider.yml https://raw.githubusercontent.com/vxcontrol/pentagi/master/examples/configs/custom-openai.provider.yml
curl -o example.ollama.provider.yml https://raw.githubusercontent.com/vxcontrol/pentagi/master/examples/configs/ollama-llama318b.provider.yml
curl -o example.bedrock.provider.yml https://raw.githubusercontent.com/vxcontrol/pentagi/master/examples/configs/bedrock.provider.yml
```

Sonra `.env` dosyasına en az bir LLM sağlayıcısının anahtarını yaz (örneğin `OPEN_AI_KEY=<API_ANAHTARI>` ya da `ANTHROPIC_API_KEY=<API_ANAHTARI>`) ve güvenlikle ilgili değişkenleri değiştir: `COOKIE_SIGNING_SALT` rastgele bir değer olmalı; `PENTAGI_POSTGRES_USER` / `PENTAGI_POSTGRES_PASSWORD` ve `NEO4J_USER` / `NEO4J_PASSWORD` kendi değerlerin olmalı; `PUBLIC_URL` sunucunun adresi. En son compose dosyasını indirip başlat:

```bash
curl -O https://raw.githubusercontent.com/vxcontrol/pentagi/master/docker-compose.yml
docker compose up -d
```

## İlk çalıştırma

1. Tarayıcıda https://localhost:8443 adresini aç. Yeni kurulum bir yönetici hesabıyla gelir; README'de yazan varsayılan giriş bilgileriyle gir ve README'nin dediği gibi gerçek işe başlamadan önce **şifreyi hemen değiştir**. Kendi kendine kayıt yok; başka kullanıcıları yönetici açar.
2. Kenar çubuğunda **Flows** → **New Flow**.
3. Kipi seç: **Automation** hedefi baştan sona kendisi yürütür; **Assistant** adım adım senin yönlendirdiğin etkileşimli yardım (isteğe bağlı **Use Agents** ile alt görevleri uzman agent'lara dağıtır).
4. Bu flow için LLM sağlayıcısını seç ve mesaj kutusuna hedefi ve amacı yaz. README'ye göre iyi bir ilk prompt şunları içerir: hedef sistem ya da adres, değerlendirme türü, kapsam sınırları ve angajman kuralları, beklediğin sonuç (örneğin bulgu raporu). Hedef olarak yalnız sana ait ya da yazılı izin aldığın bir sistem ver.
5. Flow sayfası kendiliğinden açılır: mesajları, agent etkinliğini, araç çıktısını ve alt görevleri izlersin. Gerekirse aynı flow'un **Assistant** görünümünden durumu sorup görevi durdurabilir ya da yönü değiştirebilirsin.
6. Yeterli sonuç çıkınca flow sayfasındaki **Report** menüsünden raporu web görünümünde aç, kopyala ya da Markdown veya PDF olarak indir.

Sık tekrarlanan işler için yeni flow formundaki şablon seçicisi kayıtlı şablonla mesaj kutusunu doldurur (**Templates**).

## Sık takılınan yerler

- `pentagi-network`, `observability-network` ya da `langfuse-network` hatası: önce ana `docker-compose.yml` çalıştırılmalı ki bu ağlar oluşsun; Langfuse, Graphiti ve gözlem servislerinin compose dosyaları ondan sonra (README).
- En az bir LLM sağlayıcısı ayarlanmadan PentAGI çalışmaz (README).
- Arayüz ve servisler varsayılan olarak yalnız `127.0.0.1`'e bağlanır; başka makineden erişmek için README'nin "Accessing PentAGI from External Networks" adımları gerekir. README'ye göre flow sandbox'ları ise localhost'a bağlı değildir: her flow `28000`–`29999` aralığından iki TCP portu tüm arayüzlerde açar ve Docker bu portları `ufw` kurallarının etrafından geçirir. Bu aralığı sunucunun önündeki bir güvenlik duvarıyla ya da `DOCKER-USER` zinciriyle kısıtla.
- `docker-compose.yml` PentAGI servisini `docker.sock` erişimi için root olarak çalıştırır; Docker'a TCP ile bağlanıyorsan root yetkisini kaldırabilirsin (README).
- macOS indirilen kurulum aracını işaretlerse README yalnız resmî bağlantıları kullanmanı, işlemciye uygun arşivi seçmeni ve açmadan önce `backend/docs/installer/installer-troubleshooting.md` rehberine bakmanı söylüyor.
- `PROXY_URL` yalnız backend'in kendi isteklerini proxy'den geçirir; agent'ların komut çalıştırdığı sandbox konteynerleri bunu kullanmaz. Dış ağdan yalıtım gerekiyorsa çıkış trafiğini ağ seviyesinde kısıtla (README).

## Bağlantılar

- Repo: https://github.com/vxcontrol/pentagi
- Site: https://pentagi.com
- Kurulum rehberi: https://github.com/vxcontrol/pentagi/blob/main/examples/guides/installation_configuration.md
- İki düğümlü kurulum: https://github.com/vxcontrol/pentagi/blob/main/examples/guides/worker_node.md
- Kullanım koşulları: https://github.com/vxcontrol/pentagi/blob/main/EULA.md
- Sürümler: https://github.com/vxcontrol/pentagi/releases (son sürüm v2.2.0, 5 Ekim 2026)
- Issues: https://github.com/vxcontrol/pentagi/issues
- Video: Haftanın Popüler Repoları, 30 Kasım – 2 Aralık 2026 Çarşamba bölümü (listenin 1. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-2 bölümü](../bolumler/2026-W49-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=tqC0qDgWUKs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
