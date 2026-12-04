---
repo: nats-io/nats-server
url: https://github.com/nats-io/nats-server
lisans: Apache-2.0
surum: v2.15.3 (2026-11-11)
readme_tarihi: 2025-05-02
dogrulama: denenmedi
bolum: 2026-W49-3
ozet: Servisler, cihazlar ve uygulamalar arasında hızlı ve güvenli mesajlaşma sağlayan CNCF projesi NATS'in Go ile yazılmış sunucusu.
---

# nats-server — kurulum ve ilk örnek

> **Bu belge, README'nin 2 Mayıs 2025 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

NATS, dijital sistemler, servisler ve cihazlar arasında basit, güvenli ve hızlı iletişim kuran bir mesajlaşma sistemidir; bu repo onun sunucusudur. Cloud Native Computing Foundation (CNCF) projesidir. README'ye göre 40'tan fazla dil için istemci kütüphanesi var; sunucu kendi makinende, bulutta, uçta (edge) ve hatta bir Raspberry Pi üzerinde çalışabilir. Sunucu Go ile yazılmış, lisansı Apache-2.0. Nisan 2025'te Trail of Bits tarafından bağımsız bir güvenlik denetimi yapılmış; rapor README'de bağlantılı.

## Gereksinimler

README sistem gereksinimi yazmıyor. Kurulum yolları ve desteklenen ortamlar resmî belgelerde (docs.nats.io) ve indirme sayfasında (nats.io/download) anlatılıyor. Hazır dosyalar reponun Releases sayfasında yayımlanıyor (son sürüm v2.15.3, 11 Kasım 2026).

## Kurulum

README kurulum adımı ya da komut vermiyor; yalnız resmî siteye ve belgelere yönlendiriyor. Bu yüzden bu belgede komut yazılmadı (uydurmamak için). Kurulum için:

- Resmî belgeler: https://docs.nats.io
- İndirme ve istemci kütüphaneleri: https://nats.io/download/
- Hazır sunucu dosyaları: https://github.com/nats-io/nats-server/releases

## İlk çalıştırma

README sunucuyu başlatma ya da ilk mesajı gönderme örneği de vermiyor. İlk adımlar için resmî belgelerden (https://docs.nats.io) başla; sık sorulan sorular https://docs.nats.io/reference/faq adresinde. README ayrıca NATS'i tanıtan bir video özetine bağlantı veriyor.

## Bağlantılar

- Repo: https://github.com/nats-io/nats-server
- Site: https://nats.io · Belgeler: https://docs.nats.io · SSS: https://docs.nats.io/reference/faq
- Sürümler: https://github.com/nats-io/nats-server/releases (son sürüm v2.15.3, 11 Kasım 2026)
- Katkı rehberi: https://github.com/nats-io/nats-server/blob/main/CONTRIBUTING.md
- Güvenlik denetimi raporu (Nisan 2025): https://github.com/trailofbits/publications/blob/master/reviews/2025-04-ostif-nats-securityreview.pdf
- Güvenlik açığı bildirimi: security@nats.io
- Issues: https://github.com/nats-io/nats-server/issues
- Video: Haftanın Popüler Repoları, 2–4 Aralık 2026 Cuma bölümü (listenin 10. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-3 bölümü](../bolumler/2026-W49-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=_J1YrJsOimE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
