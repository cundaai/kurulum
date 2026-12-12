---
repo: ethanplusai/sellbird
url: https://github.com/ethanplusai/sellbird
lisans: AGPL-3.0
surum: v0.5.0 (2026-11-25)
readme_tarihi: 2026-12-04
dogrulama: denenmedi
bolum: 2026-W50-3
ozet: Sana uygun şirketleri ve karar veren kişiyi bulan, kişiye özel tanıtım e-postası yazıp onayınla gönderen, kendi bilgisayarında çalışan açık kaynak satış aracı.
---

# Sellbird — kurulum ve ilk örnek

> **Bu belge, README'nin 4 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Sellbird (eski adı Harvey), ürününe uygun şirketleri bulur, o şirkette kararı veren kişiyi şirketin kendi sitesinden çıkarır, e-posta adresini denetler, her kişiye ayrı bir tanıtım e-postası yazar, gönderir ve cevapları toplar. Kendi bilgisayarında çalışır; README'ye göre varsayılan ayarda sen onaylamadan hiçbir e-posta gitmez. Yapay zekâ işini Claude Code ya da Codex üzerinden, zaten kullandığın abonelikle yapar; ayrı bir model API anahtarı istemez. Bugün sayfası, gönderim, takvim ve sayılar için bir arayüzü var; Claude Code, Claude masaüstü ve Codex içinden de kullanılabilir. Lisansı AGPL-3.0.

## Gereksinimler

- Python 3.11 ya da üstü. macOS'taki hazır sürüm 3.9; gerekirse önce `brew install python@3.13`.
- Claude Pro ya da Max aboneliği ve oturum açılmış Claude Code (`claude login`), ya da ChatGPT aboneliği ve Codex CLI.
- Gönderim yapılacak bir posta kutusu: Google Workspace, Microsoft 365 ya da SMTP. README ayrı bir gönderim alan adı öneriyor.
- Yeni posta kutusunu "ısıtma" hizmeti ve bir adres denetleme hizmeti (README Reoon'u öneriyor, ayda 600 denetime kadar ücretsiz katmanı var). Adres denetleyici yoksa bulunan adresler tahmin sayılır ve gönderilmez.

## Kurulum

README iki yol anlatıyor. Birincisi, kurulumu Claude Code'a yaptırmak:

```bash
git clone https://github.com/ethanplusai/sellbird.git
cd sellbird
claude
```

Sonra "set up Sellbird for me" yaz; reponun `CLAUDE.md` dosyası adımları yönetir.

İkincisi, kendin kurmak:

```bash
# 1. Install. Use python3.13, not python3: on macOS bare python3 is 3.9.
python3.13 -m venv .venv && source .venv/bin/activate && pip install -e .

# 2. Add credentials. Every variable is documented inline.
cp .env.example .env && $EDITOR .env
```

## İlk çalıştırma

```bash
# 3. Learn your product from your website (writes sellbird.local.yaml).
sellbird train https://your-company.com

# 4. Confirm what makes a good prospect.
sellbird signals --confirm free

# 5. Find businesses. The default source is free and needs no account.
sellbird discover

# 6. Open the dashboard and start the loop.
sellbird dashboard          # prints a private link to http://127.0.0.1:5555
sellbird run
```

`https://your-company.com` yerine kendi siteni yaz. Agent'ına bağlamak için:

```bash
sellbird connect
```

Sonra Claude Code ya da Codex'te yeni bir oturum açıp "What needs me?" diye sor. Yalnız listeyi istersen adres denetiminden sonra durup `sellbird export` ile CSV alabilirsin.

## Sık takılınan yerler

- **İzin konusu (bu belgenin notu, README'de yok):** Türkiye'de ticari e-posta için İYS ve KVKK kuralları, Avrupa'da GDPR geçerli. Göndermeden önce alıcının iznini ya da muafiyetini kontrol et; gönderimi onaylı modda tut.
- macOS'ta `python3` 3.9'dur; komutlarda `python3.13` kullan.
- ChatGPT ve claude.ai'ın tarayıcı sürümleri bilgisayarındaki Sellbird'e ulaşamaz; ChatGPT aboneliğinde Codex'i kullan.
- Claude masaüstünde bağlantı görünmüyorsa uygulamayı tamamen kapatıp yeniden aç.

## Bağlantılar

- Repo: https://github.com/ethanplusai/sellbird
- Site: https://sellbird.ai
- Codex ile kurulum: https://github.com/ethanplusai/sellbird/blob/main/docs/codex.md
- Docker ile kurulum: https://github.com/ethanplusai/sellbird/blob/main/docs/docker.md
- Issues: https://github.com/ethanplusai/sellbird/issues
- Video: Haftanın Popüler Repoları, 9–11 Aralık 2026 Cuma bölümü (listenin 1. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-3 bölümü](../bolumler/2026-W50-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=m2JY2KerDI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
