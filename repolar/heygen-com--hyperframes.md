---
repo: heygen-com/hyperframes
url: https://github.com/heygen-com/hyperframes
lisans: Apache-2.0
surum: v0.10.42 (2026-12-13)
readme_tarihi: 2026-12-11
dogrulama: denenmedi
bolum: trend-short/t2026-12-14-5
ozet: HTML, CSS, JavaScript ve medyayla yazılan sahneleri MP4 videoya çeviren, kendi çekimini düzenleyen ve coding agent'larla video ürettiren HeyGen'in açık kaynak video editörü.
---

# HyperFrames — kurulum ve ilk örnek

> **Bu belge, README'nin 11 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

HyperFrames, HeyGen'in insanlar ve agent'lar için yapay zekâ video editörüdür. README'ye göre bir videoyu tarif edebilir, kendi çekimini getirebilir ya da beğendiğin bir videoyu yeniden yapabilirsin; sonuç kare kare değiştirebileceğin gerçek bir projedir: daha büyük başlık, daha hızlı kurgu ya da yeni altyazı istediğinde yalnız o kısım değişir. Altında HTML, CSS, JavaScript, medya ve sarılabilir (seekable) animasyonları belirlenimci MP4 videolara çeviren açık kaynak bir framework var. React gerekmez. Yerelde CLI ile, Claude Code, Codex ve Cursor gibi coding agent'lardan skill'lerle ya da barındırılan hizmetin içinde kullanılır. Lisansı Apache-2.0.

Hazır hizmet notu: README'ye göre HyperFrames Studio'nun tarayıcıda ve uygulamada ücretsiz bir planı var; yeni web hesabına bir kez belirli miktarda kredi verilir, daha güçlü modeller ve aylık kredi ücretli Pro planda. Açık kaynak framework'ü yerelde kullanmak bu plana bağlı değildir.

## Gereksinimler

- Node.js 22.19+ ve FFmpeg (CLI ile elle kullanım için).
- Agent ile kullanım için skill destekleyen bir coding agent (Claude Code, Codex, Cursor, Gemini CLI, IBM Bob…).
- İsteğe bağlı: bulutta render için `hyperframes cloud render` ya da kendi AWS Lambda hesabın.

## Kurulum

Coding agent'a skill'leri vermek (README'nin önerdiği yol):

```bash
npx skills add heygen-com/hyperframes     # pick "Core Skills" in the picker
# or, with no picker (scripts, CI):
npx hyperframes skills update
```

Claude Code ya da Codex için plugin olarak:

```bash
# Claude Code
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes

# Codex
codex plugin marketplace add heygen-com/hyperframes
codex plugin add hyperframes@hyperframes
```

Cursor, Gemini CLI ve Copilot için plugin rehberi: https://hyperframes.heygen.com/guides/plugins

Elle, CLI ile yeni bir video projesi:

```bash
npx hyperframes init my-video
cd my-video
npx hyperframes preview      # live preview in the browser
npx hyperframes render       # render to MP4
```

## İlk çalıştırma

Skill'leri kurduktan sonra agent'ına README'deki örnek isteği yaz: _Using `/hyperframes`, create a 10-second product intro with a fade-in title, a background video, and subtle background music._

CLI ile çalışıyorsan `npx hyperframes preview` tarayıcıda canlı önizlemeyi açar, `npx hyperframes render` MP4 üretir.

Videoyu incelemeye paylaşmak için önce `npx hyperframes auth login`, sonra `npx hyperframes share`. Yeni sürüm için `share --update`, web ayarları için `share --manage`. README'ye göre her çalışma alanında beş ücretsiz paylaşım projesi var.

## Sık takılınan yerler

- `skills add` skills.sh kaydından okur ve `main` dalının saatlerce gerisinde kalabilir; `npx hyperframes skills update` CLI sürümünle eşleşen sürüm etiketinden kurar (README).
- Seçici açıldığında hiçbir şey seçili gelmez; **Core Skills** grubu yeterli. `skills add --all` yayımlanan bütün skill'leri kurar.
- HyperFrames reposunun kendi kopyası içindeysen proje içi kurulum yerine `npx hyperframes skills update` ile genel kurulum yap; yoksa izlenen `skills/` kaynağının üzerine yazabilir.
- Claude Code'da otomatik güncelleme: `/plugin` → **Marketplaces** → **hyperframes** → **Enable auto-update**; sonra `/hyperframes:hyperframes`.

## Bağlantılar

- Repo: https://github.com/heygen-com/hyperframes
- Site: https://hyperframes.studio
- Belgeler ve plugin rehberi: https://hyperframes.heygen.com/guides/plugins
- AWS Lambda ile render: https://hyperframes.heygen.com/deploy/aws-lambda
- Sürümler: https://github.com/heygen-com/hyperframes/releases (son sürüm v0.10.42, 13 Aralık 2026)
- Issues: https://github.com/heygen-com/hyperframes/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-14-5 videosu için hazırlandı: https://www.youtube.com/shorts/bP6H7isHUS4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
