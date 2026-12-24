---
repo: deepseek-ai/3FS
url: https://github.com/deepseek-ai/3FS
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-21
dogrulama: denenmedi
bolum: 2026-W52-2
ozet: DeepSeek'in yapay zekâ eğitimi ve çıkarımı için SSD'ler ve RDMA ağları üzerine kurduğu yüksek başarımlı dağıtık dosya sistemi.
---

# 3FS — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Fire-Flyer File System (3FS), DeepSeek'in yapay zekâ eğitimi ve çıkarımı iş yükleri için yazdığı dağıtık dosya sistemi. Binlerce SSD'nin ve yüzlerce depolama düğümünün bant genişliğini tek bir paylaşılan depolama katmanında birleştiriyor; uygulamalar verinin hangi makinede durduğunu bilmeden erişiyor. Güçlü tutarlılık için CRAQ zincir çoğaltması kullanıyor; meta veri servisleri FoundationDB gibi işlemsel bir anahtar-değer deposuna dayanıyor. Bilinen dosya arayüzü korunuyor, yeni bir depolama API'ı öğrenmek gerekmiyor. FUSE ve USRBIO arayüzleri ile FUSE bağlamadan doğrudan erişen istemciler var. README'nin notuna göre vnext dalı erasure coding desteği ve KVCache için ayrı bir istemci ekliyor. Lisansı MIT. Bu bir veri merkezi altyapısı: tek bir dizüstü bilgisayar için değil, RDMA ağlı sunucu kümeleri için tasarlanmış.

## Gereksinimler

- x86_64'te SSE4.2 ve AVX2, ARM64'te LSE'li ARMv8-A işlemci (README).
- Derleme için önerilen yol Docker: depodaki Ubuntu 24.04 derleme ortamı (`docker/Dockerfile.build-env`) clang-18, CMake, Ninja, Meson, Rust 1.100.1 ve gereken kütüphaneleri getiriyor.
- Docker dışında derlemek için Clang/LLVM 18, CMake 3.25+, Rust 1.95+ ve Dockerfile'daki sistem kütüphaneleri.
- Testli tam derleme için yaklaşık 32 GiB bellek ve 60 GiB boş disk (README).
- Gerçek kullanımda RDMA ağı, SSD'ler ve FoundationDB; bazı testler io_uring, FUSE ya da PostgreSQL ister.

## Kurulum

Derleme ortamını Docker ile hazırla:

```bash
docker build -f docker/Dockerfile.build-env -t 3fs-build-env:dev docker
docker run --rm -it -v "$PWD":/workspace -w /workspace 3fs-build-env:dev bash
```

3FS'i derle (README'nin örneği: testler açık, 8 paralel iş):

```bash
jobs=8
cmake -S . -B build \
      -DCMAKE_CXX_COMPILER=clang++-18 -DCMAKE_C_COMPILER=clang-18 \
      -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
      -DHF3FS_DEPENDENCY_BUILD_JOBS="$jobs" \
      -DHF3FS_SHUFFLE_METHOD=g++10
cmake --build build -j "$jobs"
```

Bellek yetmezse `jobs=4` yapıp iki CMake komutunu aynı `build/` klasörüyle yeniden çalıştır; testlere gerek yoksa yapılandırma komutuna `-DBUILD_TESTING=OFF` ekle. İkili dosyalar `build/bin/` altına çıkar; `cmake --install build --prefix <dir>` ile ayrı bir klasöre (örneğin `/opt/hf3fs`) kurulur.

Bileşen imajlarını Docker ile üretmek için:

```bash
docker/build-components.sh --build-dir build --tag dev
```

## İlk çalıştırma

README dağıtım için bir rehber ya da tek makinelik bir demo seçmeyi öneriyor:

- Dosya sistemi demosu (deploy/demo/fs/README.md): 3FS'i FUSE ile bağla ve iki dosya düzenini dene.
- KVCache demosu (deploy/demo/kvcache/README.md): zincir çoğaltma ve erasure coding ile değer yaz ve oku.
- Docker ve Docker Compose (docker/README.md): bileşen container'larını ve tek makinelik `docker/docker-compose.yml` demosunu çalıştır.
- systemd ile çıplak sunucu kurulumu (deploy/systemd/README.md) ve Grafana panoları.

Derlemenin çalıştığını görmek için README'deki hafif tek birim testi:

```bash
cmake --build build --target test_monitor_collector -j 8
ctest --test-dir build --output-on-failure -R test_monitor_collector
```

## Sık takılınan yerler

- `std::shuffle`'ın farklı uygulamalarıyla derlenen ikili dosyalar uyumsuz olabilir (issue 368): var olan kümede dağıtımda kullanılan `HF3FS_SHUFFLE_METHOD` değerini koru, yeni kümede `g++10` ya da `g++11` seç ve hep onu kullan.
- Container içinde derlenen ikili dosyaları doğrudan ana makinede çalıştırmak uyumlu glibc ister (Ubuntu 24.04); yoksa container içinde çalıştır ya da yerelde derle.
- Docker'ın varsayılan seccomp profili io_uring çağrılarını engelliyor; depolama testleri için özel bir profil gerekir (docker/README.md).
- Bileşen imajları FoundationDB'yi içermiyor; container kurulumunda resmî `foundationdb/foundationdb` imajını ayrı çalıştır.

## Bağlantılar

- Repo: https://github.com/deepseek-ai/3FS
- Tasarım notları ve makale: https://github.com/deepseek-ai/3FS/blob/main/docs/3fspaper.pdf
- Docker belgesi: https://github.com/deepseek-ai/3FS/blob/main/docker/README.md
- Issues: https://github.com/deepseek-ai/3FS/issues
- Video: Haftanın Popüler Repoları, 21–23 Aralık 2026 bölümü (listenin 4. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-2 bölümü](../bolumler/2026-W52-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=LA3G4YNf04A. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
