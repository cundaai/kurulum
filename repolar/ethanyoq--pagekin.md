---
repo: EthanYoQ/Pagekin
url: https://github.com/EthanYoQ/Pagekin
lisans: GPL-3.0
surum: v1.6.0 (2026-12-29)
readme_tarihi: 2026-12-29
dogrulama: denenmedi
bolum: 2026-W53-2
ozet: Uzun roman yazarken bölüm planını, karakterleri ve olay örgüsünü takip eden, kendi modelinle çalışan açık kaynak yazı uygulaması.
---

# Pagekin — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Adımlar İngilizce README (README_en.md) ile reponun docs/guide/install.en.md ve docs/guide/models.en.md belgelerinden (30 Aralık 2026'da okundu).

## Ne işe yarar

Pagekin, uzun roman yazanlar için bir masaüstü uygulaması. Yapay zekâ taslak çıkarıyor, düzeltmeleri senin metninle paragraf paragraf karşılaştırıyor; onayın olmadan metninin üzerine yazmıyor. Karakterlerin durumunu bölüm bölüm izliyor, açık kalan olay örgülerini zamanı gelince hatırlatıyor. Kitaplar kendi bilgisayarında duruyor. Eski adı "AI Novel Writer". Lisansı GPL-3.0.

## Gereksinimler

- Windows x64, macOS (Apple Silicon ya da Intel) ya da Ubuntu 24.04 Desktop x64 (önizleme).
- Bir model: DeepSeek, OpenAI, Gemini gibi bir hizmetin API anahtarı ya da bilgisayarında çalışan Ollama. Bulut modelinin ücretini sağlayıcısına ödersin.

## Kurulum

Windows (WinGet):

```powershell
winget install --id EthanYoQ.Pagekin --exact --source winget
```

macOS ve Ubuntu için kurulum dosyasını sürümler sayfasından indir:

- Apple Silicon Mac: `ai-novel-writer-mac-arm64-<version>-installer.dmg`
- Intel Mac: `ai-novel-writer-mac-x64-<version>-installer.dmg`
- Ubuntu 24.04: `ai-novel-writer-linux-x64-<version>.deb`

Mac'te DMG'yi aç, "书童" adlı uygulamayı Applications klasörüne sürükle; bu, Pagekin'in Çince adı.

## İlk çalıştırma

1. Settings bölümünde bir model ekle: sağlayıcı, model adı ve API anahtarı (`<API_ANAHTARI>`), ya da yerel Ollama adresi.
2. Yeni bir kitap aç ve sırayla ilerle: Setup → Architecture → Blueprint → Manuscript.
3. Yarım kalmış bir romanın varsa kitaplıkta "Novel breakdown & imitation" bölümünü aç, `.txt`, `.md` ya da `.epub` dosyanı "My manuscript" olarak içe aktar ve sonraki bölümden devam et.

## Sık takılınan yerler

- Windows ve Mac kurulum dosyaları geliştirici imzası taşımıyor, sistem uyarı verebilir. Önce dosyanın projenin resmî GitHub Releases sayfasından geldiğini doğrula, sonra kurulum belgesindeki adımları izle.
- Windows 11'de Smart App Control açıksa uygulama kurulmayabilir. Belge, yalnız Pagekin için bu korumayı kapatmanı önermiyor.
- Yazdıkların bilgisayarında kalıyor, ama taslak ve inceleme gibi adımlarda ilgili metin seçtiğin model hizmetine gidiyor. Tümüyle yerel kalmak için Ollama kullan.
- Anlam araması için embedding destekleyen ayrı bir model gerekiyor; yoksa arama sözcüklerle yapılır.

## Bağlantılar

- Repo: https://github.com/EthanYoQ/Pagekin
- İngilizce README: https://github.com/EthanYoQ/Pagekin/blob/master/README_en.md
- Kurulum belgesi: https://github.com/EthanYoQ/Pagekin/blob/master/docs/guide/install.en.md
- Modeller: https://github.com/EthanYoQ/Pagekin/blob/master/docs/guide/models.en.md
- Sürümler: https://github.com/EthanYoQ/Pagekin/releases/latest

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-2 bölümü](../bolumler/2026-W53-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Yn4V899kyTY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
