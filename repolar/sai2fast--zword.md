---
repo: sai2fast/zword
url: https://github.com/sai2fast/zword
lisans: Apache-2.0
surum: v0.2.1 (2026-12-10)
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: trend-short/t2026-12-13-3
ozet: Çalıştırılabilir dosyaları, kütüphaneleri ve firmware'i okuyup makine kodunu tipli C koduna çeviren, agent'lar için MCP server'ı olan tersine mühendislik motoru.
---

# Zword — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Zword çalıştırılabilir dosyaları, kütüphaneleri, firmware'i ve uygulama paketlerini okur; fonksiyonlarını bulur, referansları izler ve makine kodunu temiz, tipli C koduna çevirir (decompile). İki dosya hâlinde gelir: terminal ve script'ler için `zword`, birden çok agent'ın aynı anda kullanabildiği MCP server'ı `zword-mcp`. README'ye göre her cevap, neyin dosyadan doğrudan okunduğunu ve neyin çıkarıldığını söyler; her fonksiyon tam ya da kısmi diye işaretlenir. Lisansı Apache-2.0.

## Gereksinimler

- Linux, Windows ya da macOS; x86-64 veya ARM64. Hazır paketin çalışması için ek bir runtime gerekmez.
- Kaynaktan derlemek için Rust 1.98 ya da üstü; Windows'ta Visual Studio C++ Build Tools veya MinGW-w64.
- Agent ile kullanmak için Claude Code, Claude Desktop, Cursor ya da Pi (setup komutu bunlara ekler) veya başka bir MCP istemcisi.

## Kurulum

Hazır paket: işletim sistemine uygun arşivi [install belgesindeki](https://github.com/sai2fast/zword/blob/main/docs/install.md#prebuilt-binaries) yönergeyle seç ve doğrula, aç, klasörü `PATH`'e ekle. Sonra:

```sh
zword-mcp setup          # adds Zword to Claude Code, Claude Desktop, Cursor and Pi
```

Kaynaktan derleme:

```sh
cargo install --locked --path . --bin zword --bin zword-mcp
zword-mcp setup
```

## İlk çalıştırma

Agent'ına README'deki örnek soruyu sor: *"What does the function that calls `CreateFileW` in app.exe do?"*

Elindeki sürümü görmek için `zword --version`. Ne olduğunu bilmediğin bir dosyayla başlamak için reponun quickstart belgesindeki "Start with an unfamiliar file" bölümüne bak.

## Sık takılınan yerler

- Güncelleme: hazır pakette klasörü yeni arşivle değiştir; kaynaktan kurduysan `git pull` ve aynı `cargo install` komutu. Kayıtlı veriler korunur (README, "Upgrading from an earlier release").

## Bağlantılar

- Repo: https://github.com/sai2fast/zword
- Site: https://zword.to/
- Kurulum belgesi: https://github.com/sai2fast/zword/blob/main/docs/install.md
- Sürümler: https://github.com/sai2fast/zword/releases (son sürüm v0.2.1, 10 Aralık 2026)
- Issues: https://github.com/sai2fast/zword/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-13-3 videosu için hazırlandı: https://www.youtube.com/shorts/YUF77p2CCwU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
