---
repo: poteto/hiring-without-whiteboards
url: https://github.com/poteto/hiring-without-whiteboards
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-11-30
dogrulama: denenmedi
bolum: 2026-W51-3
ozet: Mülakatlarında bilmece ve ezber algoritma soruları yerine günlük işe benzeyen görevler kullanan şirketleri ve ekipleri toplayan bir liste.
---

# hiring-without-whiteboards — kurulum ve ilk örnek

> **Bu belge, README'nin 30 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Hiring Without Whiteboards, "beyaz tahta" mülakatı yapmayan şirketlerin ve ekiplerin listesi. Burada beyaz tahta bir mecaz: kötü mülakatla özdeşleşen bilgisayar bilimi bilgi yarışması soruları, bulmacalar ve HackerRank/LeetCode tarzı canlı kodlama siteleri kastediliyor. Listedeki şirketler günlük işe benzeyen yöntemler kullanıyor: gerçek bir problem üzerinde birlikte kod yazma, ücretli ya da ücretsiz ev ödevi projesi, tasarım tartışması gibi. Her satırda şirketin adı ve iş ilanı sayfası, şehirleri ve mülakat sürecinin kısa anlatımı var; 30 Kasım 2026 hâlinde yaklaşık 770 satır. Repoda ayrıca daha iyi mülakat için öneriler (RECOMMENDATIONS.md) ve listeye girme ölçütleri (CRITERIA.md) bulunuyor. Lisansı MIT.

## Gereksinimler

Bir tarayıcı yeter. Listeye katkı yapmak için bir GitHub hesabı gerekir.

## Kurulum

Bu bir liste reposu: kurulacak bir program yok, README de kurulum anlatmıyor. Listeyi GitHub'da README olarak açıp okursun.

## İlk çalıştırma

Listeyi kullanmak: README şirketleri alfabetik gruplara ayırır (0 - 9, A - C, …). Her satır şu biçimde: şirket adı (iş ilanı bağlantısı) | şehirler | mülakat süreci. İş arıyorsan tarayıcının sayfa içi aramasıyla (Ctrl+F / Cmd+F) bir şehir ("Remote", "London") ya da yöntem ("take home", "pair") arayıp eşleşen şirketlerin ilan sayfalarına gidebilirsin. README'nin özeti: gerçek bir problemi tartışmak iyi, bilmece ve bulmaca çözdürmek kötü.

Listeye şirket eklemek (CONTRIBUTING.md'ye göre): şirket CRITERIA.md'deki ölçütlere uymalı, yani mülakatın hiçbir adımında işle ilgisiz bilgi yarışması sorusu ya da HackerRank/LeetCode gibi canlı kodlama sitesi kullanılmamalı (iş gerçekten bu bilgiyi gerektiriyorsa istisna). Şirketi alfabetik sıradaki yerine, web sitesi, şehir ve mülakat sürecinin kısa anlatımıyla ekleyip pull request aç. Satır biçimi:

```
- [Company or team name within company](https://jobspage) | locations | description of interview process
```

Şehirler `/`, `;` ya da `&` ile ayrılır, örneğin `San Francisco, CA; Tokyo, Japan`.

Listeden şirket çıkarmak: yakın zamanda o şirketle mülakata girdiysen ve deneyimin anlatılandan farklıysa, şirketin ölçütlere neden uymadığını açıklayan bir pull request aç; şirketi ekleyen kişiye cevap verme fırsatı tanınır (README ve CONTRIBUTING.md).

## Bağlantılar

- Repo ve liste: https://github.com/poteto/hiring-without-whiteboards
- Mülakat önerileri: https://github.com/poteto/hiring-without-whiteboards/blob/main/RECOMMENDATIONS.md
- Ölçütler: https://github.com/poteto/hiring-without-whiteboards/blob/main/CRITERIA.md · Katkı rehberi: https://github.com/poteto/hiring-without-whiteboards/blob/main/CONTRIBUTING.md
- Issues: https://github.com/poteto/hiring-without-whiteboards/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-3 bölümü](../bolumler/2026-W51-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=8n7nA_wZIxs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
