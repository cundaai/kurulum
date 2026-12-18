---
repo: gitleaks/gitleaks
url: https://github.com/gitleaks/gitleaks
lisans: MIT
surum: v8.30.1 (2026-03-21)
readme_tarihi: 2026-05-21
dogrulama: denenmedi
bolum: trend-short/t2026-12-18-8
ozet: Git repolarında, dosyalarda ve stdin'den gelen veride unutulmuş parola, API anahtarı ve token'ları bulan komut satırı aracı.
---

# gitleaks — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Mayıs 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Gitleaks, git repolarında, dosyalarda ve `stdin` ile verilen her şeyde parola, API anahtarı ve token gibi gizli bilgileri bulan bir araç. Üç tarama kipi var: `git` (geçmiş dahil commit'leri tarar), `dir` (klasör ya da dosya) ve `stdin`. Bulduğunu dosya, satır, commit ve yazar bilgisiyle gösterir; raporu JSON, CSV, JUnit, SARIF ya da kendi şablonunla yazabilir. Pre-commit hook olarak kurulursa gizli bilgi içeren commit'i baştan durdurur. README'nin uyarısı: Gitleaks'in özellikleri tamam, bundan sonra yalnız güvenlik yamaları çıkacak; geliştirici yeni işini Betterleaks'e taşıyor.

## Gereksinimler

- macOS'ta Homebrew, ya da Docker, ya da kaynaktan derlemek için Go. Pek çok platform için hazır ikili dosyalar sürüm sayfasında.
- Pre-commit hook için pre-commit aracı (https://pre-commit.com/#install).

## Kurulum

README'den:

```bash
# MacOS
brew install gitleaks

# Docker (DockerHub)
docker pull zricethezav/gitleaks:latest
docker run -v ${path_to_host_folder_to_scan}:/path zricethezav/gitleaks:latest [COMMAND] [OPTIONS] [SOURCE_PATH]

# Docker (ghcr.io)
docker pull ghcr.io/gitleaks/gitleaks:latest
docker run -v ${path_to_host_folder_to_scan}:/path ghcr.io/gitleaks/gitleaks:latest [COMMAND] [OPTIONS] [SOURCE_PATH]

# From Source (make sure `go` is installed)
git clone https://github.com/gitleaks/gitleaks.git
cd gitleaks
make build
```

Pre-commit hook olarak: reponun köküne `.pre-commit-config.yaml` dosyasını şu içerikle koy, sonra `pre-commit autoupdate` ve `pre-commit install` çalıştır:

```
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.24.2
    hooks:
      - id: gitleaks
```

## İlk çalıştırma

Bir git reposunun içinde, ayrıntılı çıktıyla tara (README'deki örnek komut):

```bash
gitleaks git -v
```

Raporu dosyaya yazmak için:

```bash
gitleaks git --report-path gitleaks-report.json # This will save the report in a file called gitleaks-report.json
```

Bir klasörü git geçmişi olmadan taramak için `gitleaks dir`, akan veriyi taramak için `cat some_file | gitleaks -v stdin`. Bütün seçenekler: `gitleaks [command] --help`.

## Sık takılınan yerler

- v8.19.0'dan beri eski `detect` ve `protect` komutları kullanımdan kalktı (hâlâ çalışıyor ama yardım menüsünde görünmüyor); README eski komutların karşılıkları için bir gist gösteriyor.
- Pre-commit hook'u tek seferlik atlamak için commit komutunun önüne `SKIP=gitleaks` eklenir.
- Daha önce kabul edilmiş bulguları yok saymak için eski raporu baseline olarak ver: `gitleaks git --baseline-path gitleaks-report.json --report-path findings.json`.
- Loglarda gizli bilgiyi göstermemek için `--redact` seçeneği var.

## Bağlantılar

- Repo: https://github.com/gitleaks/gitleaks
- Site: https://gitleaks.io
- Sürümler: https://github.com/gitleaks/gitleaks/releases (son sürüm v8.30.1, 21 Mart 2026)
- GitHub Action: https://github.com/gitleaks/gitleaks-action
- Issues: https://github.com/gitleaks/gitleaks/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-18-8 videosu için hazırlandı (video henüz yayında değil). Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
