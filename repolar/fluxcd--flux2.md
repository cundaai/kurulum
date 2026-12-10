---
repo: fluxcd/flux2
url: https://github.com/fluxcd/flux2
lisans: Apache-2.0
surum: v2.10.1 (2026-11-20)
readme_tarihi: 2025-10-03
dogrulama: denenmedi
bolum: 2026-W50-2
ozet: Kubernetes kümelerini Git repoları ve OCI artifact'leri gibi ayar kaynaklarıyla eşit tutan, GitOps tarzı açık kaynak sürekli teslim aracı.
---

# Flux — kurulum ve ilk örnek

> **Bu belge, README'nin 3 Ekim 2025 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Flux, Kubernetes kümelerini ayar kaynaklarıyla (Git repoları, OCI artifact'leri gibi) eşit tutan ve dağıtılacak yeni kod geldiğinde ayarları kendiliğinden güncelleyen bir araçtır; GitOps yaklaşımının en bilinen uygulamalarındandır. Flux v2, Kubernetes'in API genişletme sistemi üzerine sıfırdan kurulmuş; Prometheus ve diğer çekirdek bileşenlerle bütünleşir, çok kiracılığı (multi-tenancy) ve istediğin kadar Git reposunun eşitlenmesini destekler. GitOps Toolkit adlı birleştirilebilir API ve controller kümesiyle yapılmıştır: Source, Kustomize, Helm, Notification ve Image Automation controller'ları. CNCF'de mezun (graduated) projedir. Lisansı Apache-2.0.

## Gereksinimler

- Bir Kubernetes kümesi ve kümenin ayarlarını tutacağın bir Git reposu (README'nin yönlendirdiği başlangıç rehberi Flux'u bir kümeye bootstrap etmeyi ve örnek bir uygulamayı GitOps ile dağıtmayı anlatır).
- Ayrıntılı gereksinimler README'de yazmıyor; başlangıç rehberinde: https://fluxcd.io/flux/get-started/

## Kurulum

README kurulum komutu vermiyor. Kurulum ve ilk adımlar için resmî başlangıç rehberine yönlendiriyor: https://fluxcd.io/flux/get-started/ Bu rehber Flux'u Kubernetes'e bootstrap etmeyi ve örnek bir uygulamayı GitOps yöntemiyle dağıtmayı anlatır. Bu belge komut uydurmamak için rehberdeki komutları kopyalamıyor; sürüm sayfasındaki `flux` CLI dosyaları için: https://github.com/fluxcd/flux2/releases

## İlk çalıştırma

README bir ilk çalıştırma örneği vermiyor; başlangıç rehberindeki örnek uygulama dağıtımı ilk deneme için önerilen yol. Sonrası için README'nin saydığı rehberler:

- Repolarını nasıl düzenleyeceğin: https://fluxcd.io/flux/guides/repository-structure/
- Helm sürümlerini yönetmek: https://fluxcd.io/flux/guides/helmreleases/
- İmaj güncellemelerini Git'e kendiliğinden yazmak: https://fluxcd.io/flux/guides/image-update/
- Kubernetes secret'larını Flux ve SOPS ile yönetmek: https://fluxcd.io/flux/guides/mozilla-sops/

## Sık takılınan yerler

- Yardım için README sırayı belirliyor: önce GitHub Discussions, sonra CNCF Slack'teki #flux kanalı. Destek kurallarına göre bakımcılara özel mesaj yerine herkese açık kanalı kullan (https://fluxcd.io/support/).

## Bağlantılar

- Repo: https://github.com/fluxcd/flux2
- Site ve belgeler: https://fluxcd.io · https://fluxcd.io/flux/get-started/
- GitOps Toolkit bileşenleri: https://fluxcd.io/flux/components/source/
- Sürümler: https://github.com/fluxcd/flux2/releases (son sürüm v2.10.1, 20 Kasım 2026)
- Tartışmalar: https://github.com/fluxcd/flux2/discussions · Issues: https://github.com/fluxcd/flux2/issues · CNCF Slack: #flux
- Video: Haftanın Popüler Repoları, 7–9 Aralık 2026 bölümü

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-2 bölümü](../bolumler/2026-W50-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=67TdTcGYh8s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
