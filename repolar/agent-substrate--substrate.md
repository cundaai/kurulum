---
repo: agent-substrate/substrate
url: https://github.com/agent-substrate/substrate
lisans: Apache-2.0
surum: v1.0.1 (2026-11-20)
readme_tarihi: 2026-11-18
dogrulama: denenmedi
bolum: 2026-W48
ozet: Kubernetes üzerinde milyonlarca agent'ı gVisor ya da microVM sandbox'larında, sıfır güven ilkesiyle ve boşta olanları uyutarak yüksek yoğunlukta çalıştıran runtime.
---

# substrate — kurulum ve ilk örnek

> **Bu belge, README'nin 18 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Agent Substrate, sandbox içindeki agent'lar için güvenliği sıkılaştırılmış, sıfır güven (zero-trust) ilkesiyle çalışan bir runtime. README'ye göre standart container'lara göre 10 kat yoğunlukla milyonlarca agent ve aracı güvenle çalıştırmak için tasarlandı; uyuyan bir agent'ı 500 ms'nin altında geri getiriyor, saniyede 500'den fazla etkinleştirme yapıyor.

Temel fikir şu: agent'lar zamanlarının çoğunu model, araç ya da insan beklerken geçirir. Substrate çok sayıdaki "actor"ı (agent gibi durumlu iş yükleri) küçük bir hazır "worker" havuzuna dağıtır; boşta kalan actor'ın bellek ve dosya sistemi durumunu snapshot olarak alıp bellekten çıkarır, istek gelince geri yükler.

Güvenlik tarafı: her actor kendi gVisor (`runsc`) ya da Cloud Hypervisor microVM sandbox'ında çalışır (düz Linux container desteklenmez), her actor'a kısa ömürlü SPIFFE kimliği verilir, API anahtarı ve cloud token'ı sandbox'a hiç girmez (dışarı giden isteklere egress gateway ekler), ağ varsayılan olarak kapalıdır. Bir agent SDK'sı değil, standart Kubernetes üzerinde çalışan bir runtime; ADK, LangChain, Claude Code, Codex ve MCP sunucularıyla SDK değişikliği olmadan kullanılabildiğini söylüyor. 1.0 sürümüne ulaştı. Lisansı Apache-2.0.

## Gereksinimler

- Geliştirme makinende kurulu ve ayarlı: [Go](https://go.dev/doc/install), [`kubectl`](https://kubernetes.io/docs/tasks/tools/) ve [`docker`](https://www.docker.com/). Yerel küme için gereken [`kind`](https://kind.sigs.k8s.io/) gibi öbür bağımlılıklar Go üzerinden otomatik yönetilir.
- Yaklaşık bin sandbox'tan fazlasını çalıştıracak bir Linux makinede daha büyük bir kernel komşu tablosu gerekir (`net.ipv4.neigh.default.gc_thresh1/2/3` = 4096/16384/32768); `hack/create-kind-cluster.sh` makine varsayılan 1024 değerindeyse uyarır.
- Desteklenen Kubernetes: en son kararlı sürüm ve bir önceki minor sürüm.
- Komutlar reponun klasöründe çalıştırılır; README klonlama komutunu ayrıca yazmıyor, önce repoyu GitHub'dan bilgisayarına klonla.

## Kurulum

README'nin "Quickstart (Development)" bölümü yerel bir `kind` kümesi kurar. Repo klasöründe:

```shell
# create cluster and local registry
hack/create-kind-cluster.sh

# make ate-setup target the kind cluster; set this in every shell that runs
# ate-setup, including for the demo walkthroughs
export ATE_INSTALL_KIND=true

# install Substrate
go run ./cmd/ate-setup deploy ate-system --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client
```

`ATE_INSTALL_KIND=true` değişkenini `ate-setup` çalıştıracağın her terminalde ayrıca tanımla.

`{"name":"k8s.io"}` paketle gelen credential provider'ı boş, varsayılan olarak her şeyi reddeden bir namespace politikasıyla kurar. Bir actor'a credential eklenebilmesi için önce onun atespace'ine Secret okuyabileceği namespace'leri vermen gerekir; README bunun için `docs/guides/egress-credential-injection.md` belgesinin "Enable it" bölümünü gösteriyor.

Google Kubernetes Engine (GKE) üzerinde kurulum için README resmî [GKE kurulum rehberine](https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate) yönlendiriyor; tek satırlık kurulum komutu ve önkoşullar orada, kurucunun kaynağı [substrate-gke](https://github.com/ai-on-gke/substrate-gke) reposunda.

## İlk çalıştırma

README'nin örneği bir sayaç (counter) demosu. Kurulumdan sonra aynı terminalde:

```shell
# install counter demo
go run ./cmd/ate-setup deploy demo counter

# install kubectl-ate
go install ./cmd/kubectl-ate

# create a counter actor in the demo's atespace (--template names the
# actor template, resolved in the actor's atespace)
kubectl ate create actor my-counter-1 -a ate-demo-counter --template counter

# serve a local proxy on port 8000 that sends requests to the actor through the
# network router
kubectl ate proxy actor my-counter-1 -a ate-demo-counter
```

Son komut 8000 portunda yerel bir proxy açar ve açık kalır. **Ayrı bir terminalde** sayacı artırmak için bir HTTP isteği gönder:

```shell
curl -X POST -i http://localhost:8000/
```

Belirli bileşenleri yeniden kurmak ya da her şeyi silmek için (bütün seçenekler `go run ./cmd/ate-setup` ile listelenir):

```bash
# Re-deploy only ate-apiserver of the ATE system
go run ./cmd/ate-setup deploy apiserver

# Delete everything (core system and all demos)
go run ./cmd/ate-setup delete all
```

Yerel `kind` kümesini ve registry'yi kaldırmak için (`hack/create-kind-cluster.sh` ile kurulduysa):

```bash
./hack/delete-kind-cluster.sh
```

README'deki tanıtım videosunda görülen, yaklaşık 250 actor'ın 8 pod üzerinde paylaştırıldığı demoyu kendi kümende tekrar etmek için `demos/counter/README.md` belgesine bak.

## Sık takılınan yerler

- `ate-setup` yanlış kümeye gidiyorsa o terminalde `export ATE_INSTALL_KIND=true` tanımlı mı bak; README bu değişkenin `ate-setup` çalıştıran her terminalde, demo adımları dahil, ayarlanmasını istiyor.
- Bin sandbox'ın üstüne çıkan Linux makinelerde kernel komşu tablosu varsayılan 1024'te kalırsa sorun çıkar; `hack/create-kind-cluster.sh` bu durumda uyarır (değerler Gereksinimler bölümünde).
- Credential eklenmiyorsa: varsayılan credential provider politikası her şeyi reddeder; atespace'e namespace izni vermeden actor'a credential gelmez (egress credential injection belgesi).
- README projenin "çok genç" olduğunu, ekibin önceliği çekirdek sistem ve demolar olduğu için buna uymayan katkıların yakın zamanda incelenemeyebileceğini söylüyor.

## Bağlantılar

- Repo: https://github.com/agent-substrate/substrate
- Site: https://ate.dev/
- Belgeler: docs/security/security.md (güvenlik modeli) · docs/concepts/architecture.md (mimari) · docs/guides/egress-credential-injection.md · docs/guides/egress-traffic.md · demos/counter/README.md
- GKE kurulum rehberi: https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate · https://github.com/ai-on-gke/substrate-gke
- Örnek projeler: Agent Executor https://github.com/google/ax · kagent https://github.com/kagent-dev/kagent
- Sürümler: https://github.com/agent-substrate/substrate/releases (son sürüm v1.0.1, 20 Kasım 2026)
- Issues: https://github.com/agent-substrate/substrate/issues · Topluluk: https://groups.google.com/g/ate-dev · CNCF Slack'te #substrate-users
- Video: Haftanın Popüler Repoları, 23–29 Kasım 2026 bölümü (listenin 7. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W48 bölümü](../bolumler/2026-W48.md) videosu için hazırlandı: https://www.youtube.com/watch?v=qD5hwLwbUyM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
