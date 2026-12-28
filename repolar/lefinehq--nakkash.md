---
repo: lefinehq/nakkash
url: https://github.com/lefinehq/nakkash
lisans: Apache-2.0
surum: v1.2.0 (2026-12-26)
readme_tarihi: 2026-12-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-27-2
ozet: JSON sahne dosyasından hareketli grafik videosu üreten, agent'larla kullanılmak üzere yazılmış Rust motoru.
---

# nakkash — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

nakkash, bir JSON sahne dosyasını videoya çevirir. Bir satırı değiştirip yeniden render alırsın; tarayıcı ya da zaman çizelgesi gerekmez. Sahneyi agent'a yazdırabilirsin: `nakkash check` her sorunu ve çözümünü tek satırda söyler, agent da uygular. Tanıtım filmi, başlık kartı, alt bant ve dikey sosyal medya videosu için örnek sahneler var. H.264, HEVC, ProRes ve AV1 çıktısı verir. Lisansı Apache-2.0.

## Gereksinimler

- Cargo ile kurmak için Rust 1.92 ya da üstü (`rustup update`) ve bir C derleyicisi.
- Hazır dosya yalnız macOS Apple Silicon ve Linux x86_64 için var; Releases sayfasından indirilir.
- Bir şey kurmadan denemek için README'deki Google Colab defteri.
- TypeScript ile sahne yazmak istersen Bun ya da Node 22+ (`@nakkash/sdk`).

## Kurulum

```sh
cargo install --locked nakkash
```

Linux'ta H.264 için bir kez `nakkash codecs fetch` çalıştır.

Skill'i projene eklemek için:

```sh
nakkash skill install --to claude-project   # Claude Code
nakkash skill install --to project          # Codex and other agents that read .agents/skills
```

## İlk çalıştırma

```sh
curl -LO https://raw.githubusercontent.com/lefinehq/nakkash/main/examples/launch.json
nakkash render launch.json --out launch.mp4
```

Sonra `launch.json` içinde bir sözcüğü ya da rengi değiştirip yeniden render al.

Agent ile (README örneği):

```text
Use the nakkash skill to make a 6-second title that says "Launch Week" on a dark background. Check the scene, fix what the check reports, then render it to launch.mp4.
```

Kısa bir tariften bütün film için `nakkash-film` skill'i:

```sh
npx skills add lefinehq/nakkash --skill nakkash nakkash-film
```

## Sık takılınan yerler

- Kaynaktan ilk derleme bütün projeyi bir kez derler.
- After Effects, Premiere, Final Cut ve DaVinci projeleri sahne olarak içe alınabilir, ama aktarım kısmidir; her içe aktarma neyin alınıp neyin dışarıda kaldığını yazar.
- Proje 17 Kasım 2026'ya kadar "motion" adını taşıyordu; eski yazılarda bu adla geçebilir.

## Bağlantılar

- Repo: https://github.com/lefinehq/nakkash
- Site: https://nakkash.lefine.ai
- Kurulum belgesi: https://github.com/lefinehq/nakkash/blob/main/docs/guide/install.md
- Colab defteri: https://colab.research.google.com/github/lefinehq/nakkash/blob/main/notebooks/nakkash_colab.ipynb
- Sürümler: https://github.com/lefinehq/nakkash/releases
- Issues: https://github.com/lefinehq/nakkash/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-27-2 videosu için hazırlandı: https://www.youtube.com/shorts/29JO17FFh5s. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
