---
repo: HeyPuter/everything
url: https://github.com/HeyPuter/everything
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-18
dogrulama: denenmedi
bolum: 2026-W53-2
ozet: Office, Slack, Photoshop ve AutoCAD gibi programların açık kaynak karşılıklarını tek repoda toplayan proje; uygulamalar tarayıcıda açılıyor.
---

# Everything — kurulum ve ilk örnek

> **Bu belge, README'nin 18 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Hesap ve kayıt ayrıntıları reponun içindeki uygulama README'lerinden: src/spreadsheet/README.md ve src/photo-studio/README.md (30 Aralık 2026'da okundu).

## Ne işe yarar

Everything Project, bilinen programları sıfırdan ve açık kaynak olarak yeniden yazıyor. Tek repoda ofis, iletişim, tasarım, mühendislik, finans ve iş uygulamaları ile oyunlar var. Örneğin Spreadsheet Excel'e, Documents Word'e, Photo Studio Photoshop'a, Teamchat Slack'e, CAD ise AutoCAD'e karşılık geliyor. README'deki tabloda çoğu uygulamanın yanında tarayıcıda açılan bir "Try it" bağlantısı ve kaynak klasörü duruyor. Lisansı MIT; ayrı lisans taşıyan üçüncü taraf kütüphaneler olabilir.

## Gereksinimler

- Kurmadan denemek için güncel bir tarayıcı yeter.
- Kendi bilgisayarında çalıştırmak için Node.js 22.12 ya da üstü ve git.
- Buluta kaydetmek için Puter hesabı. Spreadsheet belgesine göre uygulama oturum açmadan başlıyor; kaydetme ve dosya açma gibi adımlarda oturum istiyor.

## Kurulum

En kısa yol kurmamak: README'deki tablodan uygulamanın "Try it" bağlantısını aç (örneğin https://spreadsheet.puter.com ya da https://ps.puter.com).

Kendi bilgisayarında çalıştırmak için README'deki komutlar (`[app-name]` yerine `src` altındaki klasörün adını yaz):

```sh
git clone https://github.com/HeyPuter/everything.git
cd everything/src/[app-name]
npm install
npm run dev
```

## İlk çalıştırma

1. `src` klasöründen bir uygulama seç: `spreadsheet`, `documents`, `presentation`, `photo-studio`, `video-studio`, `cad`, `chess` gibi.
2. Yukarıdaki komutları o klasörün adıyla çalıştır.
3. Terminalde yazan yerel adresi tarayıcıda aç.
4. Spreadsheet ile denersen: uygulama doğrudan yeni bir sayfayla açılır. Dosyalar gerçek `.xlsx` olarak Puter bulutundaki kendi alanına kaydedilir (uygulamanın README'si).

## Sık takılınan yerler

- Oturum açmadığın sürece değişiklikler yalnız o sekmede ve tarayıcının yerel taslağında kalır; durum satırında "Sign in to save" yazar (Spreadsheet README'si).
- Photo Studio WebGPU kullanıyor, yoksa WebGL2'ye düşüyor. WebGPU güvenli bağlantı ister; geliştirirken `localhost` yeterli (Photo Studio README'si).
- Tabloda "Try it" bağlantısı açılmayan uygulamalar var (Expenses, Assets, Property Management); bunları kaynaktan çalıştırmak gerekiyor.

## Bağlantılar

- Repo: https://github.com/HeyPuter/everything
- Uygulama tablosu: https://github.com/HeyPuter/everything#office
- Issues: https://github.com/HeyPuter/everything/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-2 bölümü](../bolumler/2026-W53-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Yn4V899kyTY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
