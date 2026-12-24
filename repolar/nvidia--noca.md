---
repo: NVIDIA/NOCA
url: https://github.com/NVIDIA/NOCA
lisans: Apache-2.0
surum: v0.0.2 (2026-12-23)
readme_tarihi: 2026-12-21
dogrulama: denenmedi
bolum: 2026-W52-2
ozet: NVIDIA'nın, yapay zekâ agent'larının ayrı bir masaüstünde fare, klavye, tarayıcı ve terminal kullanarak iş yapmasını deneyen ve kayda alan deneysel araç seti.
---

# NOCA — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulum adımları reponun hızlı başlangıç belgesinden: hosted_docs/docs/quickstart/index.mdx (23 Aralık 2026'da okundu). O belge örnekte v0.0.1 etiketini kullanıyor; 23 Aralık'ta v0.0.2 çıktı.

## Ne işe yarar

NOCA (NVIDIA Open Computer Agent), bir yapay zekâ agent'ının ayrı bir bilgisayardaki masaüstünü ekran görüntüsüyle görmesini, fareyi, klavyeyi, tarayıcıyı ve terminali kullanarak görev yapmasını sağlayan bir komut satırı aracı ve agent. README kendini güvenli bilgisayar kullanımını inceleyen araştırmacılar için deneysel bir araç seti olarak tanımlıyor. Agent, NVIDIA OpenShell'in sandbox'ında çalışıyor; dosya ve ağ erişimi kurallarla sınırlanıyor. Hedef makine bu sandbox'tan ayrı. Her görevde araç onayları, kaydedilen eylemler ve sonuç incelenebiliyor; planlama ve uygulama için farklı modeller denenebiliyor. README'deki örnekler: bir sokak fotoğrafından yer bulma, iki kişilik tren yolculuğu planlama, bir videodan 3B parçayı SolveSpace'te yeniden çizme, KiCad'de devre kartı düzeltme. Tek terminalden birden çok masaüstünde paralel görev çalıştırılabiliyor.

## Gereksinimler

- Komutları çalıştıracağın makine: Apple silicon Mac, amd64 ya da arm64 Linux, ya da Windows'ta WSL2 içinde Ubuntu (hızlı başlangıç belgesi).
- macOS'ta Docker, Colima, Cosign ve Multipass; Linux'ta Docker Engine, Cosign, `lsof`, `curl`, `tar`, `sha256sum`, Multipass ve donanım sanallaştırma desteği.
- WSL2'de Multipass yerine SSH ile erişilen, X11 oturumu açık, sudo yetkili ayrı bir Ubuntu masaüstü.
- Bash terminali (bütün adımlar aynı terminalde).
- Model sağlayıcı: hızlı başlangıç NVIDIA API kataloğunu (build.nvidia.com) kullanıyor; bir API anahtarı ve iki model kimliği gerekir (biri ekran görüntüsü kabul etmeli). Belge "model sağlayıcın API isteklerini ücretlendirebilir" diyor.

## Kurulum

macOS hazırlığı (Homebrew ile):

```bash
brew install docker colima cosign
brew install --cask multipass
colima start
export DOCKER_HOST="unix://$HOME/.colima/default/docker.sock"
```

Linux'ta Docker soketini seç:

```bash
export DOCKER_HOST="unix:///var/run/docker.sock"
```

Komut satırı aracını kur (sürüm etiketini aynı terminalde tut):

```bash
NOCA_TAG=v0.0.1
curl -fsSL "https://github.com/NVIDIA/NOCA/releases/download/$NOCA_TAG/install.sh" | NOCA_INSTALL_VERSION="$NOCA_TAG" sh
export PATH="$HOME/.local/bin:$PATH"
noca version
```

Linux ve WSL2'de kimlik bilgisi deposunu ayarla (macOS'ta atla):

```bash
noca credentials configure --backend secret-service
noca credentials doctor
```

Gateway'i başlat (OpenShell ilk kullanımda kendiliğinden iner):

```bash
noca gateway start
noca gateway status
```

Model adresini tanımla: API anahtarını `read -r -s -p 'NVIDIA API key: ' NVIDIA_API_KEY` ile gizli gir, `export NVIDIA_API_KEY` yap, iki model kimliğini `PLANNING_MODEL` ve `GENERAL_MODEL` olarak gir; sonra:

```bash
noca router provider create --name docs-nvidia --type nvidia \
  --base-url https://integrate.api.nvidia.com --from-existing
noca router route add --alias noca/planning --provider docs-nvidia \
  --model "$PLANNING_MODEL" --timeout 600
noca router route add --alias noca/general --provider docs-nvidia \
  --model "$GENERAL_MODEL" --timeout 600
noca router start
```

Hedef masaüstünü oluştur (macOS ve Linux; Ubuntu 24.04 sanal makine kurar):

```bash
noca vm create --service-tag "$NOCA_TAG"
noca vm list
```

WSL2'de bunun yerine var olan masaüstünü kaydet: `noca vm add --service-tag "$NOCA_TAG"`.

Sandbox'ı oluştur ve masaüstüne bağla (`TARGET_VM`, `vm list`'teki ad):

```bash
noca sandbox create --name docs-native --base-tag "$NOCA_TAG" --pull-policy always
noca sandbox link docs-native "$TARGET_VM"
```

## İlk çalıştırma

Hızlı başlangıcın ilk görevi agent'tan masaüstünün ekran görüntüsünü alıp ne gördüğünü anlatmasını istiyor, hiçbir şeye dokunmadan:

```bash
noca task start docs-native --task-id docs-screenshot-1 \
  --query 'Take a screenshot of the current desktop and describe what is visible. Do not interact with applications or change files on the target.'
noca task status docs-native --task-id docs-screenshot-1
```

`task start` yalnız görevin başladığını söyler; bitene kadar `task status` ile bak. `vm create`'in yazdığı "View desktop" adresinden agent'ın gördüğü masaüstünü izleyebilirsin. Sonra README'nin işaret ettiği tekrarlanabilir örneklerden (examples/demos/README.md) birini seç; örneğin bir fotoğrafa başka bir fotoğrafın renk düzenini uygulayan görev.

## Sık takılınan yerler

- Devam etmeden önce hızlı başlangıçtaki denetimler geçmeli: `docker info`, `multipass list`, `cosign version`; Linux'ta `systemctl --user status` de.
- Cosign `/usr/bin`, `/usr/local/bin` ya da `/opt/homebrew/bin` dışındaysa `NOCA_COSIGN_BIN` değişkenine yolunu yaz.
- `noca-vm-base` adlı makine zaten varsa `vm create` onun kurulu denetleyicilerini kopyalar; başka bir sürüm denemek için temiz bir taban kullan (hızlı başlangıç belgesi).
- WSL2'de hedef masaüstünün 8000, 8001 ve 8002 portlarına hem WSL2'den hem sandbox'tan erişilebilmeli.
- Agent'ı yalnız kendi deneme makinende çalıştır; README bunu güvenlik araştırması için deneysel bir araç olarak sunuyor.

## Bağlantılar

- Repo: https://github.com/NVIDIA/NOCA
- Belgeler: https://docs.nvidia.com/noca/docs/overview
- Hızlı başlangıç: https://github.com/NVIDIA/NOCA/blob/main/hosted_docs/docs/quickstart/index.mdx
- Örnekler: https://github.com/NVIDIA/NOCA/blob/main/examples/demos/README.md
- Sürümler: https://github.com/NVIDIA/NOCA/releases (son sürüm v0.0.2, 23 Aralık 2026)
- Issues: https://github.com/NVIDIA/NOCA/issues
- Video: Haftanın Popüler Repoları, 21–23 Aralık 2026 bölümü (listenin 1. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-2 bölümü](../bolumler/2026-W52-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=LA3G4YNf04A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
