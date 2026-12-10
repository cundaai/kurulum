---
repo: goharbor/harbor
url: https://github.com/goharbor/harbor
lisans: Apache-2.0
surum: v2.15.5 (2026-11-12)
readme_tarihi: 2026-08-14
dogrulama: denenmedi
bolum: 2026-W50-2
ozet: Container imajlarını ve diğer OCI artifact'lerini rol tabanlı erişim, açık taraması, imzalama ve replikasyonla saklayan CNCF'nin açık kaynak registry'si.
---

# Harbor — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Ağustos 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Harbor, içeriği saklayan, imzalayan ve tarayan açık kaynak bir cloud native registry'dir; CNCF'de mezun (graduated) projedir. Açık kaynak Docker Distribution'ı kullanıcıların genelde ihtiyaç duyduğu güvenlik, kimlik ve yönetim özellikleriyle genişletir. README'nin saydığı özellikler: container imajları ve Helm chart'ları için registry, projelere göre rol tabanlı erişim (RBAC), filtreli kurallarla registry'ler arası replikasyon, imajlarda düzenli açık (vulnerability) taraması ve açıklı imajın dağıtımını engelleyen kurallar, LDAP/AD ve OIDC ile tek oturum, çöp toplama (garbage collection), web arayüzü, işlem denetim kayıtları ve Swagger arayüzlü REST API. Docker Compose ya da Helm chart ile kurulur. Lisansı Apache-2.0.

## Gereksinimler

- Linux bir makine; README'ye göre docker 20.10.10-ce ve üstü, docker-compose 1.18.0 ve üstü.
- Kubernetes'e kurmak için ayrı Harbor Helm chart'ı (https://github.com/goharbor/harbor-helm) ve bir Kubernetes kümesi.
- Sürüm imzasını doğrulamak istersen Cosign v2.0 ve üstü.

## Kurulum

README kurulumu adım adım anlatmıyor: Harbor'ın sürüm sayfasındaki kurulum dosyalarını indirip resmî kurulum ve ayar rehberini izlemeni söylüyor.

- Sürümler (indirme): https://github.com/goharbor/harbor/releases
- Kurulum ve ayar rehberi: https://goharbor.io/docs/latest/install-config/
- Kubernetes için Harbor chart'ı: https://github.com/goharbor/harbor-helm

v2.15.0'dan itibaren sürüm dosyaları Cosign ile imzalanıyor. README'nin hızlı doğrulama örneği (dosya adları README'deki v2.15.0 örneğidir; indirdiğin sürümün adını yaz):

```bash
# Install Cosign (v2.0+)
brew install sigstore/tap/cosign

# Verify signature
cosign verify-blob \
  --bundle harbor-offline-installer-v2.15.0.tgz.sigstore.json \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github.com/goharbor/harbor/.github/workflows/publish_release.yml@refs/tags/v.*$' \
  harbor-offline-installer-v2.15.0.tgz
```

Beklenen çıktı `Verified OK`. Ayrıntılı rehber: https://github.com/goharbor/harbor/blob/main/docs/signature-verification.md

## İlk çalıştırma

README bir ilk çalıştırma örneği vermiyor; kurulumdan sonra kullanım için Harbor belgelerine yönlendiriyor: https://goharbor.io/docs/

Kurmadan önce arayüzü görmek için README'nin verdiği canlı demo ortamı (son kararlı sürüm kurulu): https://demo.goharbor.io (ayrıntılar: https://goharbor.io/docs/latest/install-config/demo-server/). Özelliklerin videolu tanıtımları: https://github.com/goharbor/harbor/wiki/Video-demos-for-Harbor

## Sık takılınan yerler

- `main` dalı geliştirme sırasında kararsız, hatta bozuk olabilir; README kararlı dosyalar için `main` yerine sürüm sayfasını kullanmanı söylüyor.
- Güvenlik açığı bulursan herkese açık issue açma; README GitHub'ın özel açık bildirme yolunu (Security sekmesi → Report a vulnerability) istiyor.
- Bileşen uyumluluğu (replikasyon, OIDC ve tarayıcı adaptörleri) için uyumluluk listesine bak: https://goharbor.io/docs/edge/install-config/harbor-compatibility-list/

## Bağlantılar

- Repo: https://github.com/goharbor/harbor
- Site ve belgeler: https://goharbor.io · https://goharbor.io/docs/
- Mimari: https://github.com/goharbor/harbor/wiki/Architecture-Overview-of-Harbor
- Sürümler: https://github.com/goharbor/harbor/releases (son sürüm v2.15.5, 12 Kasım 2026)
- Issues: https://github.com/goharbor/harbor/issues · Slack: https://slack.cncf.io/ (#harbor)
- Video: Haftanın Popüler Repoları, 7–9 Aralık 2026 bölümü

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-2 bölümü](../bolumler/2026-W50-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=67TdTcGYh8s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
