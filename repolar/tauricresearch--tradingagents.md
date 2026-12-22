---
repo: TauricResearch/TradingAgents
url: https://github.com/TauricResearch/TradingAgents
lisans: Apache-2.0
surum: v1.0.3 (2026-12-13)
readme_tarihi: 2026-11-24
dogrulama: denenmedi
bolum: trend-short/t2026-12-21-7
ozet: Terminalde soruları araştırıp her rakamın kaynağını gösteren, uzman agent'lara iş dağıtan finans araştırma agent'ı; işlem yapmaz.
---

# TradingAgents — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

TradingAgents, terminalde çalışan bir finans araştırma agent'ı. Bir soru yazarsın; ana agent araştırmayı planlar, veri araçlarıyla sorunun gerektirdiğini okur, hesap araçlarıyla rakamları işler. Derinlik gerektiğinde her biri kendi bağlamında çalışan uzman agent'lara iş verir; bilinen araştırma türleri için skill'leri izler. Cevaptaki her rakam kaynağıyla işaretlenir, sonda numaralı kaynak listesi çıkar. Kendi agent'larını ve skill'lerini Markdown dosyası olarak ekleyebilirsin. README açıkça söylüyor: araştırır ve cevaplar, işlem (al-sat emri) yapmaz. Bu belge yatırım tavsiyesi değildir. Lisansı Apache 2.0.

## Gereksinimler

- Tauric Research hesabı ve Tauric API anahtarı (README'nin ilk adımı; başvurular, finansal tablolar ve haberler için). Başka bir model sağlayıcısı kullanacaksan da `/login` ile Tauric anahtarı eklenir.
- `curl` ve `sh` (kurucu için) ya da npm.

## Kurulum

1. Tauric Research'te kaydol ve API anahtarını oluştur (bağlantılar aşağıda).
2. Kur:

```bash
curl -fsSL https://tauric.ai/tradingagents/install.sh | sh
```

   Ya da npm ile: `npm i -g @tauric/tradingagents`

## İlk çalıştırma

```bash
tradingagents
```

Bir soru yaz ve Enter'a bas. Shift+Tab plan kipine geçer; agent önce bir araştırma planı önerir. README'deki komutlar:

| Komut | Ne yapar |
| --- | --- |
| `/` | Komutları açar |
| `/model` | Modeli ve ne kadar düşüneceğini seçer |
| `/resume` | Önceki bir oturuma döner |
| `/export` | Son cevabı PDF rapor, oturumu Markdown olarak kaydeder |
| `/copy` | Son cevabı kopyalar |
| `/help` | Bütün komutları ve tuşları listeler |

## Bağlantılar

- Repo: https://github.com/TauricResearch/TradingAgents
- Kayıt: https://tauric.ai/signup
- API anahtarı: https://tauric.ai/settings/api-keys
- Site: https://tauric.ai
- Sürümler: https://github.com/TauricResearch/TradingAgents/releases (son sürüm v1.0.3, 13 Aralık 2026)
- Issues: https://github.com/TauricResearch/TradingAgents/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-21-7 videosu için hazırlandı: https://www.youtube.com/shorts/SpPQjzHlNow. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
