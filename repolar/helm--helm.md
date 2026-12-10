---
repo: helm/helm
url: https://github.com/helm/helm
lisans: Apache-2.0
surum: v4.3.3 (2026-12-06)
readme_tarihi: 2026-05-22
dogrulama: denenmedi
bolum: 2026-W50-2
ozet: Kubernetes uygulamalarını chart adı verilen hazır paketlerle kuran, güncelleyen ve yöneten Kubernetes paket yöneticisi.
---

# Helm — kurulum ve ilk örnek

> **Bu belge, README'nin 22 Mayıs 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Helm, chart'ları yöneten bir araçtır; chart, önceden ayarlanmış Kubernetes kaynaklarından oluşan bir pakettir. README onu "Kubernetes için apt/yum/homebrew" diye anlatır. Hazır paketlenmiş popüler yazılımları Kubernetes'te çalıştırmak, kendi uygulamanı chart olarak paylaşmak, tekrarlanabilir kurulumlar yapmak, manifest dosyalarını yönetmek ve sürümleri (release) yönetmek için kullanılır. Helm şablonlarını işler ve Kubernetes API'siyle konuşur; dizüstü bilgisayarında, CI/CD'de ya da istediğin yerde çalışır. Bir chart en az bir paket tanımı (`Chart.yaml`) ve Kubernetes manifest'leri içeren bir ya da daha çok şablondan oluşur; chart'lar diskte durabilir ya da uzak chart repolarından çekilebilir. Lisansı Apache-2.0.

## Gereksinimler

- macOS, Windows ya da Linux; aşağıdaki paket yöneticilerinden biri ya da sürüm sayfasından hazır ikili.
- Chart kurmak için erişebildiğin bir Kubernetes kümesi (Helm Kubernetes API'siyle konuşur).

## Kurulum

Hazır ikili: sürüm sayfasından indir (https://github.com/helm/helm/releases/latest), `helm` dosyasını aç ve PATH'ine ekle.

Paket yöneticileriyle (README'den olduğu gibi):

```bash
brew install helm
```

- Chocolatey: `choco install kubernetes-helm`
- Winget: `winget install Helm.Helm`
- Scoop: `scoop install helm`
- Snapcraft: `snap install helm --classic`
- Flox: `flox install kubernetes-helm`
- Mise-en-place: `mise use -g helm@latest`

Ön sürümler dahil başka kurulum yolları için kurulum rehberi: https://helm.sh/docs/intro/install/

## İlk çalıştırma

README bir ilk çalıştırma komutu vermiyor; hızlı başlangıç için Quick Start rehberine yönlendiriyor: https://helm.sh/docs/intro/quickstart/ Hazır chart'ları bulmak için README Artifact Hub'ı gösteriyor: https://artifacthub.io/packages/search?kind=0

## Sık takılınan yerler

- Sürüm farkı: README'ye göre Helm v4 güncel kararlı sürüm (`main` dalı). Helm v3 destek kipinde (`dev-v3` dalı): hata düzeltmeleri 8 Temmuz 2026'ya, güvenlik düzeltmeleri 11 Kasım 2026'ya kadardı. Eski v3 rehberlerini izlerken sürüm farkına dikkat et.

## Bağlantılar

- Repo: https://github.com/helm/helm
- Site ve belgeler: https://helm.sh · https://helm.sh/docs
- Sürümler: https://github.com/helm/helm/releases (son sürüm v4.3.3, 6 Aralık 2026)
- Yol haritası: https://github.com/helm/helm/milestones
- Issues: https://github.com/helm/helm/issues · Kubernetes Slack: #helm-users
- Video: Haftanın Popüler Repoları, 7–9 Aralık 2026 bölümü

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-2 bölümü](../bolumler/2026-W50-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=67TdTcGYh8s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
