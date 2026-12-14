---
repo: BaaRai/ARTEX
url: https://github.com/BaaRai/ARTEX
lisans: AGPL-3.0
surum: v0.7.1 (2026-12-01)
readme_tarihi: 2026-12-11
dogrulama: denenmedi
bolum: trend-short/t2026-12-13-6
ozet: Yetkili sızma testlerini kendi sunucunda, gerçek araçlar çalıştıran çoklu agent'larla yürüten ve her bulguyu kanıtlayan HTTP trafiğiyle saklayan yapay zekâ platformu.
---

# ARTEX — kurulum ve ilk örnek

> **Bu belge, README'nin 11 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

ARTEX, kendi sunucunda çalışan, LLM destekli bir sızma testi (penetration testing) platformu. Bir planner hedefi küçük işlere böler, worker'lar bunları gerçek güvenlik araçlarıyla yürütür ve sonuçlar iki bağlı grafiğe yazılır: hedef hakkında bilinenler ve testin ilerleyişi. README'ye göre her bulgu onu kanıtlayan istek ve cevabı taşıyabilir; her otomatik adım kapsam kurallarından, onay kapılarından ve bütçelerden geçer. Autumn-27/ARTEX projesinin topluluk devamı. Lisansı AGPL-3.0.

Yalnız test etme iznin olan sistemlerde kullan.

## Gereksinimler

- PostgreSQL (Docker kurulumu kendi PostgreSQL'ini getirir).
- Keşif için bir LLM anahtarı: `ANTHROPIC_API_KEY` ya da `OPENAI_API_KEY` (arayüzden de girilebilir).
- Docker yolu için Docker ve buildx eklentisi (BuildKit).

## Kurulum

Önerilen yol, tek komutluk kurulum script'i:

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
./install.sh
```

Script Docker'ı bulur ya da kurar, sonra iki seçenek sunar: her şey Docker'da ya da yerelde derleyip çalıştırma.

Docker Compose ile kendin kurmak (README'deki hızlı başlangıç):

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env            # set POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN (and optionally an LLM key)
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d            # starts PostgreSQL, the panel and the runner
```

README hazır imajlar (`ghcr.io/baarai/artex`), hazır dosyalar ve kaynaktan derleme için başka yollar da anlatıyor.

## İlk çalıştırma

1. Tarayıcıda **http://localhost:8787** adresini aç.
2. İlk ziyarette `/setup` sayfası, başlangıçta yazdırılan tek kullanımlık kurulum token'ını ister:

```bash
docker compose logs artex | grep "Setup token"
```

3. LLM anahtarını arayüzden gir, kapsam kurallarını tanımla ve iznin olan bir hedefle ilk testi başlat.

README adım adım bir ilk test örneği vermiyor; ayrıntılar Configuration bölümünde.

## Sık takılınan yerler

- İki build komutu da gerekli: `artex-worker` ve `artex-egress-proxy` her görevde ayrı başlatılır; düz `docker compose up -d --build` bunları derlemez ve ilk görev `No such image: artex-egress-proxy:local` hatasıyla düşer (README, #900).
- Windows ve macOS'ta Docker Desktop kullanıyorsan agent yalıtımı için ek dosyayla başlat: `docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d`; yoksa `artex` container'ı yalıtım öz denetiminde sürekli yeniden başlar (README).
- `docker buildx version` hata veriyorsa buildx eklentisini kur; yoksa derleme `failed to parse platform` hatasıyla durur (README).
- Arayüz varsayılan olarak yalnız `127.0.0.1` adresinde dinler; başka makineden erişim için `.env` içinde `ARTEX_BIND_ADDR=0.0.0.0` ya da reverse proxy veya SSH tüneli (README).

## Bağlantılar

- Repo: https://github.com/BaaRai/ARTEX
- Sürümler: https://github.com/BaaRai/ARTEX/releases (son sürüm v0.7.1, 1 Aralık 2026)
- Issues: https://github.com/BaaRai/ARTEX/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-13-6 videosu için hazırlandı: https://www.youtube.com/shorts/HnVTG08z458. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
