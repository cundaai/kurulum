---
repo: CarterPerez-dev/Cybersecurity-Projects
url: https://github.com/CarterPerez-dev/Cybersecurity-Projects
lisans: AGPL-3.0
surum: sürüm etiketi yok
readme_tarihi: 2026-10-24
dogrulama: denenmedi
bolum: trend-short/t2026-12-25-7
ozet: Siber güvenliği dört seviyede, kaynak kodlu projelerle öğreten repo; sertifika yol haritaları da içerir.
---

# Cybersecurity-Projects — kurulum ve ilk örnek

> **Bu belge, README'nin 24 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bu repo, siber güvenliği proje yaparak öğrenmek için kaynak kodlu örnekler toplar. Projeler dört seviyede: Foundations (ilk kez kod yazanlar), Beginner, Intermediate ve Advanced. Foundations projeleri tek Python dosyasıdır, bol açıklama satırı ve kavramları sıfırdan anlatan `learn/` klasörü içerir. Ayrıca SOC Analyst, Pentester ve Security Engineer gibi 10 kariyer yolu için sertifika rehberleri ve kaynak listeleri var. README 70 projelik bir hedef anıyor; hepsi tamamlanmış değil. Lisansı AGPL-3.0.

Tarama ve parola kırma gibi araçları yalnız kendi sistemlerinde ya da yazılı iznin olan yerlerde kullan.

## Gereksinimler

- Ana README genel bir gereksinim listesi vermiyor; her projenin kendi README'si var.
- İlk proje olan Hash Identifier için: Python 3.13 ve üstü. `uv` ve `just` araçlarını projenin `./install.sh` script'i kurar.

## Kurulum

Ana README kurulum anlatmıyor. Aşağıdaki komut, Foundations seviyesinin ilk projesi olan Hash Identifier'ın kendi README'sinden (`PROJECTS/foundations/hash-identifier` klasöründe çalıştırılır; repoyu önce GitHub sayfasındaki Code düğmesiyle indir ya da klonla):

```bash
./install.sh
```

## İlk çalıştırma

Hash Identifier'a bir hash ver, türünü tahmin etsin (projenin README'sindeki örnek):

```bash
just run -- 5f4dcc3b5aa765d61d8327deb882cf99
# ✔ MD5 (medium) — 32 hex chars, most likely candidate at this length
```

Sonra `learn/00-OVERVIEW.md` ile devam et. Foundations sırası: Hash Identifier, HTTP Headers Scanner, Password Manager.

## Sık takılınan yerler

- `$` ile başlayan hash'leri tek tırnak içine al; yoksa shell onları değişken sanıp bozar (Hash Identifier README'si).
- `just` tek başına yazılınca kullanılabilir komutları listeler.

## Bağlantılar

- Repo: https://github.com/CarterPerez-dev/Cybersecurity-Projects
- İlk proje: https://github.com/CarterPerez-dev/Cybersecurity-Projects/tree/main/PROJECTS/foundations/hash-identifier
- Sertifika yol haritaları: https://github.com/CarterPerez-dev/Cybersecurity-Projects/blob/main/ROADMAPS/README.md
- Kaynaklar: https://github.com/CarterPerez-dev/Cybersecurity-Projects/blob/main/RESOURCES/README.md
- Issues: https://github.com/CarterPerez-dev/Cybersecurity-Projects/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-25-7 videosu için hazırlandı: https://www.youtube.com/shorts/E33IavWogHY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
