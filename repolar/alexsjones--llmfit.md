---
repo: AlexsJones/llmfit
url: https://github.com/AlexsJones/llmfit
lisans: MIT
surum: v1.1.26 (2026-12-14)
readme_tarihi: 2026-12-15
dogrulama: denenmedi
bolum: trend-short/t2026-12-16-6
ozet: Bilgisayarının işlemcisine, RAM'ine, ekran kartına ve VRAM'ine bakıp hangi açık kaynak dil modellerini rahat çalıştırabileceğini sıralayan komut satırı ve TUI aracı.
---

# llmfit — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

llmfit, README'ye göre bilgisayarının CPU, sistem RAM'i, GPU'ları, VRAM'i ve hızlandırıcı ayarlarını inceler ve yaygın quantization seçenekleriyle hangi açık kaynak dil modellerini rahat çalıştırabileceğini önerir. Terminalde açılan etkileşimli arayüz (TUI) her modeli uyum, hız, kalite ve context'e göre puanlar. Bir modeli indirip sunarak kendi makinende gerçek token/saniye hızını ölçebilir, sonucu projeye geri gönderebilirsin. Cluster kipiyle bir Kubernetes ya da Ray cluster'ında hangi modelin hangi GPU'lara sığacağını önceden planlar (hiçbir şey başlatmaz). Web arayüzü ve HTTP API sunucusu da var. Lisansı MIT.

## Gereksinimler

- Windows, macOS ya da Linux. Hazır dosyalar her üçü için GitHub sürüm sayfasında.
- Kurulum yoluna göre: WinGet ya da Scoop (Windows), Homebrew ya da MacPorts (macOS/Linux), uv ya da pip (Python), Docker ya da Podman (container), kaynaktan derlemek için Rust ve cargo.

## Kurulum

Windows (WinGet):

```sh
winget install --exact --id AlexsJones.llmfit
```

Windows (Scoop):

```sh
scoop install llmfit
```

macOS / Linux (Homebrew; README'nin önerdiği hazır dosya):

```sh
brew install AlexsJones/llmfit/llmfit
```

MacPorts:

```sh
port install llmfit
```

Hızlı kurulum (son sürümü GitHub'dan indirip `/usr/local/bin`'e, sudo yoksa `~/.local/bin`'e kurar):

```sh
curl -fsSL https://llmfit.axjns.dev/install.sh | sh
```

uv ile kurmak ya da güncellemek için:

```sh
uv tool install -U llmfit
```

Kurmadan çalıştırmak için `uvx llmfit`. Container ile:

```sh
docker run -it --rm ghcr.io/alexsjones/llmfit --tui
```

Kaynaktan derlemek için README'deki komutlar:

```sh
git clone https://github.com/AlexsJones/llmfit.git
cd llmfit
cargo build --release
# binary is at target/release/llmfit
```

## İlk çalıştırma

1. Bayraksız çalıştır: üstte algılanan donanımın, altta sıralanmış bütün modeller görünür.

```sh
llmfit          # interactive TUI: your hardware, every model, ranked
```

   TUI içinde `/` ile modelleri ada, aileye ya da quantization'a göre süz, `↑` / `↓` ile gez, `h` ile yardımı aç, `b` ile topluluk benchmark'larını gör.
2. Terminale düz çıktı ya da script için README'deki örnekler:

```sh
llmfit recommend
llmfit recommend --json
llmfit fit                    # table of all models ranked by fit
llmfit info "<model>"         # one model: fit analysis, estimate basis, verify commands
```

3. Kendi makinende hız ölçmek için çalışan bir sağlayıcıya karşı `llmfit bench`; web arayüzü ve API için `llmfit serve`.

## Sık takılınan yerler

- Donanım yanlış algılanıyorsa `llmfit doctor` hata bildirimi için bir donanım raporu üretir (README).
- Windows dosyaları README'ye göre yalnız imzalandıktan sonra yayımlanıyor; v1.1.19'dan eski sürümlerde bu güvence yok, imzalı dosya gerekiyorsa imzayı kendin doğrula.
- Cluster kipi şimdilik yalnız tam GPU'larla plan yapar: MIG, time-slicing, MPS ve bir GPU'da iki model desteklenmiyor (README).

## Bağlantılar

- Repo: https://github.com/AlexsJones/llmfit
- TUI rehberi: https://github.com/AlexsJones/llmfit/blob/main/docs/tui.md
- CLI rehberi: https://github.com/AlexsJones/llmfit/blob/main/docs/cli.md
- Cluster rehberi: https://github.com/AlexsJones/llmfit/blob/main/docs/cluster.md
- Sürümler: https://github.com/AlexsJones/llmfit/releases
- Issues: https://github.com/AlexsJones/llmfit/issues
- Lisans: MIT

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-16-6 videosu için hazırlandı: https://www.youtube.com/shorts/PvQK9o_JpVY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
