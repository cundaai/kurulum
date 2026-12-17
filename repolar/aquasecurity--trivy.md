---
repo: aquasecurity/trivy
url: https://github.com/aquasecurity/trivy
lisans: Apache-2.0
surum: v0.77.0 (2026-12-01)
readme_tarihi: 2026-04-24
dogrulama: denenmedi
bolum: trend-short/t2026-12-16-10
ozet: Container image'larında, dosya sisteminde, Git repolarında, sanal makine imajlarında ve Kubernetes'te bilinen açıkları, hatalı ayarları, gizli anahtarları ve lisansları bulan açık kaynak güvenlik tarayıcısı.
---

# trivy — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Nisan 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Trivy, README'ye göre kapsamlı bir güvenlik tarayıcısıdır. Tarayabildiği hedefler: container image'ları, dosya sistemi, uzak Git repoları, sanal makine imajları ve Kubernetes. Bulabildikleri: kullanılan işletim sistemi paketleri ve yazılım bağımlılıkları (SBOM), bilinen açıklar (CVE), IaC sorunları ve hatalı ayarlar, gizli bilgiler (secrets) ve yazılım lisansları. Yaygın programlama dillerinin, işletim sistemlerinin ve platformların çoğunu destekler. GitHub Actions, Kubernetes operator ve VS Code plugin'i gibi entegrasyonları var. Lisansı Apache-2.0.

## Gereksinimler

- Kurulum yoluna göre Homebrew, Docker ya da işletim sistemin için hazır dosya. Bütün seçenekler Trivy'nin Installation sayfasında.

## Kurulum

README'deki popüler örnekler:

```bash
brew install trivy
```

```bash
docker run aquasec/trivy
```

Ya da hazır dosyayı https://github.com/aquasecurity/trivy/releases/latest/ adresinden indir. Diğer yollar için https://trivy.dev belgelerindeki Installation sayfasına bak.

## İlk çalıştırma

Genel kullanım (README):

```bash
trivy <target> [--scanners <scanner1,scanner2>] <subject>
```

1. Bir container image'ını tara:

```bash
trivy image python:3.4-alpine
```

2. Bir proje klasöründe açık, gizli bilgi ve hatalı ayar ara:

```bash
trivy fs --scanners vuln,secret,misconfig myproject/
```

3. Bir Kubernetes cluster'ının özet raporunu al:

```bash
trivy k8s --report summary cluster
```

## Sık takılınan yerler

- Canary sürümler main dalına her gönderimde üretilir ama README'ye göre kritik hatalar içerebilir; canlı ortamda kullanılması önerilmez.

## Bağlantılar

- Repo: https://github.com/aquasecurity/trivy
- Belgeler: https://trivy.dev
- Sürümler: https://github.com/aquasecurity/trivy/releases
- GitHub Actions: https://github.com/aquasecurity/trivy-action
- Kubernetes operator: https://github.com/aquasecurity/trivy-operator
- Issues: https://github.com/aquasecurity/trivy/issues
- Lisans: Apache-2.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-16-10 videosu için hazırlandı: https://www.youtube.com/shorts/JmywMlTCXcI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
