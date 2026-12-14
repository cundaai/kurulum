---
repo: NVlabs/nanolize
url: https://github.com/NVlabs/nanolize
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: trend-short/t2026-12-13-2
ozet: Bir repoyu, seçtiğin davranışları koruyarak sıfırdan daha küçük bir hâline yeniden yazdıran, Claude Code, Codex ve Gemini için plugin ve MCP server.
---

# nanolize — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

nanolize, bir repoyu sıfırdan yeniden yazıp "nano" bir hâline getirir: README'ye göre token sayısı yarıya iner, seçtiğin davranışlar korunur. Gerekçesi şu: kod büyüdükçe coding agent'lar her okuma, düzenleme ve çalıştırmada daha çok token harcar. Yeniden yazımı zaten kullandığın coding agent yapar; nanolize ona plugin ya da MCP server olarak bağlanır. README'deki örneklerde 23 repo yeniden yazılmış ve donmuş davranış denetimlerinin hepsinden (1.318/1.318) geçmiş. Lisansı Apache-2.0.

## Gereksinimler

- Python 3.11 ya da üstü ve Git.
- Oturum açılmış bir coding agent: Claude Code, Codex ya da Gemini (Antigravity CLI); başka MCP istemcileri `nanolize serve` ile.
- Claude Code ve Gemini runner'ları için `bwrap` (bubblewrap).
- Temiz bir Git checkout.

## Kurulum

1. Runtime'ı kur ve `nanolize`'ı agent'ının başladığı `PATH`'e koy:

```bash
uv tool install --python 3.12 git+https://github.com/NVlabs/nanolize.git
nanolize --version
```

`uv` yoksa:

```bash
# With pipx
pipx install git+https://github.com/NVlabs/nanolize.git

# Or with standard venv
python3 -m venv ~/.local/share/nanolize/venv
~/.local/share/nanolize/venv/bin/pip install git+https://github.com/NVlabs/nanolize.git
mkdir -p ~/.local/bin && ln -sf ~/.local/share/nanolize/venv/bin/nanolize ~/.local/bin/nanolize
```

2. Plugin'i agent'ına ekle (ya da başka bir MCP istemcisinde MCP server'ı doğrudan `nanolize serve` ile başlat):

```bash
# Claude Code
claude plugin marketplace add https://github.com/NVlabs/nanolize.git
claude plugin install nanolize@nanolize

# Codex
codex plugin marketplace add https://github.com/NVlabs/nanolize.git
codex plugin add nanolize@nanolize

# Gemini (Antigravity CLI)
agy plugin install https://github.com/NVlabs/nanolize.git
```

## İlk çalıştırma

Temiz bir Git checkout'un yanında agent'la konuşma başlat ve nanolize'ı çağır:

```text
/nanolize:nanolize path/to/repo        # Claude Code
$nanolize path/to/repo                 # Codex
/nanolize path/to/repo                 # Gemini (Antigravity CLI)
```

Yerel bir sayfa açılır; korunacak yetenekleri seçip **Submit**'e basarsın. Etkileşimsiz, baştan sona çalışması için komutun sonuna `scope=all unattended=on` ekle.

## Sık takılınan yerler

- Çalıştırmalar senin checkout'una ya da branch'ine dokunmaz: bütün iş ayrı branch'lerde `nanolize-runs/<repository>/` altında kalır; istemedikçe merge ya da yükleme yapılmaz (README).
- Arkada kalan süreçleri kapatmak için `nanolize stop` (README).

## Bağlantılar

- Repo: https://github.com/NVlabs/nanolize
- Proje sayfası: https://nvlabs.github.io/nanolize/
- Yeniden yazılmış örnek repolar: https://github.com/nanolize
- Issues: https://github.com/NVlabs/nanolize/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-13-2 videosu için hazırlandı: https://www.youtube.com/shorts/M1r5-2x9-2o. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
