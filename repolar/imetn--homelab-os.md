---
repo: imetn/homelab-os
url: https://github.com/imetn/homelab-os
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-28
dogrulama: denenmedi
bolum: trend-short/t2026-12-29-1
ozet: OpenWrt kurulu ev ağ geçidinde çalışan, cihazları izleyip yönettiğin, kendi donanımında barındırılan web paneli.
---

# homelab-os — kurulum ve ilk örnek

> **Bu belge, README'nin 28 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Kurulum adımları reponun kendi belgesinden: docs/INSTALL.en.md.

## Ne işe yarar

HomeLab OS, OpenWrt çalıştıran bir ev ağ geçidi için web panelidir. Port ve cihaz başına anlık hızı, gecikmeyi, Wi-Fi durumunu, ağ haritasını ve geçmiş olayları gösterir. Bir cihazın internetini duraklatabilir, hızını sınırlayabilir, haftalık saat ve günlük kota koyabilirsin; kuralları ağ geçidindeki nftables uygular. Disk sağlığı, dosyalar, Samba ve Docker için de sayfaları var. Ağ değişikliğinden önce yedek alır; sen onaylamazsan ayrı bir koruma süreci değişikliği geri alır. Harici veritabanı ve bulut hesabı istemez. Arayüz İngilizce ve Çince. Lisansı MIT.

**Önemli:** README, her ortamda sorunsuz çalışma sözü vermiyor. Proje geliştiricinin evindeki cihazlara göre yazılmış ve yalnız onlarda tam doğrulanmış; başka donanımda büyük olasılıkla uyarlama gerekir.

## Gereksinimler

- Ağ geçidi: x86-64 ya da arm64. arm64 (örneğin Raspberry Pi 4B) yalnız benzetim ortamında kurulmuş.
- Ağ geçidinde OpenWrt, fw4 (nftables), cgroup v2 ve `curl`. WAN için netifd'nin `wan` arayüzü, LAN için `br-lan`.
- Kurulumu yaptığın bilgisayarda Go 1.26, Node.js 26, pnpm ve python3.
- Ağ geçidinin `root` hesabına SSH anahtarıyla erişim.
- Ağ geçidinde `/mnt/nvme-docker` altına bağlanmış bir veri diski.
- Hazır HTTPS ayarı için Cloudflare'de duran bir alan adı.
- İsteğe bağlı: Docker, Mihomo (Nikki), Home Assistant, SSH'ı açılmış Xiaomi erişim noktası ya da TP-Link Deco. Olmayanların sayfası boş kalır, gerisi çalışır.

## Kurulum

Önce OpenWrt ayarlarının yedeğini bilgisayarına al. Repoyu indir ve komutları repo klasöründe çalıştır; `<gateway>` yerine ağ geçidinin adresini yaz.

1. Veri diskini `/mnt/nvme-docker` konumuna bağla ve klasörü oluştur:

```sh
ssh root@<gateway> mkdir -p /mnt/nvme-docker/apps/hl-home
```

2. Ağını `site.json` dosyasında tanımla (örnek: `agent/site.example.json`, açıklama: `agent/SITE_CONFIG.md`):

```sh
cp agent/site.example.json site.json    # edit it, git ignores this file
scp -O site.json root@<gateway>:/mnt/nvme-docker/apps/hl-home/
ssh root@<gateway> chmod 600 /mnt/nvme-docker/apps/hl-home/site.json
```

3. Kur. Script panel için bir parola sorar:

```sh
pnpm install --frozen-lockfile
./deploy/deploy-from-mac.sh <gateway> --init
```

4. HTTPS'i aç. Ağ geçidinde `/mnt/nvme-docker/apps/hl-home/deploy` klasöründe `.env.example` dosyasını `.env` adıyla kopyala, doldur, sonra çalıştır:

```sh
docker compose up -d caddy-tls
```

README ikinci bir yol da öneriyor: hazır metni Claude Code ya da Codex gibi bir coding agent'a verip kurulumu ona yaptırmak. O metin, önce yalnız incelemesini ve değişiklikten önce onayını almasını ister.

## İlk çalıştırma

1. Kurmadan görmek için canlı demoyu aç: https://homelab-os.yizhe.me. Veriler uydurmadır, sayfayı yenileyince sıfırlanır.
2. Kurulumdan sonra panele kurulumda verdiğin parolayla gir ve genel bakış sayfasındaki değerleri ağ geçidinin gerçek durumuyla karşılaştır.
3. Bir ağ değişikliği yaptığında onayla; onaylamazsan geri alınır. Panel açılmazsa kurtarma sayfası `:4443` portunda durur.

Güncellemek için (belge: önce test eder ve derler, yeni sürüm denetimi geçemezse eskisini geri koyar):

```sh
./deploy/deploy-from-mac.sh <gateway>
```

## Sık takılınan yerler

- Panel root yetkisiyle çalışır. README uyarıyor: yalnız yerel ağda ya da güvendiğin bir VPN'de tut, internete açma.
- Xiaomi yönlendiricilerde SSH kapalı gelir. Kilidi açmak cihazı bozabilir ya da garantiyi düşürebilir. Açmazsan yalnız sinyal, bant ve dolaşım gibi Wi-Fi verileri eksik kalır.
- Wi-Fi verisini SSH ile almak için ağ geçidine `openssh-client` gerekir; OpenWrt'nin yerleşik SSH istemcisi yetmez.
- Günlük toplamlar ve zamanlamalar UTC+8 saatine göre tutulur; Türkiye saatinden 5 saat ileridir.
- arm64'te script, cgroup v2 sınırları eksikse kurmadan durur. Önce şunlara bak (çözüm adımları docs/INSTALL.en.md içinde):

```sh
cat /sys/fs/cgroup/cgroup.controllers       # offered by the kernel
cat /sys/fs/cgroup/cgroup.subtree_control   # turned on
```

- WAN portunun hangisi olduğunu görmek için ağ geçidinde: `ubus call network.interface.wan status`.

## Bağlantılar

- Repo: https://github.com/imetn/homelab-os
- İngilizce README: https://github.com/imetn/homelab-os/blob/main/README.en.md
- Kurulum belgesi: https://github.com/imetn/homelab-os/blob/main/docs/INSTALL.en.md
- `site.json` açıklaması: https://github.com/imetn/homelab-os/blob/main/agent/SITE_CONFIG.md
- Güvenlik: https://github.com/imetn/homelab-os/blob/main/SECURITY.md
- Canlı demo: https://homelab-os.yizhe.me
- Issues: https://github.com/imetn/homelab-os/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-29-1 videosu için hazırlandı: https://www.youtube.com/shorts/fG9Z552BOlc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
