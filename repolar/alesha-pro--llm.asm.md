---
repo: alesha-pro/llm.asm
url: https://github.com/alesha-pro/llm.asm
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: trend-short/t2026-12-09-3
ozet: Linux, CUDA ve NVIDIA sürücüsü olmadan UEFI'den doğrudan RTX 30xx ekran kartında açılan, saf x86-64 Assembly ile yazılmış bir yapay zekâ işletim sistemi ve GPU çıkarım motoru.
---

# llm.asm — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

llm.asm, saf x86-64 NASM ve elle yazılmış NVIDIA Ampere SASS koduyla yazılmış bir yapay zekâ işletim sistemi ve GPU çıkarım motorudur. README'ye göre UEFI'den doğrudan bir RTX 3090'da açılır; Linux, CUDA, NVIDIA sürücüsü ve libc kullanmaz. Qwen4-35B-A3B modelini 22 GB ekran belleğinde 64K bağlamla çalıştırır ve README'deki ekran görüntüsünde saniyede yaklaşık 149 token (en yüksek 150,6) görünür. Ayrıca durağan Linux GPU ikilileri, saf Assembly CPU motoru ve küçük bir eğitim aracı da depoda. Lisansı MIT.

## Gereksinimler

- Ampere kuşağı NVIDIA ekran kartı (RTX 30xx / A serisi; README örneği RTX 3090, hedef `nvidia-ga10x`).
- Derleme makinesi: Debian/Ubuntu ve README'deki paketler (gcc, clang, libc ya da CUDA toolkit gerekmez).
- Model dosyaları (GGUF); Qwen4-35B-A3B için ana GGUF ve PLE GGUF dosyası. Modeli kendin indirirsin.
- Açılış için USB bellek ya da UEFI CD-ROM olarak bağlanan bir sanal makine (q35, OVMF, VFIO GPU passthrough; RAM toplam model boyutunun en az 1,5 katı).
- Ağ konsolu için README'de listelenen Intel e1000/e1000e ya da Realtek RTL8168H ağ kartı.

## Kurulum

Açılabilir UEFI ISO'yu derle (README "Quick Start" 1. adım):

```bash
# Build host dependencies (no gcc, clang, libc, or CUDA toolkit needed)
sudo apt-get install nasm binutils dosfstools mtools xorriso python3

git clone https://github.com/alesha-pro/llm.asm.git && cd llm.asm

# Qwen4-35B-A3B (primary GGUF + 11 GiB PLE N-gram shard) -> bootable UEFI ISO:
make -C 00-engine/baremetal iso \
  GGUF=/path/to/Qwen4-35B-A3B-UD-IQ4_XS.gguf \
  PLE_GGUF=/path/to/Qwen4-35B-A3B-PLE.gguf \
  TARGET=nvidia-ga10x \
  ISO_OUT=llm-asm-qwen4.iso
```

Tek GGUF'lu modeller için (örnek Qwen3.5-35B-A3B):

```bash
make -C 00-engine iso MODEL=/path/to/Qwen3.5-35B-A3B-Q4_K_M.gguf TARGET=nvidia-ga10x OUT=llm-asm-35b.iso
```

## İlk çalıştırma

Oluşan ISO'yu USB belleğe yaz ya da sanal makineye UEFI CD-ROM olarak bağla ve makineyi ondan başlat. README'ye göre desteklenen ağ kartlarında `:8080` portu DHCPv4 ile açılır (yedek adres `192.168.1.250/24`); korumalı yollar açılışta üretilen bearer token ister.

Linux üzerinde durağan GPU ikilileriyle denemek istersen (README 2. adım):

```bash
cd 00-engine
make                   # Builds asm-llm-gpu, qwen35, multi-arch, asm-llm-server, llm-asm, asm-llm-gpu-os, BOOTX64.EFI
make verify-static     # Verifies 0 dynamic libs, 0 libc, non-executable RW stack
make test-cpu          # Runs HTTP server, CLI, and scheduler CPU test suites

./bin/llm-asm serve /path/to/model.gguf -- --port 8080
```

## Sık takılınan yerler

- Realtek RTL8168H ağ kartında bir PHY sınırlaması var; ayrıntısı `00-engine/README.md` içinde.
- Sanal makinede RAM toplam GGUF/PLE boyutunun en az 1,5 katı olmalı.

## Bağlantılar

- Repo: https://github.com/alesha-pro/llm.asm
- Motor belgesi: https://github.com/alesha-pro/llm.asm/tree/main/00-engine
- Issues: https://github.com/alesha-pro/llm.asm/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-09-3 videosu için hazırlandı: https://www.youtube.com/shorts/wEmOzgN7HeY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
