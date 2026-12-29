---
repo: Ikaleio/dubias
url: https://github.com/Ikaleio/dubias
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-26
dogrulama: denenmedi
bolum: 2026-W52
ozet: Bir API'nin arkasında gerçekten hangi dil modelinin çalıştığını, modele sayı seçtirerek tahmin eden araç.
---

# dubias — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Bir API sağlayıcısı bir modelin adını verip istekleri başka bir modele yönlendirebilir. Dubias modele 1 ile 355 arasından yaklaşık 300 tam sayı yazdırır. Rastgele seçmesi istense bile her model bazı sayılara, aralıklara ve son rakamlara yönelir. Dubias bu deseni başvuru kitaplığındaki parmak izleriyle karşılaştırır ve en yakın modelleri sıralar. Tarayıcıdan, komut satırından ya da TypeScript, Rust, Go ve Python SDK'leriyle kullanılır. OpenAI Responses, Chat Completions ve Anthropic Messages biçimlerini destekler. Lisansı MIT.

## Gereksinimler

- Tarayıcıdan denemek için kurulum gerekmez: https://lm.ikale.io
- Komut satırı için Node.js 22 ya da üstü, veya Bun 1.5.0 ya da üstü.
- Denetlenecek API'nin adresi, anahtarı ve model adı. Codex CLI kipinde API anahtarı gerekmez.
- SDK'ler için: TypeScript'te Node.js 22+ ya da Bun 1.5.0+, Go 1.23+, Python 3.10+.

## Kurulum

Komut satırı aracı genel kurulum yapmadan çalışır. Node.js ile:

```sh
npx lmfpd@latest -b https://api.example.com/v1 -k <API_ANAHTARI> -m gpt-6-astra
```

Bun ile:

```sh
bunx --bun lmfpd@latest -b https://api.example.com/v1 -k <API_ANAHTARI> -m gpt-6-astra
```

README'deki örnek anahtarın yerine burada `<API_ANAHTARI>` yazıldı; adresi ve model adını da kendininkiyle değiştir.

SDK'ler:

```sh
npm install lmfpd-sdk                             # TypeScript (Node.js 22+ or Bun 1.5.0+)
cargo add lmfpd                                   # Rust
go get github.com/Ikaleio/dubias/sdk/go@latest    # Go 1.23+
pip install lmfpd                                 # Python 3.10+
```

## İlk çalıştırma

1. En kolayı web sitesi: https://lm.ikale.io adresini aç, Manual ya da API kipini seç.
2. Manual kipinde sitenin verdiği istemi modele gönder, cevabı siteye yapıştır. Her cevapta en az 80 geçerli tam sayı olmalı ve istenen sayının en az %55'i gelmeli (300 istendiyse en az 165).
3. Bir ya da iki geçerli cevapla sıralamayı görürsün; güven tahmini için üç cevabın tamamı gerekir.
4. Bilgisayarındaki Codex CLI'ı anahtarsız denetlemek için:

```sh
npx lmfpd@latest --codex-cli -m gpt-6.2-sol -e low
```

## Sık takılınan yerler

- Dubias yalnız başvuru kitaplığındaki modelleri sıralar. Gerçek model listede yoksa başka bir model birinci çıkabilir; puan ve güven değeri kanıt sayılmaz. README birkaç tur çalıştırıp sonucu başka bulgularla karşılaştırmayı öneriyor.
- Web sitesinde herkese açık API istekleri varsayılan olarak sitenin proxy'sinden geçer. Anahtarını oradan geçirmek istemiyorsan Direct seçeneğini kullan, kendi Cloudflare Worker'ını kur ya da komut satırını tercih et.
- Windows'ta Codex CLI kipi için `--codex-cli-path` ile asıl `codex.exe` dosyasının yolunu ver; npm'in `.cmd` dosyası desteklenmiyor.

## Bağlantılar

- Repo: https://github.com/Ikaleio/dubias
- Web aracı: https://lm.ikale.io
- Belgeler: https://lm.ikale.io/docs/en
- Sorumluluk notu: https://lm.ikale.io/docs/en/disclaimer
- Issues: https://github.com/Ikaleio/dubias/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52 bölümü](../bolumler/2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=6VXiO5Xqcy4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
