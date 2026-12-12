---
repo: QwinkleTee/fastsh
url: https://github.com/QwinkleTee/fastsh
lisans: MIT
surum: v1.4.3 (2026-12-10)
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: trend-short/t2026-12-11-2
ozet: Windows'ta yapay zekâ agent'larının komutlarını her seferinde yeni shell açmadan çalıştıran tek dosyalık program.
---

# fastsh — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Windows'ta yapay zekâ agent'ları her komut için yeni bir PowerShell ya da Git Bash açar; bu bekleme her komutta tekrarlanır. Fastsh hep açık kalan tek bir programdır: agent komutlarını MCP ile ona yollar, yaygın geliştirici komutları (rg, fd, awk, jq, sed…) programın içinde çalışır ve komut bitince agent'a hemen haber verilir. Ne kadar zaman kazandırdığını yerel bir panelde gösterir. Lisansı MIT.

## Gereksinimler

- Windows 10 ya da 11; Intel/AMD (`x86_64`) ya da ARM (`arm64`) işlemci.
- Desteklenen bir agent. README 22 tane sayıyor: Claude Code, Claude Desktop, Cursor, Codex CLI, Antigravity, Windsurf, OpenCode, Copilot CLI ve başkaları.
- Kaynaktan derlemek istersen Rust (`cargo`).

## Kurulum

GitHub Releases sayfasından `fastsh-windows-x86_64.exe` (ARM bilgisayarda `fastsh-windows-arm64.exe`) ve `SHA256SUMS.txt` dosyasını indir. İndirdiğin klasörde PowerShell aç; ilk komutun çıktısını `SHA256SUMS.txt` ile karşılaştır. İkinci komut yalnız ne yapılacağını gösterir, üçüncüsü kurar:

```powershell
Get-FileHash .\fastsh-windows-x86_64.exe -Algorithm SHA256
.\fastsh-windows-x86_64.exe install --dry-run
.\fastsh-windows-x86_64.exe install --with-rules
```

`--with-rules` agent'larına kullanım kuralları ve hook'lar da yazar; hook istemezsen `--no-hooks`, yalnız belli agent'lar için `--only <id,...>` ekle.

## İlk çalıştırma

Agent'ını yeniden başlat (ya da MCP sunucularını yeniden yükle), sonra kendi bilgisayarında ölç:

```powershell
fastsh doctor
```

Kazanılan zamanı gösteren yerel paneli açmak için:

```powershell
fastsh ui
```

## Sık takılınan yerler

- Hazır dosya imzalı değil; SmartScreen bir kez uyarabilir. README, `SHA256SUMS.txt` ile doğrulamayı ya da kaynaktan derlemeyi öneriyor:

```powershell
cargo test --locked
cargo build --release --locked
.\target\release\fastsh.exe doctor
```

- `shell parse error` görürsen o komut için normal shell'e dön. Hook'ları geçici atlamak için `FASTSH_DISABLE_HOOK=1`.
- `--root` yalnız fastsh'in kendi komutlarını bir klasörle sınırlar, sandbox değildir: güvenmediğin kod için sanal makine, container ya da Windows Sandbox kullan.
- Güncelleme kendiliğinden olmaz: `fastsh update`. Kaldırmak için: `fastsh uninstall`.

## Bağlantılar

- Repo: https://github.com/QwinkleTee/fastsh
- İndirme: https://github.com/QwinkleTee/fastsh/releases
- Elle kurulum: https://github.com/QwinkleTee/fastsh/blob/main/docs/AGENT_SETUP.md
- Ölçümler: https://github.com/QwinkleTee/fastsh/blob/main/BENCHMARKS.md
- Issues: https://github.com/QwinkleTee/fastsh/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-11-2 videosu için hazırlandı: https://www.youtube.com/shorts/gDKCDlbPpIs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
