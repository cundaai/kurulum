---
repo: wangzan101/Mika
url: https://github.com/wangzan101/Mika
lisans: Apache-2.0
surum: v0.1.72 (2026-12-22)
readme_tarihi: 2026-12-22
dogrulama: denenmedi
bolum: trend-short/t2026-12-23-4
ozet: Tek cümleyle verilen işi telefondaki uygulamaları ve web'i arka plandaki gizli bir ekranda kullanarak yapan, sunucusuz Android yapay zekâ asistanı.
---

# Mika — kurulum ve ilk örnek

> **Bu belge, README'nin 22 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Mika, telefonda yaşayan bir yapay zekâ asistanı: bir cümle söylersin, işi arka planda yapar. README'ye göre uygulamaları kullanır, web'de gezinir, kod çalıştırır, görsel ve video üretir, arama yapar ve cevaplar, telefonun verisini okuyup yazar. Ayrı, gizli bir arka plan ekranında çalıştığı için sen telefonu kullanmaya devam edersin. Ekranı okuyup düğmeleri bir insan gibi bulur, uygulamaya özel bağlantı gerekmez. Mika'nın sunucusu yoktur; yalnız senin seçtiğin model sağlayıcısıyla konuşur. Bilgisayardaki Claude Code ya da Codex gibi agent'lar da ona görev verebilir. Mika ücretsizdir; modeller sağlayıcının fiyatıyla ücretlendirilir. Lisansı Apache-2.0.

## Gereksinimler

- Sohbet, web ve dosyalar için Android 10 ve üstü; uygulamaları kullanması için Android 12 ve üstü, Android 14+ önerilir.
- Linux sandbox için arm64 cihaz.
- Bir model: Settings › Model'de API anahtarı (`<API_ANAHTARI>`) ya da ChatGPT, xAI veya OpenRouter hesabıyla giriş. Yerel ağdaki kendi modelin de "Custom" sağlayıcı olarak eklenebilir.
- Root ya da sürekli takılı bilgisayar gerekmez.

## Kurulum

README'nin üç adımı:

1. Releases sayfasından APK'yı indirip kur: https://github.com/wangzan101/Mika/releases/latest
2. Modeli bağla: Settings › Model'de API anahtarını gir ya da ChatGPT, xAI veya OpenRouter hesabıyla giriş yap (docs/models.en.md).
3. Telefondaki uygulamaları kullansın istiyorsan: Settings içindeki "Set up phone control" sihirbazını izle ve telefonda wireless debugging eşleştirmesini bir kez yap (docs/setup-guide.en.md). Yalnız sohbet, web ve dosya istiyorsan bu adımı atla.

Bilgisayarın varsa README, oradaki AI agent'a şu cümleyi göndermeyi öneriyor:

```
Follow https://github.com/wangzan101/Mika/blob/main/docs/install-with-agent.en.md to install Mika on the Android phone connected over USB.
```

## İlk çalıştırma

README'nin ilk örneği: "Set alarms for 9:40 and 10:00 tomorrow morning". Telefonunun yeterli olup olmadığını görmek için Settings › Phone control › Compatibility self-check (yaklaşık bir dakika). Mika'yı varsayılan dijital asistan yaparsan güç düğmesine uzun basarak ekranla birlikte çağırabilirsin; her uygulamadaki yüzen kapsülden "Ask about this screen" de seçilebilir.

## Sık takılınan yerler

- Wireless debugging kendiliğinden kapandıysa: Android onu Wi-Fi değişince ya da yeniden başlayınca kapatır; Mika izinle yeniden açar, bağlanamazsa "Set up phone control" ile yeniden eşleştir.
- Telefonunda wireless debugging yoksa telefon yardımcısını bilgisayardan USB ile başlatabilirsin (setup guide).
- Ödeme ve parola ekranları ekran görüntüsünü engeller; Mika orada senden devralmanı ister.
- README uyarısı: başka uygulamaları ve siteleri otomatik kullanmak onların kullanım koşullarına aykırı olabilir; WeChat gibi uygulamalar güvenlik uyarısı verebilir ya da girişi kısıtlayabilir. Önemli hesaplarda dikkatli ol, sonuçları denetle.
- Arayüz Türkçe dahil birçok dilde; yerleşik uygulama bilgisi Çince yazılmış ama Mika ile İngilizce ya da başka dilde konuşulabilir.

## Bağlantılar

- Repo: https://github.com/wangzan101/Mika
- Site: https://mikaphone.com
- Kurulum rehberi: https://github.com/wangzan101/Mika/blob/main/docs/setup-guide.en.md
- Modeller ve giriş: https://github.com/wangzan101/Mika/blob/main/docs/models.en.md
- SSS: https://github.com/wangzan101/Mika/blob/main/docs/faq.en.md
- Sürümler: https://github.com/wangzan101/Mika/releases (son sürüm v0.1.72, 22 Aralık 2026)
- Issues: https://github.com/wangzan101/Mika/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-23-4 videosu için hazırlandı: https://www.youtube.com/shorts/NbQTxiZGnJw. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
