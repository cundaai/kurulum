---
repo: maboloshi/github-chinese
url: https://github.com/maboloshi/github-chinese
lisans: GPL-3.0
surum: sürüm etiketi yok
readme_tarihi: 2026-11-13
dogrulama: denenmedi
bolum: trend-short/t2026-12-18-5
ozet: GitHub'ın web arayüzünü (menüler, başlıklar, düğmeler, tarihler) Çinceye çeviren, Tampermonkey gibi bir script yöneticisiyle çalışan kullanıcı script'i.
---

# github-chinese — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README Çince yazılmış; aşağıdaki adımlar README'nin "安装指南" (kurulum kılavuzu) bölümünün Türkçe anlatımıdır.

## Ne işe yarar

GitHub Chinese, GitHub'ın web arayüzünü Çinceye çeviren bir kullanıcı script'i (userscript). README'deki özellik listesine göre menüleri, başlıkları ve düğmeleri çevirir, düzenli ifadelerle eşleştirme yapar, repo açıklamalarını makineyle çevirmeyi destekler ve tarih ifadelerini yerelleştirir; sözlüğü sürekli güncellenir. 52cik/github-hans projesinden türemiş. Arayüzü Basitleştirilmiş ve Geleneksel Çinceye çevirir; Türkçe ya da başka bir dil desteği yok.

## Gereksinimler

- Bir kullanıcı script yöneticisi. README'nin tablosu: Chrome / Chromium tabanlı tarayıcılarda Tampermonkey ya da Violentmonkey; Safari'de Tampermonkey, Macaque ya da Stay; Firefox'ta Tampermonkey ya da Violentmonkey; Android'de Via tarayıcısının kendi yöneticisi. README VS Code'un tümleşik tarayıcısını da sayıyor.
- README'nin önerisi Tampermonkey.

## Kurulum

README'de çalıştırılacak bir komut yok; kurulum tarayıcıda yapılır:

1. Script yöneticisini kur (önerilen: Tampermonkey, http://tampermonkey.net/).
2. Chrome / Chromium tabanlı tarayıcılarda "Uzantılar" sayfasında **Geliştirici modu**nu aç ve script yöneticisi uzantısında **kullanıcı script'lerinin çalışmasına izin ver** seçeneğini aç (README Tampermonkey'in kendi SSS sayfasını gösteriyor: https://www.tampermonkey.net/faq.php#Q209).
3. Bir kurulum kaynağı seç ve aç; script yöneticisi kurulum penceresini gösterir:
   - GitHub kaynağı (geliştirme sürümü): https://github.com/maboloshi/github-chinese/raw/gh-pages/main.user.js
   - Nanjing Üniversitesi aynası (geliştirme sürümü): https://mirror.nju.edu.cn/github-chinese/main(nju.edu).user.js
   - GreasyFork kaynağı (kararlı sürüm): https://greasyfork.org/scripts/435208

README ayrıca bir VS Code eklenti pazarı sürümünden söz ediyor; ayrıntısı README'nin "VS Code 市场扩展" bölümünde.

## İlk çalıştırma

GitHub sayfasını yenile; README'ye göre script hemen devreye girer. Gerekirse tarayıcıyı yeniden başlat.

## Sık takılınan yerler

- Chrome'un Manifest V3'e geçişinden sonra çıkan kullanım sorunları için README bu issue'yu gösteriyor: https://github.com/maboloshi/github-chinese/issues/234 (çözüm çoğunlukla 2. adımdaki iki ayardır).
- README'nin uyarısı: proje GitCode'da hiç yayımlanmadı; orada görürsen resmî değildir.

## Bağlantılar

- Repo: https://github.com/maboloshi/github-chinese
- Site: https://maboloshi.github.io/github-chinese/
- GreasyFork sayfası: https://greasyfork.org/scripts/435208
- Issues: https://github.com/maboloshi/github-chinese/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-18-5 videosu için hazırlandı: https://www.youtube.com/shorts/rj8hBwZyoho. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
