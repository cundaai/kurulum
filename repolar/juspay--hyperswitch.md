---
repo: juspay/hyperswitch
url: https://github.com/juspay/hyperswitch
lisans: Apache-2.0
surum: v1.131.0 (2026-11-25)
readme_tarihi: 2026-11-19
dogrulama: denenmedi
bolum: trend-short/t2026-12-11-10
ozet: Birçok ödeme sağlayıcısını tek yerden yöneten, kendi sunucuna kurulabilen açık kaynak ödeme altyapısı.
---

# Hyperswitch — kurulum ve ilk örnek

> **Bu belge, README'nin 19 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Hyperswitch, online ödeme alan işletmeler için Stripe, Adyen, PayPal gibi 100'den fazla ödeme sağlayıcısını tek altyapıdan yönetir. Ödemeyi uygun sağlayıcıya yönlendirir, başarısız ödemeyi yeniden dener, gizli ücretleri ve kesintileri gösterir. Modüler: yalnız ihtiyacın olan parçayı mevcut sistemine ekleyebilirsin. Lisansı Apache-2.0.

## Gereksinimler

- Yerel kurulum için Docker ya da Podman ve Git.
- Gerçek ödeme için bir ödeme sağlayıcısında hesabın. Türkiye'deki sağlayıcıların desteğini README yazmıyor; connector listesine bak.
- Kurmadan denemek için yalnız tarayıcı: https://app.hyperswitch.io

## Kurulum

```bash
# One-click local setup

git clone --depth 1 --branch latest https://github.com/juspay/hyperswitch

cd hyperswitch

scripts/setup.sh
```

Script Docker ya da Podman'ı bulur ve üç seçenek sunar: Standard (uygulama sunucusu ve yönetim paneli), Full (izleme ve zamanlayıcılar da), Minimal (yalnız uygulama sunucusu). Bitince erişim adreslerini yazar.

Bulut kurulumu (AWS, GCP, Azure) Helm ile yapılır: https://docs.hyperswitch.io/hyperswitch-open-source/deploy-on-kubernetes-using-helm

## İlk çalıştırma

1. Script'in yazdığı adresten yönetim panelini (Control Center) aç.
2. Bir ödeme sağlayıcısı ekle: https://docs.hyperswitch.io/hyperswitch-open-source/account-setup/using-hyperswitch-control-center#add-a-payment-processor
3. Deneme ödemesi yap: https://docs.hyperswitch.io/hyperswitch-open-source/account-setup/test-a-payment

Önce denemek için sağlayıcının test anahtarlarını kullan.

## Bağlantılar

- Repo: https://github.com/juspay/hyperswitch
- Site: https://hyperswitch.io/ · Deneme ortamı: https://app.hyperswitch.io
- Yerel kurulum videosu: https://docs.hyperswitch.io/hyperswitch-open-source/overview/unified-local-setup-using-docker
- Desteklenen sağlayıcılar: https://docs.hyperswitch.io/integrations/connectors-integrations/payment-processor-capabilities/available-connectors
- Issues: https://github.com/juspay/hyperswitch/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-11-10 videosu için hazırlandı: https://www.youtube.com/shorts/PzFcyiKvaJA. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
