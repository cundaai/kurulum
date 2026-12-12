---
repo: bex-co/bex
url: https://github.com/bex-co/bex
lisans: Apache-2.0
surum: bex-cli/v0.9.0 (2026-11-21)
readme_tarihi: 2026-11-28
dogrulama: denenmedi
bolum: 2026-W50-3
ozet: Render'ın açık kaynak karşılığı: Git'e gönderdiğin uygulamayı kendi sunucularında derleyip yayına alan platform.
---

# bex — kurulum ve ilk örnek

> **Bu belge, README'nin 28 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

bex, Render ve Heroku gibi hizmetlerin açık kaynak karşılığıdır: Git reposunu bağlarsın, uygulamayı derler ve HTTPS adresiyle kendi sunucularında yayına alır. Dockerfile'ların yanında Go, Node.js, Python, Ruby, Rust ve Elixir projelerini doğrudan çalıştırır. Web servisi, arka plan işi, zamanlanmış iş, durağan site, Postgres, alan adı ve sürüm geri alma desteği var. Render'ın `render.yaml` biçimini ve API'sini tanır; insanlar ve agent'lar aynı denetim katmanını kullanır (pano, REST, GraphQL, MCP, komut satırı). Lisansı Apache-2.0.

**Dikkat:** README bex'in henüz üretime hazır olmadığını, API'lerin ve ayarların değişebileceğini açıkça yazıyor.

## Gereksinimler

- Docker ya da OrbStack
- Go 1.25 ya da üstü
- `kubectl`, `kind` ve `clusterctl`

## Kurulum

Aşağıdaki komutlar yerel bir deneme ortamı kurar (kind kümesi ve Docker container'larından oluşan makineler). Birinci terminalde:

```bash
git clone https://github.com/bex-co/bex.git
cd bex

# Provision the local Cluster API substrate.
bash scripts/mock-cluster.sh
export KUBECONFIG="$PWD/infra/local/bex.kubeconfig"

# Install the CRDs and run the operator from source.
cd lego/operator
make install
BEX_RUNTIME=kubernetes make run
```

İlk kurulum Kubernetes bağımlılıklarını indirir, birkaç dakika sürebilir. Gerçek sunucuya kurulum için README `infra/README.md` belgesine yönlendiriyor.

## İlk çalıştırma

İkinci terminalde hazır bir örnek uygulamayı yayına al:

```bash
cd bex
export KUBECONFIG="$PWD/infra/local/bex.kubeconfig"

# Deploy a prebuilt image and watch it converge.
kubectl apply -f examples/whoami-app.yaml
kubectl get apps.app.bex.co -w
```

Durum `Running` olunca bir makine ekleyip uygulamayı çoğaltabilirsin:

```bash
bash scripts/mock-cluster.sh scale 2
kubectl patch apps.app.bex.co whoami --type merge -p '{"spec":{"replicas":6}}'
kubectl get pods -l app.bex.co/app=whoami -o wide
```

## Bağlantılar

- Repo: https://github.com/bex-co/bex
- Site: https://bex.co
- Sunucuya kurulum: https://github.com/bex-co/bex/blob/main/infra/README.md
- Sürümler: https://github.com/bex-co/bex/releases
- Issues: https://github.com/bex-co/bex/issues
- Video: Haftanın Popüler Repoları, 9–11 Aralık 2026 Cuma bölümü (listenin 10. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-3 bölümü](../bolumler/2026-W50-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=m2JY2KerDI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
