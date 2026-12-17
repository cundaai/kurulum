---
repo: rokartur/rscode
url: https://github.com/rokartur/rscode
lisans: Apache-2.0
surum: v1.151.0.1 (2026-12-16)
readme_tarihi: 2026-12-15
dogrulama: denenmedi
bolum: trend-short/t2026-12-16-2
ozet: VS Code 1.151.0'ı aynı görünüş, kısayol, ayar ve eklenti desteğiyle Rust üzerinde yerel bir uygulama olarak yeniden kuran açık kaynak proje.
---

# rscode — kurulum ve ilk örnek

> **Bu belge, README'nin 15 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

RSCode, README'ye göre VS Code 1.151.0'ın Rust ile GPUI üzerinde yerel (native) bir uygulama olarak yeniden yazılmış hâlidir. Workbench, editör ve servisler Rust'tır; eklentiler değişmeden VS Code'un kendi extension host'unda, Bun üzerinde çalışır. Görünüş, klavye, fare, ayarlar ve eklenti API'ı aynı kalır ve parça parça VS Code'un kaynak koduyla karşılaştırılarak denetlenir. README bunun bir fork olmadığını söylüyor: repo yalnız port'u tutar, VS Code'un kendi kaynağı derleme sırasında okunur ve değiştirilmez. Eklentiler Open VSX'ten gelir; başka VS Code galerileri de mağaza olarak eklenebilir. macOS, Linux ve Windows için sürümü var. Lisansı Apache-2.0.

README'nin kendi tablosuna göre bazı parçalarda hâlâ açık eksikler var (webview, editör, terminal gibi alanlarda); güncel durum README'deki Coverage bölümünde.

## Gereksinimler

- Hazır sürüm için: macOS, Linux ya da Windows; indirme resmî sürüm sayfasından ya da rscode.app'ten.
- Kaynaktan derlemek için README'de yazanlar: Rust (stable), cargo-gc 0.2.0, Bun 1.4.5, Node.js 24 ve Zig 0.17 (terminalin libghostty-vt kütüphanesini derler).

## Kurulum

README'nin önerdiği yol: hazır sürümü yalnız resmî GitHub sürüm sayfasından (https://github.com/rokartur/rscode/releases) ya da https://rscode.app adresinden indirmek. README açıkça uyarıyor: rscode.dev ve rscode.org bu projeyle ilgili değil, oradan dosya indirme ya da çalıştırma.

Kaynaktan derlemek için README'deki komutlar:

```sh
git clone --branch 1.151.0 --depth 1 https://github.com/microsoft/vscode upstream
(cd upstream && npx -y pnpm@12.26.0 install && npx -y pnpm@12.26.0 run compile)
cargo install cargo-gc --version 0.2.0 --locked
bun port/tools/build-exthost
(cd native && cargo gc build --release -p app)
native/target/release/rscode
```

Bu komutlar RSCode reposunun kök klasöründe çalıştırılır (önce repoyu klonla). Paketlenmiş uygulama için README `port/tools/package-app` (macOS) ve `port/tools/package-linux` araçlarını gösteriyor.

## İlk çalıştırma

1. İndirdiğin uygulamayı aç ya da kaynaktan derlediysen son komutla başlat:

```sh
native/target/release/rscode
```

2. Bir proje klasörü aç; arayüz VS Code ile aynı olduğu için alıştığın kısayollar ve ayarlar geçerli.
3. Eklentileri Open VSX'ten kur. README adım adım bir ilk örnek vermiyor; VS Code'u biliyorsan kullanım aynı.

## Sık takılınan yerler

- Sahte alan adları: README yalnız resmî sürümleri ve rscode.app'i güvenilir sayıyor.
- Eklentiler Microsoft'un mağazasından değil Open VSX'ten gelir; bazı eklentiler orada olmayabilir. Ek galeri eklemek mümkün (README).
- Windows için otomatik test şu sıralar duraklatılmış, elle çalıştırılıyor (README'nin Build bölümü).
- Açık eksikler README'deki Coverage tablosunda ve issues sayfasında listeleniyor.

## Bağlantılar

- Repo: https://github.com/rokartur/rscode
- Site: https://rscode.app
- Sürümler: https://github.com/rokartur/rscode/releases
- Issues: https://github.com/rokartur/rscode/issues
- Katkı: https://github.com/rokartur/rscode/blob/main/CONTRIBUTING.md
- Lisans: Apache-2.0

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-16-2 videosu için hazırlandı: https://www.youtube.com/shorts/U84dT0_Ssc4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
