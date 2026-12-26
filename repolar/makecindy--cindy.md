---
repo: makecindy/cindy
url: https://github.com/makecindy/cindy
lisans: Apache-2.0
surum: v0.1.204 (2026-12-24)
readme_tarihi: 2026-12-20
dogrulama: denenmedi
bolum: trend-short/t2026-12-25-8
ozet: Bilgisayarda başlayan işi telefondan sürdüren, Claude Code, Codex ve Pi arasında geçiş yapabilen açık kaynak yapay zekâ agent'ı.
---

# cindy — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Cindy, bilgisayarların ve telefonun için bir yapay zekâ agent'ı. İşi bilgisayarda başlatıp telefondan sürdürebilir, dosyalarını açabilir ya da yerleşik uzak masaüstüyle ekranı yönetebilirsin. Görevin ortasında Claude Code'dan Codex'e ya da Pi'ye geçilebilir; yeni araca o ana kadarki işin devri verilir. Var olan aboneliklerin, kendi API anahtarların, yerel modeller ya da Cindy'nin model hizmeti kullanılabilir. README'ye göre istemci ücretsizdir, ama bu sınırsız model kullanımı demek değildir: sağlayıcının sınırları ve ücretleri geçerlidir. Lisansı Apache-2.0.

## Gereksinimler

- macOS, Windows, Linux, iOS ya da Android
- Desteklenen bir abonelik (Claude Code ya da Codex planı), API anahtarı ya da yerel model
- Uzaktan erişim için bilgisayarın açık ve aynı hesapla oturum açmış olması, ilgili izinlerin verilmesi
- Kaynaktan geliştirme için Node.js >= 22.13, pnpm 11.x ve Git LFS

## Kurulum

Hazır uygulamayı https://cindy.app/download adresinden indir. Linux için reponun Ubuntu, Arch Linux ve Omarchy rehberi var (docs/linux.md).

Kaynak kodla çalışmak için README'deki en kısa başlangıç:

```bash
git clone https://github.com/makecindy/cindy.git
cd cindy
git lfs pull
pnpm install
```

Geliştirme kurulumunun kalanı CONTRIBUTING.en.md dosyasında. Backend hizmeti bu repoda değil.

## İlk çalıştırma

README adım adım bir ilk görev anlatmıyor. README'deki bilgilere göre:

1. Uygulamayı aç; Cindy hesabıyla gir ya da yalnız yerel agent'lar için giriş ekranında "Skip Sign-In" seç.
2. Aboneliğini yetkilendir, API anahtarını ekle ya da yerel bir model bağla.
3. Bir agent ve model seçip görevi yaz.
4. Telefondan sürdürmek için telefonda aynı hesapla oturum aç.

## Sık takılınan yerler

- "Skip Sign-In" ile sunucuya bağlı özellikler çalışmaz.
- Uzaktan erişim bütün diski eşitlemez; proje dosyaları kendi bilgisayarında kalır.
- Uzak masaüstü ve model paylaşımı ayrı izinler ister.

## Bağlantılar

- Repo: https://github.com/makecindy/cindy
- Site: https://cindy.app
- Linux rehberi: https://github.com/makecindy/cindy/blob/main/docs/linux.md
- Sık sorulanlar: https://github.com/makecindy/cindy/blob/main/docs/faq.md
- Issues: https://github.com/makecindy/cindy/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-25-8 videosu için hazırlandı: https://www.youtube.com/shorts/vk1y_oEtYtU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
