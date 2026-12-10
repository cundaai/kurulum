---
repo: rancher/rancher
url: https://github.com/rancher/rancher
lisans: Apache-2.0
surum: v2.16.0 (2026-11-30)
readme_tarihi: 2026-11-30
dogrulama: denenmedi
bolum: trend-short/t2026-12-09-10
ozet: Container'ları production'da çalıştıran ekipler için Kubernetes'i her ortamda çalıştırmayı kolaylaştıran açık kaynak container yönetim platformu.
---

# Rancher — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Rancher, container'ları production'da çalıştıran kurumlar için yapılmış açık kaynak bir container yönetim platformudur. README'ye göre Kubernetes'i her yerde çalıştırmayı, BT gereksinimlerini karşılamayı ve DevOps ekiplerinin işini kolaylaştırır. Son kararlı sürüm v2.16.0 (`rancher/rancher:v2.16.0` / `rancher/rancher:stable`). Lisansı Apache-2.0.

## Gereksinimler

- Hızlı deneme için Docker.
- Desteklenen işletim sistemi sürümleri için Support Matrix'e, donanım ve yazılım gereksinimleri için Installation Requirements belgesine bak (bağlantılar aşağıda; README ayrıntıyı oraya bırakıyor).

## Kurulum

Hızlı başlangıç (README "Quick Start"):

```bash
sudo docker run -d --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher
```

Bütün kurulum seçenekleri (production kurulumları dahil) "Installing/Upgrading Rancher" belgesinde: https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade

## İlk çalıştırma

Container ayağa kalkınca tarayıcıda https://localhost adresini aç. Kullanımın ayrıntıları Rancher belgelerinde.

## Sık takılınan yerler

- Hızlı başlangıç komutu container'ı `--privileged` ile ve 80/443 portlarında çalıştırır; o portları kullanan başka bir servis varsa çakışır.

## Bağlantılar

- Repo: https://github.com/rancher/rancher
- Belgeler: https://ranchermanager.docs.rancher.com/
- Support Matrix: https://rancher.com/support-matrix/
- Gereksinimler: https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade/installation-requirements
- Issues: https://github.com/rancher/rancher/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-09-10 videosu için hazırlandı: https://www.youtube.com/shorts/gVAL6-hWbzM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
