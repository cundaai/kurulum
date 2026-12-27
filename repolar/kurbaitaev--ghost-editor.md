---
repo: kurbaitaev/ghost-editor
url: https://github.com/kurbaitaev/ghost-editor
lisans: MIT
surum: v0.5.0 (2026-12-15)
readme_tarihi: 2026-12-21
dogrulama: denenmedi
bolum: trend-short/t2026-12-27-1
ozet: Telefonla çekilmiş ham konuşma videosunu Claude Code ya da Codex ile kurgulanmış dikey Reel'e çeviren skill.
---

# ghost-editor — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

ghost-editor, telefonla çekilmiş konuşma videosunu 1080x1920 dikey Reel'e çeviren bir skill'dir. Her cümlenin en iyi tekrarını seçer, altyazı, sahne ve ses ekler, render almadan önce onay sayfası gösterir. README'ye göre 0.5.0 sürümünde adlandırılmış 21 stil var; beğendiğin bir Reel'i örnek göstererek de kurgu isteyebilirsin. Kurgu kendi bilgisayarında yapılır. Lisansı MIT.

## Gereksinimler

- Ücretli bir Claude planıyla Claude Code (README). Codex ile de çalışır. ChatGPT ve Claude sohbet uygulamaları Mac'ine erişemediği için kurulumu yapamaz.
- Apple silicon işlemcili Mac. Windows 10/11 topluluk uyarlamasıdır ve v0.3.0'dan beri Windows'ta çalıştırılmamış; Linux ve Intel Mac denenmemiş.
- Yaklaşık 4 GB disk; kurulum ffmpeg, Node, Python, Whisper ve OpenCV'yi hazırlar.
- İsteğe bağlı: B-roll denetimi için Gemini API anahtarı (denetlenen kareler Google'a gider), animasyonlu anlatım stilinin sesi için ElevenLabs anahtarı.

## Kurulum

Mac'inde Claude Code ya da Codex'i aç ve şunu yapıştır:

```text
Install the ghost-editor skill: clone https://github.com/kurbaitaev/ghost-editor into ~/.claude/skills/ghost-editor (in Codex, also link it into ~/.codex/skills/ghost-editor) and follow its docs/INSTALL.md.
```

Agent, docs/INSTALL.md içindeki adımları izler ve eksikleri sana söyler. Bitince yeni bir oturum başlat.

Daha önce kurduysan güncelleme komutu:

```bash
git -C ~/.claude/skills/ghost-editor pull --ff-only && bash ~/.claude/skills/ghost-editor/scripts/link_skills.sh
```

## İlk çalıştırma

Yeni oturumda videonun yolunu ve istediğin stili yaz (README örneği):

```text
Edit ~/Downloads/my-video.mov into a reel in Clean OS.
```

Beğendiğin bir Reel'e benzetmek için:

```text
Make my video look like this reel: ~/Downloads/reel-i-love.mp4
```

README'ye göre 60 saniyelik bir Reel, M3 MacBook Air'de yaklaşık 15–25 dakika makine süresi alıyor.

## Sık takılınan yerler

- Eksik parça olup olmadığını görmek için (docs/INSTALL.md); her `MISS` satırı düzelten komutla biter:

```bash
bash ~/.claude/skills/ghost-editor/scripts/doctor.sh
```

- Skill görünmüyorsa Claude Code'u yeniden başlat ya da yeni oturum aç.
- Diller: README İngilizce ve Rusça denendiğini söylüyor; Türkçe için bir şey yazmıyor.
- Instagram, TikTok ve YouTube'a gönderme Zernio adlı ayrı bir hizmetle yapılır; kurgu için gerekmez.

## Bağlantılar

- Repo: https://github.com/kurbaitaev/ghost-editor
- Site: https://ghost-editor.dev
- Kurulum ayrıntıları: https://github.com/kurbaitaev/ghost-editor/blob/main/docs/INSTALL.md
- Sürümler: https://github.com/kurbaitaev/ghost-editor/releases
- Issues: https://github.com/kurbaitaev/ghost-editor/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-27-1 videosu için hazırlandı: https://www.youtube.com/shorts/ioIB2HmammU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
