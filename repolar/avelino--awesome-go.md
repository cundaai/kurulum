---
repo: avelino/awesome-go
url: https://github.com/avelino/awesome-go
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: 2026-W49
ozet: Go dili için seçilmiş framework, kütüphane, araç ve öğrenme kaynaklarını kategorilere ayıran topluluk listesi; kurulacak bir yazılım değil.
---

# awesome-go — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Katkı kuralları reponun CONTRIBUTING.md belgesinden (7 Aralık 2026'da okundu).

## Ne işe yarar

Awesome Go, Go dili için seçilmiş framework, kütüphane ve yazılımların bir listesi (awesome-python'dan esinlenmiş). Liste README.md dosyasının kendisi: Actor Model, Artificial Intelligence, Authentication and Authorization, Bot Building, Command Line, Configuration, veritabanı araçları ve daha birçok kategoride her satır bir projeye bağlantı ve kısa bir açıklama. Sonda Go Tools, Software Packages, kitaplar, konferanslar, buluşmalar, stil rehberleri ve öğrenme siteleri gibi kaynak bölümleri var. Liste https://awesome-go.com adresinde site olarak da yayınlanıyor. Lisansı MIT.

## Gereksinimler

Kurulacak bir yazılım yok, dolayısıyla gereksinim de yok: listeyi okumak için tarayıcı yeter. Listeye proje eklemek ya da çıkarmak için bir GitHub hesabı ve pull request açabilmek gerekir. Eklenecek projenin CONTRIBUTING.md'deki kalite koşullarını sağlaması beklenir (aşağıda).

## Kurulum

Bu bir "awesome" liste reposu: README kurulum anlatmıyor, çünkü kurulacak bir program yok. Listeyi kullanmak için:

- GitHub'da README'yi aç (https://github.com/avelino/awesome-go#contents) ya da siteyi kullan (https://awesome-go.com).
- README'nin başındaki **Contents** bölümünden kategoriye atla; her bölümün sonundaki "back to top" bağlantısı içindekilere döner.
- Beğendiğin projeye kendi bağlantısından git ve kurulumu o projenin README'sinden yap. Listedeki projelerin kurulumu ve lisansı her projenin kendisine aittir.

Listedeki her satırın biçimi (CONTRIBUTING.md'deki doğru örnek):

```md
- [project-name](https://github.com/org/project) - Short, clear description.
```

## İlk çalıştırma

Çalıştırılacak bir şey yok; "ilk kullanım" listeye katkıdır. CONTRIBUTING.md'ye göre listeye eklemek, çıkarmak ya da değiştirmek için README.md'ye pull request açılır:

1. Bir PR yalnız **tek bir maddeyi** ekler, çıkarır ya da değiştirir.
2. Madde doğru kategoride ve kategorinin içinde **alfabetik sırada** olur; bağlantı metni projenin tam adıdır.
3. Açıklama kısa, reklamsız ve nokta ile biter.
4. Projenin en az 5 aylık geçmişi, açık kaynak lisansı, kökte `go.mod` dosyası ve `vX.Y.Z` biçiminde en az bir SemVer sürümü olur; İngilizce README ve public API'lerde pkg.go.dev belge yorumları bulunur.
5. Test edilebilir projelerde kapsam veri dışı paketlerde en az %80, veriyle ilgili paketlerde en az %90 olmalı.
6. PR gövdesine proje bağlantısı, pkg.go.dev sayfası ve kapsam raporu eklenir. CONTRIBUTING.md'deki örnek:

```md
Forge link: https://github.com/org/project
pkg.go.dev: https://pkg.go.dev/github.com/org/project
Coverage: https://app.codecov.io/gh/org/project
```

PR açılınca bu kuralların çoğu (go.mod, SemVer sürümü, tek madde, alfabetik sıra, nokta, tekrar eden bağlantı, kategoride en az 3 madde) otomatik denetlenir. CONTRIBUTING.md göndermeden önce `go vet ./...` ve staticcheck çalıştırmayı isteğe bağlı olarak öneriyor. Bakımı bırakılmış ya da listeye uymayan bir proje görürsen satırı silen bir PR açıp hangi koşulu sağlamadığını yazabilirsin.

## Sık takılınan yerler

- Bakımcılar projede tam zamanlı çalışmıyor; PR'ların ne zaman inceleneceği belli değil (CONTRIBUTING.md).
- Eksik bilgi için etiketlenen PR'larda bakımcılar 15 gün bekler, cevap gelmezse PR kapanır (CONTRIBUTING.md).
- Listeden çıkarma değişiklikleri en az 7 gün bekledikten sonra uygulanır (CONTRIBUTING.md).
- Yeni kategori açılıyorsa her kategoride en az 3 proje kalmalı ve kategoriler alfabetik olmalı (CONTRIBUTING.md).

## Bağlantılar

- Repo ve liste: https://github.com/avelino/awesome-go
- Site: https://awesome-go.com
- Katkı kuralları: https://github.com/avelino/awesome-go/blob/main/CONTRIBUTING.md
- PR şablonu: https://github.com/avelino/awesome-go/blob/main/.github/PULL_REQUEST_TEMPLATE.md
- Issues: https://github.com/avelino/awesome-go/issues
- Topluluk sohbeti (Gophers Slack, #awesome): https://gophers.slack.com/messages/awesome
- Video: Haftanın Popüler Repoları, 30 Kasım – 6 Aralık 2026 bölümü (listenin 10. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49 bölümü](../bolumler/2026-W49.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Y82whhqAo7k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
