---
repo: Goblinmine/homelab-diagram
url: https://github.com/Goblinmine/homelab-diagram
lisans: MIT
surum: v0.4.0 (2026-12-05)
readme_tarihi: 2026-12-05
dogrulama: denenmedi
bolum: trend-short/t2026-12-06-2
ozet: Switch portlarını, VLAN'ları, sunucuları ve sanal makineleri tanıyan, tarayıcıda çalışan homelab ağ şeması editörü.
---

# homelab-diagram — kurulum ve ilk örnek

> **Bu belge, README'nin 5 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Homelab Diagram, ev laboratuvarı (homelab) ağları için tarayıcıda çalışan bir şema editörü. Sıradan kutu-ok çiziminden farkı, switch portlarını, VLAN'ları, Proxmox container'larını ve sanal makineleri tanıması: switch'lerin gerçek port satırları var, çizgi kalınlığı bağlantı hızını gösteriyor, trunk ve access bağlantıları farklı görünüyor. Wi-Fi istemcileri, WireGuard tünelleri, Tailscale ağları, UPS gücü, LACP bond'ları, port yönlendirmeleri ve yedekleme işleri için ayrı çizgi türleri var. README'ye göre şemaya üç yoldan ulaşılıyor: elle sürükle-bırak; bir AI'ın sizinle konuşup proje dosyasını yazması ya da MCP ile şemayı sekmede kurması; ya da eski bir `inventory.yaml`, CSV veya JSON cihaz listesini içe aktarmak. Veriler tarayıcıda kalıyor. C# ve Blazor ile yazılmış, lisansı MIT.

## Gereksinimler

- Yalnız denemek için modern bir tarayıcı: çevrimiçi sürüm https://goblinmine.github.io/homelab-diagram/ adresinde.
- Kendi sunucunda barındırmak için Docker (görüntü `linux/amd64` ve `linux/arm64` için; 64 bit işletim sistemli Raspberry Pi dahil).
- AI ile şema üretmek için bir AI aracı (repo, AI'a yol gösteren bir `CLAUDE.md` içeriyor) ya da MCP destekli bir istemci.

## Kurulum

Kurulum gerekmeden: çevrimiçi editörü tarayıcıda aç.

Kendi sunucunda Docker ile (v0.3.0 sonrası sürümler; editör 8080 portunda):

```bash
docker run -d --name homelab-diagram -p 8080:8080 --restart unless-stopped ghcr.io/goblinmine/homelab-diagram:latest
```

Docker Compose ile, bir `compose.yaml` içinde:

```yaml
services:
  homelab-diagram:
    image: ghcr.io/goblinmine/homelab-diagram:latest
    ports:
      - "8080:8080"   # another port on the host: "9000:8080"
    restart: unless-stopped
```

Güncellemek için: `docker compose pull && docker compose up -d`. `latest` yerine bir sürüm (`X.Y.Z`) ya da küçük sürüm (`X.Y`) sabitlenebilir.

## İlk çalıştırma

1. Tarayıcıda editörü aç (Docker ile kurduysan `http://<your-server>:8080`).
2. Paletten switch, router, sunucu ve sanal makineleri sürükle, portları bağla, ağları ve VLAN'ları ayarla; README'ye göre kablolar kendiliğinden yönleniyor.
3. Elinde cihaz listesi varsa Import device list ile CSV ya da JSON (tarama sonucu, DHCP kiraları, tablo) içe aktar.
4. Şemayı `.homelab.json` dosyası olarak kaydet.

README adım adım bir "ilk proje" örneği vermiyor; akış README'nin "Three ways to your diagram" bölümünden çıkarıldı.

## Sık takılınan yerler

- Sunucu hiçbir şey saklamıyor: şemalar her ziyaretçinin kendi tarayıcısında ve kaydettiği `.homelab.json` dosyalarında. Container'ı değil bu dosyaları yedekle (README).
- Her adresin kendi otomatik kaydı var: `http://nas:8080` adresinden başka bir alan adına geçmeden önce şemayı dosya olarak kaydedip orada aç (README).
- Docker görüntüsü yalnız bir (alt) alan adının kökünde çalışıyor; alt yol (`https://example.com/diagram/`) için statik `-web.zip` sürümü gerekiyor (README).
- Düz `http://` ile başka cihazdan açınca panodan proje açma çalışmıyor ve Chrome ile Edge kaydedilen dosyayı doğrudan indiriyor; bunlar HTTPS ister (README).

## Bağlantılar

- Repo: https://github.com/Goblinmine/homelab-diagram
- Çevrimiçi editör: https://goblinmine.github.io/homelab-diagram/
- Sürümler: https://github.com/Goblinmine/homelab-diagram/releases (son sürüm v0.4.0, 5 Aralık 2026)
- Docker görüntüsü: ghcr.io/goblinmine/homelab-diagram
- Issues: https://github.com/Goblinmine/homelab-diagram/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-06-2 videosu için hazırlandı: https://www.youtube.com/shorts/SIZYu7T0_Vc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
