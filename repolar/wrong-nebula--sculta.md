---
repo: wrong-nebula/sculta
url: https://github.com/wrong-nebula/sculta
lisans: GPL-3.0
surum: v0.4.6 (2026-12-07)
readme_tarihi: 2026-12-12
dogrulama: denenmedi
bolum: trend-short/t2026-12-14-4
ozet: AI agent'ların headless Blender yerine kullanabileceği, CLI, WASM ve MCP sunucusu olarak çalışan küçük, saf Rust 3D modelleme motoru.
---

# Sculta — kurulum ve ilk örnek

> **Bu belge, README'nin 12 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Sculta, AI agent'lar için yazılmış, ekran kartı istemeyen (headless) bir 3D çokyüzlü modelleme motorudur. README'ye göre headless Blender'ın mesh modelleme, boolean ve stüdyo önizleme akışının yerine tek bir saf Rust programı koyar. Modeller kısa, bildirimsel bir dille (Sculta-Pipe) zincirlenir: `box | bevel | shell | cut` gibi; kenar ve yüzler sayı yerine anlamlı seçicilerle (`top`, `sides`, `vertical`…) seçilir. Boolean işlemler varsayılan olarak katı (strict) kipte çalışır, işlem geri alınabilir anlık görüntüler (snapshot) ve ekran kartı gerektirmeyen dahili bir stüdyo görüntüleyici vardır. CLI, WASM ve MCP sunucusu olarak kullanılır. Lisansı GPL-3.0.

## Gereksinimler

- Kurulumsuz yol için Node.js (`npx`).
- Yerel program derlemek için Rust araç zinciri (`cargo`) ve git.
- MCP ile kullanmak için MCP destekleyen bir istemci.
- Hazır statik Linux programları ve ağ erişimi olmayan ortamlar için tek dosyalık paket GitHub Releases sayfasında.

## Kurulum

Seçenek 1, npm ile kurulumsuz (WASM, her platformda): aşağıdaki "İlk çalıştırma" komutu `npx -y sculta-3d` ile doğrudan çalışır.

Seçenek 2, yerel Rust programını derlemek:

```bash
git clone https://github.com/wrong-nebula/sculta.git
cd sculta
cargo build --release
```

MCP sunucusu (araçlar: `eval`, `inspect`, `tx`, `export`), MCP istemcinin ayar dosyasına:

```json
{
  "mcpServers": {
    "sculta": {
      "command": "npx",
      "args": ["-y", "-p", "sculta-3d", "sculta-mcp"]
    }
  }
}
```

Node projelerinde kütüphane olarak: `npm install sculta-3d`.

## İlk çalıştırma

README'nin hızlı başlangıç örneği (delikli bir flanş modeli; GLB, PNG önizleme ve SVG çizim üretir):

```bash
npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

Derlediysen aynı betik `./target/release/sculta eval --strict --out flange.glb --render flange.png --draw flange.svg` ile çalışır.

Shell erişimi olan bir agent'tan doğrudan kullanılabilecek komutlar (README):

```bash
sculta spec                                                # ~485-token language reference
sculta eval --strict --critique --out out.glb script.sculta # transactional eval + 0-tok clean critique
sculta inspect part.stl                                    # invariants + compiled CAD facts (planes, bores, wall thickness)
sculta lint --json script.sculta                            # Layer A geometric lint + contact graph
sculta render --out preview.png script.sculta               # 4-view studio PNG (~2.8 ms, zero GPU)
sculta draw --out blueprint.svg script.sculta               # dimensioned vector engineering blueprint
```

## Sık takılınan yerler

- Bir boolean sonucu aracı kaydırmaya bağlıysa katı kip işlemi `SCULTA_BOOLEAN_APPROXIMATE` ile geri alır: CLI 3 koduyla çıkar ve o işlem için çıktı yazmaz. Sonucu incelemek için `--no-strict` kullan; eval ya da lint JSON'ındaki `boolean_approximate` alanına bak. Katı kipe dönmek için kaydırılan işlemi geri al, temiz bir checkpoint'e dön ya da sahneyi sıfırla.
- ChatGPT VM gibi `noexec` bağlanmış ortamlarda Releases'teki `sculta-sandbox-linux-x86_64.zip` paketi kullanılır; içindeki `sandbox/sculta.py` programı `/tmp/sculta` altına kopyalayıp çalıştırılabilir yapar.

## Bağlantılar

- Repo: https://github.com/wrong-nebula/sculta
- Sürümler: https://github.com/wrong-nebula/sculta/releases (son sürüm v0.4.6, 7 Aralık 2026)
- Issues: https://github.com/wrong-nebula/sculta/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-14-4 videosu için hazırlandı: https://www.youtube.com/shorts/OyufYyBHBkQ. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
