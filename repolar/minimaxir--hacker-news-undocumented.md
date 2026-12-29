---
repo: minimaxir/hacker-news-undocumented
url: https://github.com/minimaxir/hacker-news-undocumented
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-23
dogrulama: denenmedi
bolum: trend-short/t2026-12-28-5
ozet: Hacker News'in resmî kurallarında yazmayan özelliklerini ve davranışlarını toplayan liste.
---

# hacker-news-undocumented — kurulum ve ilk örnek

> **Bu belge, README'nin 23 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bu repo bir program değil, tek sayfalık bir listedir. Hacker News'in kural ve SSS sayfalarında yazmayan özelliklerini ve alışkanlıklarını anlatır: karma eşikleri, oy denetimi, düzenleme süreleri, gizli liste adresleri. Hacker News ya da Y Combinator ile bağı yok. Lisansı MIT.

## Gereksinimler

- Okumak için yalnız bir tarayıcı.
- Oy vermek, işaretlemek ya da gönderi paylaşmak için bir Hacker News hesabı.

## Kurulum

README kurulum anlatmıyor, çünkü kurulacak bir şey yok. Listeyi repo sayfasında okursun.

## İlk çalıştırma

Listeden hemen kullanabileceğin bilgiler:

- 31 karma: gönderi işaretleme (flag) ve ölü gönderiye kefil olma (vouch). 251 karma: üst çubuğun rengini değiştirme. 501 karma: yorumlara eksi oy.
- Gönderi ve yorumlar 2 saat içinde düzenlenir; silmek için ayrıca cevap gelmemiş olmalı. Verilen oy 1 saat içinde geri alınır.
- Hazır liste adresleri: [/best](https://news.ycombinator.com/best) en çok oy alan yeni bağlantılar, [/active](https://news.ycombinator.com/active) en canlı tartışmalar, [/pool](https://news.ycombinator.com/pool) ikinci şans verilen gönderiler.
- Yalnız belli puanın üstünü görmek: [over?points=100](https://news.ycombinator.com/over?points=100).
- Bir başlığın en yeni yorumlarını önce görmek için adresteki `/item?id=` yerine `/latest?id=` yaz.

## Sık takılınan yerler

- Arkadaşlardan oy istemek kurala aykırı. README, `/newest` sayfasını gönderip oradan oy istemenin de işe yaramadığını yazıyor.
- Yorum sayısı puanı geçen başlıklar sıralamada aşağı inebilir.
- Yeni hesapların adı ilk 2 hafta yeşil görünür.
- Gönderin hiç görünmüyorsa gizli pencerede bak; README engellenmiş olabileceğini ve hn@ycombinator.com adresine yazmanı öneriyor.
- Liste resmî değil; davranışlar değişebilir.

## Bağlantılar

- Repo: https://github.com/minimaxir/hacker-news-undocumented
- Resmî kurallar: https://news.ycombinator.com/newsguidelines.html
- Resmî SSS: https://news.ycombinator.com/newsfaq.html
- Arama: https://hn.algolia.com/

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-28-5 videosu için hazırlandı: https://www.youtube.com/shorts/D5HO3di1uC4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
