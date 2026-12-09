---
repo: InlitX/GymMane
url: https://github.com/InlitX/GymMane
lisans: GPL-3.0
surum: v2.7.0 (2026-12-04)
readme_tarihi: 2026-12-04
dogrulama: denenmedi
bolum: trend-short/t2026-12-08-3
ozet: Hesapsız, reklamsız ve internet izni olmadan çalışan, Android için açık kaynak spor salonu antrenman kaydı uygulaması.
---

# GymMane — kurulum ve ilk örnek

> **Bu belge, README'nin 4 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

GymMane, Android için internetsiz çalışan bir antrenman kayıt uygulamasıdır. Vücut haritasında çalışmak istediğin kaslara dokunursun, uygulama bir antrenman hazırlar; tekrar, ağırlık ve dinlenme sayacıyla setlerini kaydedersin. README'ye göre 500'den fazla hareket animasyon ve açıklamayla gelir; hacim, seri, rekorlar, tahmini 1RM ile güç eğrileri, aktivite ısı haritası ve vücut ölçüleri izlenir. Hesap, reklam, analitik ve internet izni yoktur; antrenman verisi telefondan çıkmaz. CSV dışa aktarma, ZIP yedek ve Hevy, Strong, JEFIT gibi uygulamalardan içe aktarma vardır. Beslenme bölümü beta. Lisansı GPL-3.0.

## Gereksinimler

- Android 7.0 ve üstü (desteklenir).
- Kendi sunucunda tarayıcıdan kullanmak için: Docker ve Docker Compose (ya da SELFHOST.md'deki öbür yollar).
- Wear OS 3+ beta; iOS 15+ README'ye göre "In progress", henüz yok.

## Kurulum

README'de "Install" başlığı yok; kurulum "Download" bölümünde anlatılıyor: uygulama F-Droid, IzzyOnDroid, OpenAPK, Obtainium ya da GitHub Releases (https://github.com/InlitX/GymMane/releases/latest) üzerinden kurulur. Hangi APK'yı seçeceğinden emin değilsen README `arm64-v8a` dosyasını önerir.

Kendi sunucunda, tarayıcıdan büyük ekran için (README'nin "Self-hosted" bölümü; veriler o makinede tek klasörde durur):

```sh
curl -fsSLO https://raw.githubusercontent.com/InlitX/GymMane/main/compose.yaml
docker compose up -d
```

Docker yoksa Linux, macOS, Windows ve Proxmox VE için tek satırlık kurucular, Unraid şablonu ve Synology, QNAP, TrueNAS, CasaOS ya da Portainer için compose dosyası SELFHOST.md'de.

Kaynaktan APK derlemek (README'nin "Contributing" bölümü):

```bash
git clone https://github.com/InlitX/GymMane.git
cd GymMane
flutter pub get
flutter build apk --release
```

## İlk çalıştırma

README adım adım bir ilk kullanım anlatmıyor; "What it does" bölümüne göre akış şöyle:

1. Uygulamayı aç; hesap açman gerekmez.
2. Vücut haritasında çalışmak istediğin kaslara dokun, uygulama bir antrenman oluşturur.
3. Her set için tekrar ve ağırlığı gir; dinlenme sayacı setler arasında çalışır.
4. İlerlemeni Progress ekranında hacim, rekorlar ve güç eğrileriyle izle.

Başka bir uygulamadan geliyorsan Hevy, Strong, Lyfta, Liftosaur, JEFIT, StrongLifts, FitNotes ya da openGym kayıtlarını içe aktarabilirsin.

## Sık takılınan yerler

- Telefonla sunucu kurulumu arasında eşitleme Syncthing ile yapılır; ayrıntısı SELFHOST.md'de (README).
- Beslenme bölümünü kullanmıyorsan **Settings › Beta** altında kapatabilirsin.
- Barkod okuma uygulamada yok; topluluğun ayrı uygulaması GymMane Scanner (MIT) bu işi görür (README).
- Bilgisayardaki bir AI uygulamasının antrenman kaydını okuması için yalnız okuyan küçük bir MCP server var; eşitlenmiş yedekleri okur (MCP.md).

## Bağlantılar

- Repo: https://github.com/InlitX/GymMane
- Site: https://inlitx.github.io/GymMane/
- Sürümler: https://github.com/InlitX/GymMane/releases (son sürüm v2.7.0, 4 Aralık 2026)
- Kendi sunucunda kurulum: https://github.com/InlitX/GymMane/blob/main/SELFHOST.md
- Wear OS: https://github.com/InlitX/GymMane/blob/main/WEAR.md · MCP: https://github.com/InlitX/GymMane/blob/main/MCP.md
- Issues: https://github.com/InlitX/GymMane/issues
- Video: Haftanın Popüler Repoları, GymMane Short'u (8 Aralık 2026)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-08-3 videosu için hazırlandı: https://www.youtube.com/shorts/I4lHeJbud7s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
