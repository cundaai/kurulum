---
repo: appwrite/appwrite
url: https://github.com/appwrite/appwrite
lisans: BSD-3-Clause
surum: 2.7.4 (2026-11-19)
readme_tarihi: 2026-11-12
dogrulama: denenmedi
bolum: 2026-W49-2
ozet: Kimlik doğrulama, veritabanı, dosya depolama, fonksiyonlar, mesajlaşma, realtime ve hosting'i tek yerde veren, Docker ile kendi sunucuna kurulabilen ve MCP ile agent'lara açılan açık kaynak backend platformu.
---

# appwrite — kurulum ve ilk örnek

> **Bu belge, README'nin 12 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Appwrite, uygulama geliştirmek için gereken backend parçalarını tek platformda toplar: kullanıcı girişi (e-posta, SMS, OAuth, anonim oturum, magic URL), veritabanları, dosya depolama, sunucusuz fonksiyonlar, mesajlaşma, realtime abonelikler, site hosting ve trafik kuralları. README kendini "MCP and agent-first" diye tanımlıyor: MCP sunucusu sayesinde Cursor, Claude Code, Codex gibi coding agent'lar canlı bir Appwrite projesinde veritabanı sorgulayıp değişiklik yapabilir. Web, Flutter, Apple, Android, React Native ve Unity istemci SDK'ları; Node.js, Python, Dart, PHP, Ruby, .NET, Go, Swift, Kotlin ve Rust sunucu SDK'ları var. Yönetilen bulut sürümü de var; bu belge README'nin Self-Hosting bölümüne göre kendi makinende kurulumu anlatır. Lisansı BSD-3-Clause.

## Gereksinimler

- Docker çalıştırabilen herhangi bir işletim sistemi ve kurulu Docker (README: Docker Desktop ya da Docker CLI).
- Kurulum sihirbazı için yerelde 20080 portu; kurulumdan sonra konsol http://localhost adresinde açılır.
- Uzak bir sunucuya kuruyorsan SSH erişimi (sihirbaz portunu dışarı açmak yerine SSH tüneli kullanılır).

## Kurulum

Kurulum tek bir Docker komutu. Komut, kurulum sihirbazını yalnız localhost'ta 20080 portunda açar ve terminale tek kullanımlık bir kurulum anahtarı içeren bir adres yazar. Ayarlar, bulunduğun klasörde açılan `appwrite` klasörüne yazılır.

macOS ve Linux:

```bash
docker run -it --rm \
    --publish 127.0.0.1:20080:20080 \
    --volume /var/run/docker.sock:/var/run/docker.sock \
    --volume "$(pwd)"/appwrite:/usr/src/code/appwrite:rw \
    --entrypoint="install" \
    appwrite/appwrite:2.7.2
```

Windows CMD:

```cmd
docker run -it --rm ^
    --publish 127.0.0.1:20080:20080 ^
    --volume //var/run/docker.sock:/var/run/docker.sock ^
    --volume "%cd%"/appwrite:/usr/src/code/appwrite:rw ^
    --entrypoint="install" ^
    appwrite/appwrite:2.7.2
```

Windows PowerShell:

```powershell
docker run -it --rm `
    --publish 127.0.0.1:20080:20080 `
    --volume /var/run/docker.sock:/var/run/docker.sock `
    --volume ${pwd}/appwrite:/usr/src/code/appwrite:rw `
    --entrypoint="install" `
    appwrite/appwrite:2.7.2
```

Not: README'deki komutlar `appwrite/appwrite:2.7.2` imajını gösteriyor; GitHub'daki son sürüm 2.7.4 (19 Kasım 2026). Komutları README'deki gibi bıraktık; yeni sürüm için Releases sayfasına bak.

Elle ya da üretim için özel kurulum isteyenler için README, ortam değişkenleri belgesini ve hazır `docker-compose.yml` ile `.env` dosyalarını gösteriyor (bağlantılar aşağıda). DigitalOcean, Akamai, AWS Marketplace gibi hazır marketplace kurulumları ve AWS, Google Cloud, Azure, Coolify, Dokploy rehberleri de README'nin One-Click Setups bölümünde.

## İlk çalıştırma

1. Kurulum komutu çalışırken terminalde yazan adresi (tek kullanımlık anahtarı içerir) tarayıcıda aç ve sihirbazı tamamla.
2. Kurulumdan sonra http://localhost adresinden Appwrite konsoluna gir. README'ye göre Linux dışı makinelerde sunucunun açılması kurulumdan sonra birkaç dakika sürebilir.
3. Konsolda yeni bir proje oluştur, sonra kullandığın platformun hızlı başlangıç rehberini izle (Web, Next.js, React, Vue, Flutter, React Native, Apple, Android, Node.js, Python, Go, Rust ve diğerleri; liste README'nin Getting Started tablosunda).
4. Agent bağlamak için: README'deki uzak MCP sunucusu (`https://mcp.appwrite.io/`) Appwrite'ın bulut hizmeti içindir; kendi sunucunda README "local MCP server" belgesine yönlendiriyor (bağlantı aşağıda). Agent'ların SDK çağrılarını doğru üretmesi için README dile özel agent skill'lerini öneriyor:

```bash
npx skills add appwrite/agent-skills
```

## Sık takılınan yerler

- Kurulum ya da yükseltme `client version 1.52 is too new. Maximum supported API version is 1.42` gibi bir hatayla durursa imajın içindeki Docker CLI, makinendeki Docker Engine'den yenidir. Hata mesajındaki en yüksek sürümü `DOCKER_API_VERSION` ile ver (ya da Docker'ı güncelle). README'deki örnek:

```bash
docker run -it --rm \
    --env DOCKER_API_VERSION=1.42 \
    --publish 127.0.0.1:20080:20080 \
    --volume /var/run/docker.sock:/var/run/docker.sock \
    --volume "$(pwd)"/appwrite:/usr/src/code/appwrite:rw \
    --entrypoint="install" \
    appwrite/appwrite:2.7.2
```

   Yükseltmede aynı `--env DOCKER_API_VERSION=...` bayrağını `--entrypoint="upgrade"` ile kullan.
- Uzak sunucuda 20080 portunu bütün ağ arayüzlerine açma; README `127.0.0.1:20080` için SSH tüneli öneriyor.
- Eski bir sürümden yükseltiyorsan kurulumdan sonra Appwrite'ın migration aracını çalıştırman gerekir (README "Upgrade from an Older Version").

## Bağlantılar

- Repo: https://github.com/appwrite/appwrite
- Site ve belgeler: https://appwrite.io · https://appwrite.io/docs
- Kendi sunucunda ortam değişkenleri: https://appwrite.io/docs/advanced/self-hosting/configuration/environment-variables
- Hazır dosyalar: https://appwrite.io/install/compose · https://appwrite.io/install/env
- Kendi sunucunda MCP: https://appwrite.io/docs/advanced/self-hosting/mcp
- Yükseltme: https://appwrite.io/docs/advanced/self-hosting/production/updates
- Agent skill'leri ve AI araçları: https://appwrite.io/docs/tooling/ai/skills · https://appwrite.io/docs/tooling/ai
- Sürümler: https://github.com/appwrite/appwrite/releases (son sürüm 2.7.4, 19 Kasım 2026)
- Issues: https://github.com/appwrite/appwrite/issues · Discord: https://appwrite.io/discord
- Video: Haftanın Popüler Repoları, 30 Kasım – 2 Aralık 2026 Çarşamba bölümü (listenin 8. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-2 bölümü](../bolumler/2026-W49-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=tqC0qDgWUKs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
