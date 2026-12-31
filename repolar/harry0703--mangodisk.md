---
repo: harry0703/MangoDisk
url: https://github.com/harry0703/MangoDisk
lisans: GPL-3.0
surum: v3.0.3 (2026-12-26)
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: 2026-W53-2
ozet: Mac, Windows ve Linux'ta diski neyin doldurduğunu gösteren, önbellekleri, büyük ve kopya dosyaları temizleyen açık kaynak uygulama.
---

# MangoDisk — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

MangoDisk, diskinde yer açan bir temizlik ve disk analizi uygulaması. Uygulama ve tarayıcı önbelleklerini, geliştirici araçlarının artıklarını, büyük dosyaları ve içeriği aynı olan kopyaları buluyor. Alanın nereye gittiğini harita olarak gösteriyor; uygulama kaldırma ve açılış öğelerini yönetme bölümleri de var. Tarama varsayılan olarak yalnız okuyor, silmeden önce ne değişeceğini gösterip onay istiyor. Lisansı GPL-3.0.

## Gereksinimler

- macOS Monterey 12.5 ya da üstü,
- ya da 64 bit Windows 10 ya da üstü,
- ya da Linux: önerilen Ubuntu 22.04 LTS ya da üstü (x64 ya da ARM64).

## Kurulum

macOS (Homebrew):

```sh
brew install --cask harry0703/tap/mangodisk
```

Elle kurmak için https://mangodisk.app/download adresinden DMG dosyasını indir, aç ve MangoDisk'i Applications klasörüne sürükle.

Windows (WinGet):

```powershell
winget install --id MangoDisk.MangoDisk --exact --source winget
```

Windows (PowerShell betiği):

```powershell
irm https://get.mangodisk.app | iex
```

Debian ve Ubuntu (mimarini tanıyıp uygun `.deb` paketini kurar):

```sh
curl -fsSL https://get.mangodisk.app/linux | bash
```

Diğer Linux dağıtımlarında indirme sayfasındaki AppImage dosyasını dene.

## İlk çalıştırma

1. Uygulamayı aç ve Deep Cleanup bölümünde tarama yap.
2. Önerilen öğeleri tek tek gözden geçir; ne kadar yer açılacağını temizlemeden önce görürsün.
3. Onayladıktan sonra sonucu Operation History bölümünden izle.

Komut satırından önce yalnız bak, hiçbir şeyi değiştirme:

```sh
# Scan and show cleanable content without changing anything
mangodisk clean
```

Masaüstü uygulamasının önerdiği temizliği uygulamak için:

```sh
# Apply the same smart recommendations as the desktop application
mangodisk clean --apply
```

## Sık takılınan yerler

- Temizlik, kalıcı silme ve kaldırma geri alınamayabilir. README, seçtiklerini denetlemeni ve önemli verini önceden yedeklemeni istiyor.
- Kurulumdan sonra `mangodisk` komutu bulunmazsa yeni bir terminal aç ve `mangodisk --version` ile dene.
- Yerel yapay zekâ modellerini silersen kullanmak istediğinde yeniden indirmen gerekir.
- Bazı sistem ayarları güvenliği, gizliliği, pil süresini ya da güncellemeleri etkileyebilir; değiştirmeden önce açıklamasını oku.

## Bağlantılar

- Repo: https://github.com/harry0703/MangoDisk
- Site ve indirme: https://mangodisk.app · https://mangodisk.app/download
- Sürümler: https://github.com/harry0703/MangoDisk/releases/latest
- Temizlik kuralları: https://github.com/harry0703/MangoDisk/tree/main/src-tauri/crates/mangodisk-core/rules

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W53-2 bölümü](../bolumler/2026-W53-2.md) videosu için hazırlandı: https://www.youtube.com/watch?v=Yn4V899kyTY. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
