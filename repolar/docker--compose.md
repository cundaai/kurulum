---
repo: docker/compose
url: https://github.com/docker/compose
lisans: Apache-2.0
surum: v5.8.1 (2026-11-27)
readme_tarihi: 2026-07-16
dogrulama: denenmedi
bolum: 2026-W48
ozet: Birden çok container'dan oluşan uygulamaları tek bir Compose dosyasında tanımlayıp `docker compose up` ile tek komutta ayağa kaldıran Docker aracı.
---

# compose — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Temmuz 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Docker Compose, birden çok container'dan oluşan uygulamaları Docker üzerinde çalıştırmaya yarar. Uygulamanı oluşturan container'ların nasıl ayarlanacağını (hangi imaj, hangi port, hangi klasör) Compose dosya biçimiyle bir `compose.yaml` dosyasına yazarsın; sonra bütün uygulamayı tek komutla başlatırsın: `docker compose up`. Dosya biçimi açık bir spesifikasyon: [compose-spec.io](https://compose-spec.io).

Bu repo Go ile yazılmış güncel sürüm; eski Python sürümü (v1) `v1` dalında duruyor. README'nin notuna göre Docker Swarm yeni Compose spesifikasyonunu benimsemedi, bu yüzden bazı yeni Compose özellikleri Swarm kullanıcılarına açık değil. Lisansı Apache-2.0.

## Gereksinimler

- Docker. Windows ve macOS'ta Docker Compose, [Docker Desktop](https://www.docker.com/products/docker-desktop/) ile birlikte gelir; ayrıca kurman gerekmez.
- Linux'ta Docker Engine kurulu olmalı; Compose bir Docker CLI plugin'i olarak eklenir (aşağıda).

## Kurulum

**Windows ve macOS:** Docker Desktop'ı kur; Compose içinde gelir.

**Linux:** README hazır bir kurulum komutu vermiyor, adımları elle anlatıyor:

1. Bu reponun [release sayfasından](https://github.com/docker/compose/releases) işletim sistemine ve işlemcine uygun binary dosyasını indir.
2. Dosyanın adını `docker-compose` yap ve `$HOME/.docker/cli-plugins` klasörüne kopyala.
3. Bütün kullanıcılar için kurmak istersen bunun yerine şu klasörlerden birine kopyala (README'deki liste):

```text
/usr/local/lib/docker/cli-plugins  OR  /usr/local/libexec/docker/cli-plugins
/usr/lib/docker/cli-plugins        OR  /usr/libexec/docker/cli-plugins
```

4. Gerekirse indirdiğin dosyayı `chmod +x` ile çalıştırılabilir yap.

Dağıtımların paket yöneticisiyle kurulum gibi başka yollar README'de yok; ayrıntılı kurulum için Docker'ın belgelerine bak: https://docs.docker.com/compose/

## İlk çalıştırma

README, Compose kullanımını üç adım olarak anlatıyor:

1. Uygulamanın ortamını bir `Dockerfile` ile tanımla; böylece her yerde aynı şekilde kurulur.
2. Uygulamanı oluşturan servisleri bir `compose.yaml` dosyasına yaz; birlikte, yalıtılmış bir ortamda çalışsınlar.
3. `docker compose up` komutunu çalıştır; Compose bütün uygulamayı başlatır.

README'deki örnek Compose dosyası (bir web servisi ve bir Redis):

```yaml
services:
  web:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - .:/code
  redis:
    image: redis
```

Bu dosyanın durduğu klasörde (yanında bir `Dockerfile` ile) `docker compose up` çalıştırınca `web` servisi bu klasörden derlenir ve 5000 portundan açılır, `redis` servisi hazır imajdan başlar. README bu örnek için uygulama kodu ya da `Dockerfile` vermiyor; onları kendin yazarsın.

## Sık takılınan yerler

- Linux'ta binary'yi kopyaladıktan sonra `docker compose` çalışmıyorsa dosyanın adının tam `docker-compose` olduğuna, doğru `cli-plugins` klasöründe durduğuna ve çalıştırılabilir olduğuna (`chmod +x`) bak (README).
- Docker Swarm kullanıyorsan bazı yeni Compose özellikleri çalışmaz; Swarm artık Docker Inc. tarafından geliştirilmiyor (README'deki not).
- Eski `docker-compose` (Python, v1) ile bu sürüm aynı şey değil; eski sürüm yalnız `v1` dalında.

## Bağlantılar

- Repo: https://github.com/docker/compose
- Belgeler: https://docs.docker.com/compose/
- Compose dosya biçimi: https://compose-spec.io
- Docker Desktop: https://www.docker.com/products/docker-desktop/
- Sürümler: https://github.com/docker/compose/releases (son sürüm v5.8.1, 27 Kasım 2026)
- Issues: https://github.com/docker/compose/issues · Katkı: CONTRIBUTING.md
- Eski Python sürümü: https://github.com/docker/compose/tree/v1
- Video: Haftanın Popüler Repoları, 23–29 Kasım 2026 bölümü (listenin 6. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W48 bölümü](../bolumler/2026-W48.md) videosu için hazırlandı: https://www.youtube.com/watch?v=qD5hwLwbUyM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
