---
repo: Bndrwe/bob
url: https://github.com/Bndrwe/bob
lisans: MIT
surum: v1.3.1 (2026-12-26)
readme_tarihi: 2026-12-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-26-4
ozet: Agent'ların kısa script'lerle 3D model, görsel ve video üretmesi için yazılmış, tek dosyalık modelleme ve render motoru.
---

# bob — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bob, yapay zekâ agent'ları için yazılmış bir 3D modelleme, ışık ve render motoru. Sen istediğini düz cümleyle anlatırsın; agent kısa bir Bob script'i yazar, Bob'un denetim çıktısını okuyup hatasını düzeltir. Çıktılar: görsel için PNG, animasyon için GIF ya da video, model için GLB, STL, OBJ, 3MF, STEP ya da USDZ. Dosyaları sonra Blender'da elle düzenleyebilirsin. Lisansı MIT.

## Gereksinimler

- 64 bit Linux, Windows ya da macOS. README'ye göre asıl kanıtlanmış dosya Linux'unki; Windows ve macOS sürümleri deneysel.
- Shell çalıştırabilen bir coding agent (Claude Code, Codex, Cursor vb.) ya da MCP destekleyen bir uygulama. Script'i kendin de yazabilirsin.

## Kurulum

README'nin önerdiği yol, şu metni coding agent'ına yapıştırmak:

```
Install Bob from github.com/bndrwe/bob by running its installer: tools/install.sh on Linux or
macOS, tools/install.ps1 in PowerShell on Windows. Then run `bob spec` to learn the language.
```

Kendin kurmak için Linux ya da macOS'ta:

```sh
curl -fsSL https://raw.githubusercontent.com/bndrwe/bob/main/tools/install.sh | sh
```

Windows'ta PowerShell ile:

```powershell
irm https://raw.githubusercontent.com/bndrwe/bob/main/tools/install.ps1 | iex
```

Kurulum script'i ayrıca `skills/bob/SKILL.md` dosyasını Claude Code skill'i olarak kaydeder ve MCP sunucusunu hazırlayıp eklenecek satırı yazar.

## İlk çalıştırma

Agent'ına düz cümleyle iste (README'den bir örnek):

> A wall bracket for a 25 mm pipe with two screw holes, as an STL I can 3D print.

Script'i kendin yazmak için README'deki `plate.pipe` örneği:

```
plate = box(4.0, 2.0, 0.4)
  | bevel(vertical, 0.3, segs=6)
  | cut(cyl(0.5, 0.6, segs=64))
  | cut(cyl(0.25, 0.6, segs=48), at=[(1.4,0.5,0),(-1.4,0.5,0),(1.4,-0.5,0),(-1.4,-0.5,0)])
  | mat("steel", metallic=1, roughness=0.3)
light("area", at=(-3,-4,5), look=(0,0,0), power=900, size=3)
camera((4.2,-5.0,3.4), (0,0,0), fov=34)
render(size=(1280,720), spp=64)
```

```sh
bob eval --json --out plate.glb --render plate.png plate.pipe
bob spec        # the language; bob spec gear for one name, bob spec all for every topic
```

## Sık takılınan yerler

- Linux dosyasını elle indirdiysen ve "Illegal instruction" hatası alıyorsan işlemcinde AVX2 yoktur; `bob-linux-x86_64-noavx` dosyasını al.
- Sistemine uygun çalışan dosya yoksa kurulum script'i Linux dosyasına döner: Windows'ta WSL, Mac'te Docker içinde.
- Ekran kartıyla render için ayrı bir program olan `bob-gpu` gerekir; AMD kartlarda deneysel.
- Hız rakamları projenin kendi 31 parçalık testinden; sınırları README'de anlatılıyor.

## Bağlantılar

- Repo: https://github.com/Bndrwe/bob
- Sürümler: https://github.com/bndrwe/bob/releases/latest
- Örnek sahneler: https://github.com/Bndrwe/bob/tree/main/examples
- MCP sunucusu: https://github.com/Bndrwe/bob/blob/main/tools/mcp/README.md
- Issues: https://github.com/Bndrwe/bob/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-26-4 videosu için hazırlandı: https://www.youtube.com/shorts/PUsDvX4aEt8. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
