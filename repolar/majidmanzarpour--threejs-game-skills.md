---
repo: majidmanzarpour/threejs-game-skills
url: https://github.com/majidmanzarpour/threejs-game-skills
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: 2026-W50-3
ozet: Coding agent'ına tarayıcıda oynanan üç boyutlu oyun yapmayı öğreten on skill'lik paket.
---

# Three.js Game Skills — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Three.js Game Skills, coding agent'ına tarayıcıda çalışan üç boyutlu oyun yapmayı öğreten on skill'lik bir pakettir. Sen oyunu tarif edersin; `threejs-game-director` skill'i oynanış, grafik, efekt, arayüz, ses ve test işlerini öbür skill'lere dağıtır. Hazır bir Vite, TypeScript ve Three.js iskeleti ile Playwright test şablonları getirir; agent yaptığı oyunu kendisi dener. Claude Code, Codex ve Antigravity ile çalışır. Lisansı MIT.

## Gereksinimler

- Claude Code, Codex ya da Antigravity.
- Node.js (`npx`).
- Ücretli API anahtarı zorunlu değil. İsteğe bağlı olarak 3B model (Tripo), görsel (Gemini) ve ses (ElevenLabs) üretimi için anahtar verilebilir.

## Kurulum

Claude Code için:

```bash
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a claude-code -g -y
```

Codex için:

```bash
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a codex -g -y
```

Antigravity için:

```bash
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a antigravity -g -y
```

## İlk çalıştırma

Boş bir klasörde agent'ını aç ve README'deki gibi bir istek yaz:

```text
Use threejs-game-director to create a AAA-inspired hover racing game from scratch.
Make it playable, add premium track visuals, vehicle feel, HUD, SFX hooks, desktop and
mobile controls, and run the full verification pass before reporting done.
```

Claude Code'da `/threejs-game-director` diye de çağırabilirsin; Codex'te `$threejs-game-director`.

## Sık takılınan yerler

- Kullandığın `skills` komutu agent'ını tanımıyorsa repoyu klonlayıp `./install.sh --claude`, `./install.sh --codex` ya da `./install.sh --antigravity` çalıştır. Aynı adlı skill varsa atlar; üzerine yazmak için `--force`.
- API anahtarlarını oyunun tarayıcıda çalışan koduna koyma ve commit etme (README'nin uyarısı). Anahtarlar `TRIPO_API_KEY`, `GEMINI_API_KEY` ve `ELEVENLABS_API_KEY` ortam değişkenlerinden okunur.

## Bağlantılar

- Repo: https://github.com/majidmanzarpour/threejs-game-skills
- Issues: https://github.com/majidmanzarpour/threejs-game-skills/issues
- Video: Haftanın Popüler Repoları, 9–11 Aralık 2026 Cuma bölümü (listenin 9. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-3 bölümü](../bolumler/2026-W50-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=m2JY2KerDI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
