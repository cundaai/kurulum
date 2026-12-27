---
repo: Gamer92000/echo-dot-assist
url: https://github.com/Gamer92000/echo-dot-assist
lisans: MIT
surum: v2026.12.08.160405 (2026-12-08)
readme_tarihi: 2026-12-21
dogrulama: denenmedi
bolum: trend-short/t2026-12-26-6
ozet: Desteklenen Amazon Echo cihazlarını Alexa yerine Home Assistant'ın sesli asistanıyla çalışan, Amazon'a bağlanmayan cihazlara çevirir.
---

# echo-dot-assist — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

echo-dot-assist, eski bir Amazon Echo'yu Home Assistant'ın sesli asistanına çevirir. Amazon'un mikrofon işleme ve uyandırma sözcüğü motoru cihazda kalır, Alexa gider; yerine Home Assistant'ın ESPHome cihazı olarak gördüğü küçük bir program (hassmic) çalışır. Echo'nun Amazon'la bağlantısı güvenlik duvarıyla kesilir. Music Assistant ile çok odalı müzik, Bluetooth hoparlör ve Bluetooth proxy özellikleri de var. Lisansı MIT.

> **Dikkat:** README açıkça uyarıyor: kod, notlar ve belgeler bir yapay zekâ (Claude) ile yazılmış, bağımsız denetimden geçmemiş ve her modelden tek cihazda denenmiş. Kurulum bootloader kilidini açar ve sistem bölümüne yazar; Echo'yu kullanılamaz hâle getirebilir. Garanti ve destek yok. Yalnız kendine ait ve kaybetmeyi göze aldığın bir cihazda dene.

## Gereksinimler

- Desteklenen bir Echo ve modelin sayfasında yazan tam firmware. README'de çalışır diye işaretlenenler: Echo Dot 3. nesil (2018, D9N29T), Echo Dot 2. nesil, Echo 2. nesil, Echo Show 5 (1. ve 2. nesil), Echo Show 8 (1. ve 2. nesil) ve Echo Input. 2019–2020 yapımı Dot 3 (C78MP8) ve saatli Dot 3 (36EBT3) desteklenmiyor.
- Echo'ya USB ile erişim: bazı modellerde micro-USB kablo yeter, bazılarında kasayı açmak ve lehim gerekir.
- Doğrudan Linux çalışan bir bilgisayar (macOS, sanal makine ve WSL olmaz; canlı USB bellek olur) ve `adb`, `fastboot`, `python3`, `make`, `unzip`, `debugfs`. Kilidi önceden açılmış Echo, Windows'ta Git Bash ile de kurulabilir.
- Çalışan bir Assist pipeline'ı olan Home Assistant 2026.8 ya da üstü.
- WPA2 parolalı ya da parolasız, Home Assistant'a erişen bir Wi-Fi ağı.

## Kurulum

Echo'yu Alexa uygulamasıyla kurma ve kurulum isteyene kadar Wi-Fi'a bağlama: güncellemeler kilit açma yolunu kapatabiliyor.

Repoyu indirdikten sonra klasöründe rehberli kurulumu başlat:

```sh
scripts/setup.sh
```

Script eksik araçları kurmayı önerir ve yalnız senin yapman gereken adımlarda durur: dosya indirme, kablo ya da lehim, kilit açma, Wi-Fi parolası. Bootloader kilidini, modelin XDA konusundaki adımlarla kendin açarsın. Kurulum Echo'nun içini siler; önce yazılı `yes` onayı ister.

Hiçbir şey çalıştırmadan bütün komutları görmek için README `--dry-run` seçeneğini veriyor.

## İlk çalıştırma

1. Echo ağa bağlanınca Home Assistant onu kendiliğinden bulur; cihazı ekle.
2. Bir Assist pipeline'ı seç.
3. "Alexa" de ve bir komut ver. Uyandırma sözcüğü sonradan değiştirilebilir.
4. Öbür ayarlar Echo'nun kendi sayfasında: `http://<echo-ip>:28931/`. Tarayıcına izin vermek için cihazdaki eylem düğmesine basılır.

## Sık takılınan yerler

- Kurulumu Ctrl-C ile durdurabilirsin; sonraki çalıştırma kaldığı yerden sürer. Hata çıktısı `build/<codename>/setup.log` dosyasında.
- Kurulumun oluşturduğu `secrets/update.key` dosyasını yedekle ve kimseyle paylaşma: güncellemeleri imzalar ve Wi-Fi üzerinden adb erişimini açar.
- Hangi firmware sürümlerinin kilidinin hâlâ açıldığı izlenmiyor; tutmayan bir kilit açma denemesi Echo'yu kullanılamaz bırakabilir.
- Windows için adım adım rehber ayrı bir belgede (aşağıda).

## Bağlantılar

- Repo: https://github.com/Gamer92000/echo-dot-assist
- Desteklenen modeller: https://github.com/Gamer92000/echo-dot-assist/blob/main/devices/MODELS.md
- Windows rehberi: https://github.com/Gamer92000/echo-dot-assist/blob/main/docs/WINDOWS.md
- Wiki: https://github.com/Gamer92000/echo-dot-assist/wiki
- Issues: https://github.com/Gamer92000/echo-dot-assist/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-26-6 videosu için hazırlandı: https://www.youtube.com/shorts/zcvsiPHvheU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
