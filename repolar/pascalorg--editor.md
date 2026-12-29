---
repo: pascalorg/editor
url: https://github.com/pascalorg/editor
lisans: MIT
surum: @pascal-app/cli@1.1.6 (2026-11-17)
readme_tarihi: 2026-12-13
dogrulama: denenmedi
bolum: 2026-W52
ozet: Tarayıcıda duvar, kat, çatı ve mobilyayla üç boyutlu bina modeli çizdiren, agent'a da bağlanan açık kaynak editör.
---

# Pascal Editor — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Pascal Editor, üç boyutlu bina modellerini tarayıcıda çizmeye yarar: arsa, kat, duvar, döşeme, çatı, kapı ve pencere boşlukları, oda ve mobilya. Üç boyutlu taramaları altlık olarak açıp üstüne düzenlenebilir yapı öğeleri çizebilirsin. MCP ile Claude Code, Cursor ya da Codex aynı sahneyi okuyup düzenleyebilir. Yerel kurulumda projeler kendi bilgisayarında kalır. Lisansı MIT.

## Gereksinimler

- Kurmadan denemek için tarayıcı: https://editor.pascal.app
- Yerel kurulum için Node.js (README: 22.x'te 22.23.4+, 24.x'te 24.22.1+ ya da 26.12.1+).
- Sunucuya kurmak için Docker.

## Kurulum

Repoyu indirmeden yerel editör:

```bash
npx @pascal-app/cli editor
```

`pascal` komutunu kalıcı kurmak için (agent bağlantısında gerekir):

```bash
npm install --global @pascal-app/cli
```

Kendi sunucunda tek container ile (parolayı ve adresi kendininkiyle değiştir):

```bash
docker run -d -p 3000:3000 -v pascal-data:/data \
  -e PASCAL_ADMIN_PASSWORD=<PAROLA> \
  -e PASCAL_PUBLIC_URL=https://pascal.example.com \
  ghcr.io/pascalorg/pascal-editor:latest
```

README'deki örnek parolanın yerine burada `<PAROLA>` yazıldı.

## İlk çalıştırma

1. `npx @pascal-app/cli editor` editörü ve MCP servisini arka planda başlatır; web editörü ilk komutta bir kez iner.
2. Tarayıcıda bir proje aç, duvarları çiz, kapı ve pencere ekle.
3. Claude Code'u bağlamak için:

```bash
pascal mcp setup claude
```

Codex için `pascal mcp setup codex`. Bağlantıyı `pascal mcp status` ya da `pascal doctor` ile denetle.

## Sık takılınan yerler

- Yerel servis başına aynı anda tek agent bağla; istemciler açık sahneyi paylaşır.
- Claude Code'da hem `pascal mcp setup claude` hem de plugin kullanma. Plugin'e geçersen önce `claude mcp remove --scope user pascal` çalıştır.
- Yerel projeler `~/.pascal/data/pascal.db` dosyasında; yedeklemeyi unutma.
- Barındırılan sürümde bazı işlemler (örneğin Architect çalıştırmaları) Pascal kredisi harcar.

## Bağlantılar

- Repo: https://github.com/pascalorg/editor
- Editör: https://editor.pascal.app
- Yerel kurulum belgesi: https://editor.pascal.app/docs/developers/local-editor
- MCP belgesi: https://editor.pascal.app/docs/developers/mcp
- Sunucuya kurma: https://github.com/pascalorg/editor/blob/main/SETUP.md#self-hosting

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52 bölümü](../bolumler/2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=6VXiO5Xqcy4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
