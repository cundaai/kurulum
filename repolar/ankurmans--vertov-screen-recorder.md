---
repo: ankurmans/vertov-screen-recorder
url: https://github.com/ankurmans/vertov-screen-recorder
lisans: AGPL-3.0
surum: sürüm etiketi yok
readme_tarihi: 2026-11-29
dogrulama: denenmedi
bolum: trend-short/t2026-12-17-2
ozet: Kendi Cloudflare hesabında çalışan, ekranı kaydedip paylaşım bağlantısı veren ve videoyu metnini düzenleyerek kesmeni sağlayan açık kaynak ekran kaydedici.
---

# Vertov — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Vertov, kendi Cloudflare hesabında çalıştırabileceğin bir ekran kaydedici ve video mesaj aracı. Tarayıcı sekmesini, bir pencereyi, bütün ekranı ya da kamerayı kaydeder; kaydı durdurunca paylaşım bağlantısı verir. Videoyu, yazıya dökülmüş metnini düzenleyerek kesersin. Aynı kaydı bir API üzerinden metin olarak okuyabilir, Markdown özetini bir coding agent'a verebilirsin; sunucunun bir MCP endpoint'i de var. Bu repo ücretsiz, kendin barındırabileceğin sürüm; vertov.app'teki yönetilen hizmet aynı çekirdeğin üstüne yalnız orada olan özellikler ekliyor (README'nin "Open source and hosted" bölümü). README kendini Loom ve Cap alternatifi olarak da anlatıyor. Lisansı AGPL-3.0.

## Gereksinimler

- Bir Cloudflare hesabı. README'ye göre kendin çalıştırmak için Cloudflare Wrangler, D1, R2, Queues ve Containers konusunda çalışma bilgisi gerekiyor.
- Kayıt için Chrome eklentisi (repodaki `extension/` klasörü, düz Manifest V3 JavaScript).
- Kurulum, güncelleme ve faturalar sende: README, kendi barındırdığın kurulumlar için soru yanıtlamadıklarını ve hata bildirimi almadıklarını açıkça yazıyor.

## Kurulum

README adım adım bir kurulum anlatmıyor. "Self-hosting" bölümüne göre kendin çalıştırmak mümkün ama desteklenmiyor; kaynak okunup denetlenebilsin ve fork'lanabilsin diye yayımlanmış. Desteklenen yol README'ye göre https://vertov.app adresindeki barındırılan hizmet.

Kendin kurmak istersen başlangıç noktaları repodaki `wrangler.jsonc` dosyası (Cloudflare yapılandırması), CONTRIBUTING.md ve `extension/` klasörü. Düzenlenmiş videoları olan bir kurulumu güncellerken README önce veritabanı migration'larını uygulamanı söylüyor.

## İlk çalıştırma

README'deki örnek akış: Chrome eklentisiyle bir arayüz hatasını kaydet, Share › Copy for an AI agent ile özeti kopyala ve repoyla birlikte coding agent'ına ver.

Kayıtları koddan kullanmak (README):

- `GET /api/v1/videos/{id}` videoyu zaman damgalı metniyle JSON olarak döndürür; `?format=prompt` eklersen agent'a yapıştırılacak Markdown özet gelir.
- `POST /api/v1/videos` dosya yükler, `GET /api/v1/videos` videoları listeler. API anahtarını Settings › Agents altında oluşturursun; anahtar `Authorization: Bearer rk_…` başlığıyla gönderilir.

Kendi sunucundaki MCP endpoint'ini Claude Code'a bağlamak (adresi ve anahtarı kendi değerlerinle değiştir; Settings › Agents bu satırı doldurulmuş hâlde gösterir):

```bash
claude mcp add --transport http vertov https://your-vertov.example/mcp --header "Authorization: Bearer <API_ANAHTARI>"
```

## Sık takılınan yerler

- Kendi sunucundaki MCP endpoint'inde oturum açma akışı yok; bu yüzden claude.ai ve ChatGPT'deki gibi oturum isteyen connector'lar bağlanamaz (README).
- Kırpılmış ya da kesilmiş videoyu izleyenler, çıkarılan kısımları siyah ve sessiz bir kopyayı görür; kopya son düzenlemeden yaklaşık bir dakika sonra hazırlanır, o sırada "This video is being updated" yazabilir (README, `VIEWER_COPIES` ayarı).

## Bağlantılar

- Repo: https://github.com/ankurmans/vertov-screen-recorder
- Barındırılan hizmet: https://vertov.app
- API ve webhook belgeleri: https://vertov.app/docs/api (her kurulum `/docs/api` altında da sunar)
- MCP rehberi: https://vertov.app/docs/mcp
- Issues: https://github.com/ankurmans/vertov-screen-recorder/issues
- Video: Haftanın Popüler Repoları, 17 Aralık 2026 tek repoluk Short

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-17-2 videosu için hazırlandı: https://www.youtube.com/shorts/YDmM1DDZQOE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
