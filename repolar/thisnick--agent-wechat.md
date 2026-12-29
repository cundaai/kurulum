---
repo: thisnick/agent-wechat
url: https://github.com/thisnick/agent-wechat
lisans: MIT
surum: v4.18.0 (2026-12-26)
readme_tarihi: 2026-12-27
dogrulama: denenmedi
bolum: 2026-W52
ozet: WeChat'i resmî uygulama olmadan masaüstünden, komut satırından, API'den ve agent'tan kullandıran açık kaynak istemci.
---

# agent-wechat — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Agent WeChat, WeChat hesabını resmî uygulamayı çalıştırmadan kullanmanı sağlayan açık kaynak bir istemci. Masaüstü uygulaması, `wx` komut satırı aracı, HTTP ve WebSocket API'si ve OpenClaw plugin'i aynı arka planı paylaşır. Mesajlar, gruplar, fotoğraf ve video, sesli mesaj, sesli ve görüntülü arama, Moments ve Favorites desteklenir. Lisansı MIT.

**Dikkat:** README'ye göre bu bağımsız bir proje; Tencent yapmadı ve onaylamadı. WeChat'in kendi koşulları hesabın için geçerli kalır ve WeChat resmî olmayan istemci kullanan hesapları kısıtlayabilir.

## Gereksinimler

- Bir WeChat hesabı ve girişi onaylamak için telefonun.
- Masaüstü uygulaması için GitHub Releases sayfasındaki kurulum dosyası (`wx` aracı ve FFmpeg içinde gelir).
- Komut satırı için npm. Ses ve video için servisin çalıştığı makinede FFmpeg.

## Kurulum

Masaüstü uygulaması: https://github.com/thisnick/agent-wechat/releases sayfasından kurulum dosyasını indir.

Komut satırı ve HTTP API:

```bash
npm install -g --allow-scripts=@agent-wechat/cli @agent-wechat/cli
wx serve
```

OpenClaw plugin'i:

```bash
openclaw plugins install @agent-wechat/agent-wechat
```

## İlk çalıştırma

Masaüstünde: **Use this device** seçeneğini seç, WeChat profilini ekle, girişi telefonundan onayla.

Komut satırında `wx serve` açıkken ikinci bir terminalde:

```bash
wx auth login
wx chats list
wx messages send CHAT_ID --text "Hello from wx"
```

`CHAT_ID` yerine `wx chats list` çıktısındaki sohbet kimliği gelir.

Hesap bağlamadan arayüzü denemek için, repoyu indirdikten sonra içindeki simülatör:

```bash
pnpm install --frozen-lockfile
pnpm client:dev
```

## Sık takılınan yerler

- Ana hesabınla başlama: hesabın kısıtlanabileceğini README açıkça yazıyor.
- OpenClaw plugin'inde kişisel mesaj ve grup izin listeleri varsayılan olarak kapalı; kurulumdan sonra ayarlanır.
- Arama yalnız cihazda saklanan geçmişi kapsar; ücretli çıkartma paketleri desteklenmez.

## Bağlantılar

- Repo: https://github.com/thisnick/agent-wechat
- Belgeler: https://thisnick.github.io/agent-wechat/
- Masaüstü rehberi: https://thisnick.github.io/agent-wechat/start/desktop/
- OpenClaw kurulumu: https://thisnick.github.io/agent-wechat/start/openclaw/
- Sürümler: https://github.com/thisnick/agent-wechat/releases

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52 bölümü](../bolumler/2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=6VXiO5Xqcy4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
