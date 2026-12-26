---
repo: stencil-hq/tern
url: https://github.com/stencil-hq/tern
lisans: MIT
surum: v1.0.4 (2026-12-24)
readme_tarihi: 2026-12-20
dogrulama: denenmedi
bolum: trend-short/t2026-12-25-1
ozet: Oturumları pencereden bağımsız yaşatan, telefondan ve tarayıcıdan da bağlanılabilen, Rust ile yazılmış terminal.
---

# tern — kurulum ve ilk örnek

> **Bu belge, README'nin 20 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Tern, panelleri pencerede değil kullanıcıya özel bir oturum daemon'ında çalıştıran bir terminal. README'ye göre pencereyi kapatsan, Tern'den çıksan ya da bilgisayarı yeniden başlatsan da her panel kendi klasöründe, kayıtlı ekranı ve scrollback'iyle geri gelir. macOS, Windows ve Linux pencereleri, iPhone, iPad ve Android uygulamaları ve bir tarayıcı sekmesi aynı oturuma bağlanabilir. Shell entegrasyonu açıkken `git`, `cargo`, `docker`, `kubectl` gibi komutların çıktısı tablo ve ağaç olarak gösterilir; ham çıktı bir tık uzaktadır. Arayüz web view ya da Chromium kullanmaz. Lisansı MIT.

## Gereksinimler

- macOS: Apple silicon ya da Intel
- Windows: x86-64 ya da ARM64
- Linux: x86-64 ya da ARM64; Wayland ve X11
- iPhone, iPad, Android: bilgisayarındaki oturumları kullanan uygulamalar
- Kaynaktan derlemek için rustup ve just

## Kurulum

macOS ve Linux:

```sh
curl -fsSL https://stencil.so/tern.sh | sh
```

Windows (PowerShell):

```powershell
irm https://stencil.so/tern.ps1 | iex
```

README'ye göre kurulum script'leri her indirmeyi sürümün imzalı manifest'iyle karşılaştırır; Tern sonra kendini güncel tutar. Telefonlar dahil bütün platformların dosyaları https://build.stencil.so/tern adresinde.

Kaynaktan derleyip çalıştırmak için (repo klasöründe):

```sh
just tern     # build and run Tern (release) with one tab in the current directory
```

## İlk çalıştırma

README ilk açılışı adım adım anlatmıyor, Getting Started sayfasına yönlendiriyor (bağlantısı aşağıda). README'de geçen komutlar:

- `tern web serve`: tarayıcı istemcisini sunar.
- `tern remote setup user@host`: Tern'i kendi ssh bağlantınla bir sunucuya kurar (`sudo` kullanmaz).
- `tern remote serve`: oturumların kalıcılığını sunucu için sağlar.
- `tern split`, `tern run`, `tern capture`: oturumu script'ten yönetir.

Örnek bir plugin kurmak için:

```sh
tern plugin install github.com/stencil-hq/tern/sdk/plugins/examples/jsonx
```

## Sık takılınan yerler

- Uzak bağlantılar, doğrudan yol bulunana kadar Stencil'in relay'i üzerinden geçer (README).
- Linux'ta kaynaktan derlemek için Vulkan, Wayland ve xkbcommon kütüphaneleri gerekir; tam ortam `tools/linux/Dockerfile` içinde listelenir.

## Bağlantılar

- Repo: https://github.com/stencil-hq/tern
- Site: https://stencil.so/tern
- Başlangıç: https://docs.stencil.so/tern/guide/getting-started.html
- Belgeler: https://docs.stencil.so/tern/
- Issues: https://github.com/stencil-hq/tern/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-25-1 videosu için hazırlandı: https://www.youtube.com/shorts/UGtLsYJmknA. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
