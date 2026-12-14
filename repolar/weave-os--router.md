---
repo: weave-os/router
url: https://github.com/weave-os/router
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-13
dogrulama: denenmedi
bolum: trend-short/t2026-12-13-7
ozet: Anthropic, OpenAI ve Gemini API isteklerinin her biri için modeli kendisi seçen, hazır hizmet olarak ya da kendi sunucunda çalışan model router proxy'si.
---

# Weave Router — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Weave Router, her API isteği için modeli seçen bir proxy. Anthropic, OpenAI ve Gemini API'leriyle çalışır; Claude Code, Codex, Copilot, OpenCode, Pi gibi coding araçlarına ya da kendi uygulamana bağlanır. Model seçimini bir HMM sınıflandırıcı politikası yapar; streaming, tool call ve görsel girdi desteklenir. Weave'in barındırdığı hazır router'ı kullanabilir ya da kendi sağlayıcı anahtarlarınla kendin çalıştırabilirsin. README'ye göre kendi sunucundaki HMM, hazır hizmetteki politikanın donmuş, sade bir sürümü. Lisansı Apache-2.0.

## Gereksinimler

- Hazır router için Node 18 ya da üstü ve bir router anahtarı (Weave panelinde Settings → API keys). Hazır hizmetin ücretlendirmesi için Weave'in sitesine bak.
- Kendin çalıştırmak için Docker, Go 1.26 ya da üstü, bir sağlayıcı API anahtarı ve reponun yerel kopyası.

## Kurulum

Hazır router: kurucuyu çalıştır ve adımları izle.

```bash
npx @weave-os/router
```

Aracı doğrudan seçmek için:

```bash
npx @weave-os/router --claude
npx @weave-os/router --codex
npx @weave-os/router --copilot
npx @weave-os/router --opencode
npx @weave-os/router --pi
```

Kendi bilgisayarında denemek (README'deki OpenRouter örneği; anahtarı ve parolayı kendininkiyle değiştir):

```bash
git clone https://github.com/weave-os/router.git
cd router
echo 'OPENROUTER_API_KEY=<API_ANAHTARI>' >> .env.local
echo 'ROUTER_ADMIN_PASSWORD=<GÜÇLÜ_BİR_PAROLA>' >> .env.local
make full-setup
```

Bu komut router'ı ve Postgres'i başlatır, bir router anahtarı (`rk_...`) üretir ve Claude Code'u kurmayı önerir. Router `http://localhost:8080` adresinde, panel `http://localhost:8080/ui/` adresinde dinler. Başka bir aracı yerel router'a bağlamak için kurucu komutuna `--local` ekle:

```bash
npx @weave-os/router --codex --local
```

## İlk çalıştırma

1. Kurucunun ayarladığı aracı (örneğin Claude Code) her zamanki gibi başlat; istekler artık router üzerinden gider.
2. Copilot'ta model seçicide Weave Router görünür; `copilot --model weave/auto` ile de başlatılabilir.
3. Codex'i önceki sağlayıcısına döndürmek için `npx @weave-os/router off --codex`, yeniden Weave'e geçmek için `on --codex`, ayarı kaldırmak için `--uninstall --codex`.

## Sık takılınan yerler

- `make full-setup` sabit kimlik bilgileri ve sahte bir sınıflandırıcıyla yerel geliştirme yığını kurar; README açıkça "deploy etme" diyor. Kendi sunucunda üretimde çalıştırmak için `docs/SELF_HOSTED.md`.
- Yönetici parolası verilmezse çıkarım çalışır ama panel yönetimi kapalı kalır (README).
- Cursor taban adresini kendi sunucularından çağırır, bu yüzden `localhost` router'a ulaşamaz: hazır router'ı ya da herkese açık bir adresi kullan (README).

## Bağlantılar

- Repo: https://github.com/weave-os/router
- Ürün sayfası: https://weaveos.com/products/router
- Hızlı başlangıç: https://weaveos.com/router/quickstart
- Kurulum rehberi: https://github.com/weave-os/router/blob/main/install/README.md
- Kendi sunucunda çalıştırma: https://github.com/weave-os/router/blob/main/docs/SELF_HOSTED.md
- Issues: https://github.com/weave-os/router/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-13-7 videosu için hazırlandı: https://www.youtube.com/shorts/juS-jQ0-3Dc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
