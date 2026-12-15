---
repo: Ray-lea/Argus
url: https://github.com/Ray-lea/Argus
lisans: AGPL-3.0
surum: v0.8.0 (2026-12-07)
readme_tarihi: 2026-12-11
dogrulama: denenmedi
bolum: trend-short/t2026-12-14-6
ozet: Rust ve GPUI Kit ile yazılmış, işlemleri, performans geçmişini, dosya kilitlerini ve bağlantıları gösteren hızlı ve modern bir Windows görev yöneticisi.
---

# Argus — kurulum ve ilk örnek

> **Bu belge, README'nin 11 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README Çince yazılmış; aşağıdaki açıklamalar README'nin Çince metninden aktarıldı.

## Ne işe yarar

Argus, Windows için hızlı, modern ve bilgi dolu bir görev yöneticisidir. Rust ile doğrudan Windows'un yerel arayüzlerini çağırır, arayüzü GPUI Kit bileşenleriyle kurulur ve grafikler ekran yenileme hızıyla akar. README'nin saydığı başlıca özellikler:

- İşlemler: uygulamaya, işlem ağacına ya da listeye göre görüntüleme, arama, sıralama, işlem ağacını sonlandırma; çoklu seçimle toplu sonlandırma ya da öncelik ayarı.
- Performans: çekirdek başına işlemci, frekans, sıcaklık ve güç; bellek, disk (sağlık ve SMART dahil), ağ ve ekran kartı.
- Geçmiş: bir zaman aralığı seçip grafikte herhangi bir ana tıklayınca o an en yoğun işlemleri görme.
- Dosya kilidi: bir dosya ya da klasörü pencereye sürükleyince onu tutan işlemleri listeleme.
- Bağlantılar ve portlar: porta göre bağlantı ve ait olduğu işlemi bulup bağlantıyı kesme.
- Hizmetler ve başlangıç öğeleri, sistem tepsisi ve masaüstü göstergeleri, sistemin görev yöneticisinin yerine geçip Ctrl+Shift+Esc'e cevap verme.
- AI erişimi: bilgisayardaki AI istemcileri MCP üzerinden işlemleri, performansı ve geçmişi yalnız okuyabilir; varsayılan olarak kapalı.
- Kullanım telemetrisi ve otomatik çökme raporu yok (README).

Lisansı AGPL-3.0.

## Gereksinimler

- Windows (README yalnız Windows için yazılmış).
- Standart kullanıcı yetkisi bütün işlemleri görmeye yeter; ayrıcalıklı hizmet ve yönetici olarak çalıştırma isteğe bağlı açılır.
- Kaynaktan derlemek için Rust araç zinciri (README'deki `start.bat` betiği).

## Kurulum

README adım adım kurulum anlatmıyor. README'nin başındaki sürüm rozetleri ve "下载" (indir) bağlantısı indirmeyi gösteriyor; hazır sürümler GitHub sürümler sayfasında: https://github.com/Ray-lea/Argus/releases

Uygulama içinden güncelleme var (kararlı ve test kanalları, arka planda indirme).

Kaynaktan çalıştırmak için README'deki komutlar (PowerShell, repo klasöründe):

```powershell
.\start.bat           # 开发模式：Rust 与资源文件修改后自动编译并重启，编译失败时保留当前实例
.\start.bat build     # 发布构建：生成 target\release\argus.exe
```

İlk satır geliştirme kipi (Rust ve kaynak dosyaları değişince yeniden derleyip başlatır), ikincisi `target\release\argus.exe` dosyasını üreten sürüm derlemesidir.

## İlk çalıştırma

README ayrı bir ilk çalıştırma adımı vermiyor. Uygulamayı açınca İşlemler sayfası gelir; üstte işlemci, bellek, disk, ağ ve ekran kartı grafikleri, altta uygulamalar ve kaynak kullanımları görünür. Pencereyi Ctrl+Alt+Esc ile her an gösterip gizleyebilirsin.

Bir AI istemcisine bağlamak için önce Ayarlar'daki AI erişimi grubunda "AI istemcilerinin erişimine izin ver" seçeneğini aç. Sonra ya karttaki komutu kopyalayıp AI istemcisine ver ya da yapılandırmayı elle MCP ayar dosyasına ekle. README'deki örnek (program yolu kartta gösterilene göre değişir):

```json
{
  "mcpServers": {
    "argus": {
      "command": "C:\\Program Files\\Argus\\argus.exe",
      "args": ["--mcp"]
    }
  }
}
```

## Bağlantılar

- Repo: https://github.com/Ray-lea/Argus
- Site: https://argustask.com
- Sürümler ve indirme: https://github.com/Ray-lea/Argus/releases (son sürüm v0.8.0, 7 Aralık 2026)
- Issues: https://github.com/Ray-lea/Argus/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-14-6 videosu için hazırlandı: https://www.youtube.com/shorts/p2QN2rl5x-k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
