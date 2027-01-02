---
repo: meshery/meshery
url: https://github.com/meshery/meshery
lisans: Apache-2.0
surum: v1.0.88 (2026-12-15)
readme_tarihi: 2026-12-29
dogrulama: denenmedi
bolum: 2026-W53-3
ozet: Kubernetes altyapısını görsel olarak tasarlayıp birden çok cluster'ı tek yerden yöneten açık kaynak platform.
---

# Meshery — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Windows, Docker ve ilk çalıştırma adımları Meshery'nin kendi belgelerinden: docs.meshery.io/installation/quick-start (1 Ocak 2027'de okundu).

## Ne işe yarar

Meshery, Kubernetes altyapısını çizerek tasarlamana ve yönetmene yarıyor. Birden çok cluster'ı ve bulutu tek ekrandan görüyorsun, dağıtımı gerçekten uygulamadan önce deneyebiliyorsun ve pull request içinde altyapının nasıl değişeceğini görüyorsun. README 380'den fazla entegrasyon sayıyor. Cloud Native Computing Foundation projesi.

## Gereksinimler

- Docker ya da erişebildiğin bir Kubernetes cluster'ı.
- macOS, Linux ya da Windows. Windows'ta Scoop.
- Cluster'a bağlanmak için kubeconfig dosyası.

## Kurulum

README'deki komut:

```bash
curl -L https://meshery.io/install | bash -
```

Platformu baştan seçmek için belgedeki Kubernetes örneği; Docker için `PLATFORM=docker` yazılır:

```bash
curl -L https://meshery.io/install | PLATFORM=kubernetes bash -
```

Windows'ta:

```powershell
scoop bucket add mesheryctl https://github.com/meshery/scoop-bucket.git
scoop install mesheryctl
mesheryctl system start
```

## İlk çalıştırma

1. Kurulum bitince arayüz tarayıcıda açılır. Docker'da adres http://localhost:9081.
2. Listeden bir sağlayıcı (Provider) seçip oturum aç.
3. Cluster'ın kendiliğinden görünmezse Settings bölümünden kubeconfig dosyanı yükle.
4. Bağlantıyı denetlemek için cluster'ın etiketine tıkla ya da komut satırında çalıştır:

```bash
mesheryctl system check
```

Kurmadan denemek için README, tarayıcıda açılan Cloud Native Playground'u gösteriyor.

## Sık takılınan yerler

- `mesheryctl system start` varsayılan olarak Kubernetes'e kurar; Docker için `--platform docker` ekle.
- Kubernetes'te arayüz adresi açılmazsa: `mesheryctl system dashboard --port-forward`
- Kurulum, o an seçili kubeconfig bağlamını kullanır. Canlı cluster'ın seçili olmadığından emin ol.

## Bağlantılar

- Repo: https://github.com/meshery/meshery
- Site: https://meshery.io
- Kurulum belgeleri: https://docs.meshery.io/installation
- Issues: https://github.com/meshery/meshery/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-3 bölümü](../bolumler/2026-W53-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=CVk_HqmWe7o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
