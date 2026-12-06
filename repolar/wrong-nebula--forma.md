---
repo: wrong-nebula/forma
url: https://github.com/wrong-nebula/forma
lisans: GPL-3.0
surum: v0.4.5 (2026-12-04)
readme_tarihi: 2026-12-05
dogrulama: denenmedi
bolum: trend-short/t2026-12-06-1
ozet: AI agent'lar için Rust ile yazılmış, headless Blender yerine geçen küçük bir 3B modelleme motoru; CLI, WASM ve MCP server olarak çalışır.
---

# forma — kurulum ve ilk örnek

> **Bu belge, README'nin 5 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Forma, AI agent'ların 3B model üretmesi için yazılmış, saf Rust headless bir modelleme motoru. README'ye göre headless Blender'ın mesh modelleme, boolean ve stüdyo önizleme akışının yerine tek bir küçük binary koyuyor: büyük masaüstü yığını ve kırılgan `bpy` script'leri yerine kısa, bildirimsel bir pipe dili (Forma-Pipe) kullanılıyor (`box | bevel | shell | cut` gibi). Kenar ve yüzeyler sayı indeksiyle değil `top`, `sides`, `vertical` gibi anlamlı seçicilerle seçiliyor. Boolean işlemleri varsayılan olarak katı denetimli, işlemler snapshot'larla geri alınabiliyor ve GPU gerektirmeyen yerleşik bir önizleme çizicisi var. CLI, WASM modülü ve MCP server olarak çalışıyor; glTF, STEP ve 3MF konuları repoda etiketli. Lisansı GPL-3.0.

## Gereksinimler

- Hızlı deneme için Node.js (`npx` ile WASM sürümü çalışır, kurulum gerekmez).
- Yerel binary derlemek için Git ve Rust araç zinciri (`cargo`).
- MCP ile kullanmak için MCP destekleyen bir istemci (Claude Desktop, Claude Code, Cursor vb.).
- README, GPU gerekmediğini ve statik Linux sürümlerinin az bellekle çalıştığını söylüyor.

## Kurulum

Seçenek 1, kurulum olmadan npm üzerinden (WASM, her platformda). README'deki örnek bir flanş parçası üretir ve GLB, PNG ve SVG olarak yazar:

```bash
npx -y forma-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

Seçenek 2, yerel Rust binary'si derlemek:

```bash
git clone https://github.com/wrong-nebula/forma.git
cd forma
cargo build --release
```

Ağ bağlantısı olmayan ortamlar için GitHub Releases sayfasında statik Linux binary'leri ve `forma-sandbox-linux-x86_64.zip` paketi var (README).

## İlk çalıştırma

1. Derlediğin binary ile README'deki aynı örneği çalıştır:

```bash
./target/release/forma eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

2. Çıkan `flange.png` dosyası önizleme, `flange.glb` 3B model, `flange.svg` ölçülü teknik çizim.
3. MCP istemcine eklemek için README'deki ayar:

```json
{
  "mcpServers": {
    "forma": {
      "command": "npx",
      "args": ["-y", "-p", "forma-3d", "forma-3d-mcp"]
    }
  }
}
```

4. Shell kullanabilen bir agent doğrudan komutları da çağırabilir (README'den):

```bash
forma spec                                                # ~485-token language reference
forma eval --strict --critique --out out.glb script.forma # transactional eval + 0-tok clean critique
forma inspect part.stl                                    # invariants + compiled CAD facts (planes, bores, wall thickness)
forma lint --json script.forma                            # Layer A geometric lint + contact graph
forma render --out preview.png script.forma               # 4-view studio PNG (~2.8 ms, zero GPU)
forma draw --out blueprint.svg script.forma               # dimensioned vector engineering blueprint
```

## Sık takılınan yerler

- README, binary boyutu için farklı yerlerde farklı rakamlar veriyor (GitHub açıklamasında 1.2 MB, README'de yaklaşık 1.7–1.8 MB yerel, 0.8 MB WASM); sürüme göre değişiyor.
- ChatGPT VM gibi `noexec` diske bağlanan ortamlarda `sandbox/forma.py` binary'yi `/tmp/forma` altına kopyalayıp çalıştırılabilir yapıyor (README).

## Bağlantılar

- Repo: https://github.com/wrong-nebula/forma
- Sürümler: https://github.com/wrong-nebula/forma/releases (son sürüm v0.4.5, 4 Aralık 2026)
- npm paketi: forma-3d
- Issues: https://github.com/wrong-nebula/forma/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-06-1 videosu için hazırlandı: https://www.youtube.com/shorts/QR2JzbMR9Ng. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
