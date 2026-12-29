---
repo: FxEmbed/FxEmbed
url: https://github.com/FxEmbed/FxEmbed
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-08-20
dogrulama: denenmedi
bolum: 2026-W52
ozet: X ve Bluesky bağlantılarını Discord ve Telegram'da video, anket ve çeviriyle düzgün önizletten açık kaynak servis.
---

# FxEmbed — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Ağustos 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

FxEmbed; FxTwitter, FixupX ve FxBluesky servislerinin arkasındaki kod. X (Twitter) ya da Bluesky bağlantısının başına birkaç harf ekleyince Discord, Telegram ve benzeri uygulamalarda önizleme video, birden çok görsel, anket, alıntı ve çeviriyle birlikte görünür. Hazır servisi kullanabilir ya da kendi sunucuna kurabilirsin. Lisansı MIT.

## Gereksinimler

- Hazır servis için hiçbir şey kurman gerekmez.
- Kendi sunucuna kurmak için Docker ve Docker Compose. Uygulama aslında bir Cloudflare Worker; Docker imajı onu yerelde Wrangler ile çalıştırır.

## Kurulum

Hazır servis için kurulum yok; "İlk çalıştırma" bölümüne geç.

Kendi sunucunda: repoyu indir. Kendi alan adını ya da anahtarını kullanacaksan önce ayar dosyalarını kopyalayıp düzenle:

```bash
cp .env.example .env
cp wrangler.example.toml wrangler.toml
cp branding.example.json branding.json
```

Derle ve başlat:

```bash
docker compose up -d --build
```

Durdurmak için:

```bash
docker compose down
```

## İlk çalıştırma

Paylaşacağın bağlantının alan adını değiştir (README):

- `twitter.com` bağlantısının başına `fx` ekle: `fxtwitter.com/…`
- `x.com` bağlantısının başına `fixup` ekle: `fixupx.com/…`
- `bsky.app` bağlantısının başına `fx` ekle: `fxbsky.app/…`

Kendi kurulumunda servis `http://localhost:8787` adresini dinler. Denemek için:

```bash
curl -H "Host: fxtwitter.com" -H "User-Agent: Discordbot/2.0" "http://localhost:8787/user/status/123"
```

## Sık takılınan yerler

- FxEmbed isteği `Host` başlığına göre yönlendirir; tarayıcıdan düz `localhost` açarsan yalnız yerel önekleri görürsün.
- `.env` değerleri derleme sırasında imaja girer. Alan adı listesini değiştirince `docker compose up -d --build` ile yeniden derle.

## Bağlantılar

- Repo: https://github.com/FxEmbed/FxEmbed
- Belgeler: https://docs.fxembed.com
- Kendi sunucuna kurma: https://docs.fxembed.com/deployment
- Servis durumu: https://status.fxtwitter.com
- Issues: https://github.com/FxEmbed/FxEmbed/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52 bölümü](../bolumler/2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=6VXiO5Xqcy4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
