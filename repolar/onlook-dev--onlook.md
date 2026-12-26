---
repo: onlook-dev/onlook
url: https://github.com/onlook-dev/onlook
lisans: Apache-2.0
surum: v2.0.2 (2026-11-19)
readme_tarihi: 2026-12-17
dogrulama: denenmedi
bolum: trend-short/t2026-12-25-10
ozet: Çalışan uygulamanı tuvalde açıp görsel olarak tasarlamanı sağlayan, kodu bağladığın agent'a yazdıran açık kaynak masaüstü uygulaması.
---

# onlook — kurulum ve ilk örnek

> **Bu belge, README'nin 17 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Onlook, tasarımcılar için masaüstünde çalışan bir geliştirme aracı. Bilgisayarındaki bir Git reposunu açar, kendi dev server'ını çalıştırır ve uygulamanı canlı olarak bir tuvalde gösterir. Ne istediğini sohbete yazarsın; bağladığın Claude Code ya da ChatGPT/Codex hesabı dosyaları düzenler. Taslakları HTML, PNG, JPEG ya da PDF olarak dışa aktarabilirsin. README kendini Figma, V0 ve Webflow gibi araçlara açık kaynak bir alternatif olarak tanıtıyor. Lisansı Apache-2.0.

## Gereksinimler

- macOS (Apple silicon ya da Intel) ya da Windows (x64); Linux için yayımlanmış sürüm yok
- Tasarımı yapacak agent için Claude Code ya da ChatGPT/Codex hesabı (Onlook kendi modelini sunmaz)
- Kaynaktan derlemek için: macOS, Xcode Command Line Tools, Git, Node.js 24 ve Bun 1.4.2 ya da üstü (SOURCE_BUILD.md)

## Kurulum

Önerilen yol, masaüstü uygulamasını https://www.onlook.com/install adresinden indirmek.

Mac'te kaynaktan derlemek için (SOURCE_BUILD.md; Onlook hesabı ya da bulut anahtarı gerekmez):

```sh
git clone https://github.com/onlook-dev/onlook.git
cd onlook
bun install --frozen-lockfile --cpu='*'
bun run build
bun dev
```

## İlk çalıştırma

README'deki örnek akış:

1. Projeler sayfasının sol üstündeki "New Draft" düğmesiyle boş bir proje aç.
2. Sağ alttaki kutuya ne tasarlanmasını istediğini yaz.
3. Agent'ın sorularını cevapla ve bitirmesini bekle.
4. Sonraki isteklerde bağlam vermek için bir çerçeve seç ya da bir öğeye çift tıklayıp yalnız onu düzenlet.
5. Paylaşmak istediğin çerçeveyi seç, agent'tan Artifact'e çevirmesini iste, sonra HTML ya da PNG olarak dışa aktar.

Var olan bir projede çalışmak için Onlook'a bilgisayarındaki Git reposunu göster.

## Sık takılınan yerler

- Resmî indirmede kullanım verisi toplama varsayılan olarak açıktır; Settings bölümünden kapatılır. Kaynaktan derlenen sürüm önce sorar.
- Kaynaktan derlerken `STUDIO_CLOUD_BUILD` ayarlanmamalı (SOURCE_BUILD.md).
- Tarayıcıda çalışan eski sürüm (v1) reponun `v1` branch'inde.

## Bağlantılar

- Repo: https://github.com/onlook-dev/onlook
- Site: https://onlook.com
- Kaynaktan derleme: https://github.com/onlook-dev/onlook/blob/main/SOURCE_BUILD.md
- Issues: https://github.com/onlook-dev/onlook/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-25-10 videosu için hazırlandı: https://www.youtube.com/shorts/Zf8pASPQHgM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
