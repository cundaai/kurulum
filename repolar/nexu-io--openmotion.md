---
repo: nexu-io/openmotion
url: https://github.com/nexu-io/openmotion
lisans: Apache-2.0
surum: v0.2.1 (2026-11-21)
readme_tarihi: 2026-12-28
dogrulama: denenmedi
bolum: trend-short/t2027-01-01-1
ozet: Örnek bir videoyu kendi marka renklerin ve metinlerinle yeniden kurup MP4 olarak veren açık kaynak video stüdyosu.
---

# openmotion — kurulum ve ilk örnek

> **Bu belge, README'nin 28 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenMotion'a bir referans video yüklersin ya da sosyal medya videosunun bağlantısını yapıştırırsın. Agent'ın sahneleri ve geçişleri çözer, videoyu HTML ile yeniden kurar; sen Studio'da zamanlamayı düzenleyip MP4 alırsın. README projeyi "Claude Motion ve CapCut'a açık kaynak alternatif" diye tanıtıyor. Claude Code, Codex ve WorkBuddy desteklenen agent'lar arasında. Lisansı Apache-2.0.

Başkasının videosunu örnek alırken kullanım hakkına dikkat et: README'deki önizlemeler yalnız referans videolardır.

## Gereksinimler

Hangi yolu seçtiğine göre değişir:

- **Tarayıcıda (OpenDesign Cloud)**: README'ye göre Node.js, FFmpeg ya da API anahtarı gerekmez. Bu, projenin barındırdığı hizmettir; koşullarına kendi sitesinden bak.
- **Masaüstü uygulaması**: macOS (Apple Silicon ya da Intel) veya Windows x64.
- **Agent'a skill olarak**: `npx` ve desteklenen bir agent.
- **Repoyu yerelde çalıştırmak**: Git, npm ve Node.js 26.11.1. Kendi agent'ını ve kendi API anahtarlarını kullanırsın.

## Kurulum

Agent'a skill olarak eklemek:

```sh
npx skills add nexu-io/openmotion --skill openmotion
```

Skill yalnız yönergeleri kopyalar; README'ye göre agent'ına şunu yazınca barındırılan MCP sunucusuna OAuth ile bağlanır: "Use OpenMotion to connect Cloud MCP, then help me make a video."

Repoyu yerelde çalıştırmak:

```sh
git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false clone --depth 1 --single-branch --branch main https://github.com/nexu-io/openmotion.git
cd openmotion
npm ci
npm run build:studio
npm start
```

Masaüstü uygulaması: Releases sayfasındaki `desktop-v` ile başlayan sürümlerden `.dmg` ya da `.exe` dosyası.

## İlk çalıştırma

1. Yerel kurulumda, başlangıçta terminale yazılan `studioUrl` ya da `previewUrl` adresini aç.
2. **Template library** bölümünü seç ve bir şablonu önizle.
3. **Recreate template** ya da **Open and edit** ile kendi düzenlenebilir kopyanı oluştur.
4. Metinleri ve marka öğelerini değiştir, zamanlamayı Studio'da düzenle, MP4 olarak dışa aktar.

## Sık takılınan yerler

- README, npm'de yayımlanan sürümlerin repodaki koddan geride kalabileceğini söylüyor.
- Skill'i kurmak tek başına MCP bağlantısını kurmaz; agent'a bağlanmasını ayrıca söylemen gerekir.

## Bağlantılar

- Repo: https://github.com/nexu-io/openmotion
- Site: https://open-design.ai/motion/
- Şablonlar: https://open-design.ai/templates/
- Agent bağlantı belgesi: https://github.com/nexu-io/openmotion/blob/main/docs/install.md
- Kendi sunucunda: https://github.com/nexu-io/openmotion/blob/main/deploy/README.md
- Sürümler: https://github.com/nexu-io/openmotion/releases
- Issues: https://github.com/nexu-io/openmotion/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2027-01-01-1 videosu için hazırlandı: https://www.youtube.com/shorts/Acn1lmLw1QM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
