---
repo: ArnasDon/wacrm
url: https://github.com/ArnasDon/wacrm
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-04
dogrulama: denenmedi
bolum: 2026-W50-2
ozet: Resmî WhatsApp Business API üzerinde ortak gelen kutusu, kişiler, satış hunisi, toplu mesaj ve otomasyon sunan, kendi sunucuna kurduğun açık kaynak WhatsApp CRM şablonu.
---

# wacrm — kurulum ve ilk örnek

> **Bu belge, README'nin 4 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

wacrm, WhatsApp için açık kaynak ve kendi sunucuna kurduğun bir CRM şablonudur: repoyu fork'layıp kendi markanla yayınlarsın. Resmî WhatsApp Business API (Meta Cloud API) üzerinde çalışır. README'nin saydıkları: birden çok temsilcinin tek numarada çalıştığı ortak gelen kutusu, etiketli kişi listesi ve CSV içe aktarma, Kanban satış hunisi, Meta onaylı şablonlarla toplu mesaj (teslim ve okundu takibiyle), görsel otomasyon kurucu, kendi OpenAI ya da Anthropic anahtarınla yapay zekâ yanıt yardımcısı ve bilgi bankası, gerçek zamanlı panel, rol tabanlı ekip hesapları, herkese açık REST API (`/api/v1`) ve CRM'i Claude, Cursor gibi asistanlardan yönetmek için MCP sunucusu. Veri senin Supabase projende durur; koltuk başı ücret yok. Yığın: Next.js 16, React 19, TypeScript, Tailwind v4, Supabase. Lisansı MIT.

## Gereksinimler

- Node.js ve npm.
- Bir Supabase projesi (Postgres, Auth, Storage); bilgileri `.env.local` dosyasına girilir.
- Meta tarafında WhatsApp Business API (Cloud API) bilgileri; README "Supabase + Meta creds" diyor ve ayrıntıyı WhatsApp setup belgesine bırakıyor: https://wacrm.tech/docs/whatsapp-setup
- Canlı kullanımda HTTPS: README'ye göre WhatsApp Business webhook'u HTTPS ister.
- Toplu mesajlar için Meta onaylı mesaj şablonları.
- İsteğe bağlı, ücretli: yapay zekâ yanıt yardımcısı için kendi OpenAI ya da Anthropic API anahtarın (`<API_ANAHTARI>`; şifreli saklanır).

## Kurulum

Önce GitHub'da repoyu kendi hesabına fork'la, sonra yerelde (README'deki komutlar):

```bash
# Fork on GitHub first: https://github.com/ArnasDon/wacrm → Fork
git clone https://github.com/<your-username>/wacrm.git
cd wacrm
npm install
cp .env.local.example .env.local   # fill in Supabase + Meta creds
npm run dev
```

`.env.local` içine Supabase ve Meta bilgilerini gir. Supabase migration'ları ve WhatsApp yapılandırması README'de değil, site belgelerinde: Supabase setup (https://wacrm.tech/docs/supabase-setup), Environment variables (https://wacrm.tech/docs/environment-variables).

Docker tercih edersen: Dockerfile ve Docker Compose kurulumu docs/docker.md belgesinde.

Canlıya alma: README, Hostinger'ın yönetilen Node.js barındırmasını öneriyor ve test ettikleri yol olduğunu söylüyor; bu **ücretli** bir barındırma planıdır (README'deki bağlantılar yönlendirme kodlu). README'ye göre Hostinger zorunlu değil, wacrm Node.js'in çalıştığı her yerde çalışır (Vercel, Railway, kendi VPS'in). Hostinger adımları: https://wacrm.tech/docs/deployment-hostinger

## İlk çalıştırma

1. `npm run dev` çalışırken http://localhost:3000 adresini aç; giriş yapmadıysan `/login` sayfasına, yaptıysan `/dashboard`'a yönlenirsin.
2. Arayüz dili için `.env.local` içinde `NEXT_PUBLIC_APP_LOCALE` değerini `en`, `ko`, `pt` ya da `es` yap (Türkçe yok).
3. WhatsApp numaranı bağlamak için WhatsApp setup belgesini izle; "Save Configuration" adımında hata alırsan docs/whatsapp-connection-troubleshooting.md her hatanın anlamını ve Meta desteğine verilecek kodu anlatıyor.

README ilk mesaj ya da ilk otomasyon için adım adım bir örnek vermiyor; Getting started belgesine yönlendiriyor: https://wacrm.tech/docs/getting-started

## Sık takılınan yerler

- Doğrulama ve parola sıfırlama e-postalarındaki bağlantılar senin alan adın yerine `localhost:3000`'e dönüyorsa: Supabase'te izin verilen adresler ayarı; docs/auth-emails.md (README).
- Tek kurulumda birden çok WhatsApp Business hesabı (WABA): `META_APP_SECRET` virgülle ayrılmış liste alır; docs/multi-waba.md (README).
- Aynı adlı başka ürünlerle karıştırma: WACRM Chrome eklentisi, WACRM Shopify uygulaması ve wacrm.net ayrı ürünlerdir (README).
- Repo bir şablon: hata ve güvenlik bildirimleri kabul ediliyor, yeni özellikleri kendi fork'unda yapman bekleniyor (README).

## Bağlantılar

- Repo: https://github.com/ArnasDon/wacrm
- Site ve belgeler: https://wacrm.tech · https://wacrm.tech/docs
- Kurulum belgeleri: https://wacrm.tech/docs/getting-started · https://wacrm.tech/docs/supabase-setup · https://wacrm.tech/docs/whatsapp-setup · https://wacrm.tech/docs/troubleshooting
- Public API: https://github.com/ArnasDon/wacrm/blob/main/docs/public-api.md · MCP: https://github.com/ArnasDon/wacrm/blob/main/docs/mcp.md · Docker: https://github.com/ArnasDon/wacrm/blob/main/docs/docker.md
- Issues: https://github.com/ArnasDon/wacrm/issues
- Video: Haftanın Popüler Repoları, 7–9 Aralık 2026 Çarşamba bölümü (listenin 4. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-2 bölümü](../bolumler/2026-W50-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=67TdTcGYh8s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
