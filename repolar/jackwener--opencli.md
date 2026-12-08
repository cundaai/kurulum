---
repo: jackwener/OpenCLI
url: https://github.com/jackwener/OpenCLI
lisans: Apache-2.0
surum: v2.0.3 (2026-11-07)
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: trend-short/t2026-12-07-7
ozet: Web sitelerini komut satırı aracına çeviren ve AI agent'ların, oturum açık Chrome tarayıcında sayfaları gezip form doldurup veri çekmesini sağlayan açık kaynak CLI.
---

# OpenCLI — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

OpenCLI, web sitelerini komut satırından çağrılabilen, her seferinde aynı biçimde sonuç veren komutlara çevirir ve AI agent'ların senin oturum açık Chrome tarayıcında çalışmasını sağlar. README üç kullanım anlatıyor:

- **Hazır adapter'lar:** Bilibili, Zhihu, Xiaohongshu, Reddit, HackerNews, Twitter/X ve başka siteler için hazır komutlar (örneğin `opencli hackernews top`).
- **Agent'ın herhangi bir siteyi kullanması:** `opencli-browser` skill'ini AI agent'ına (Claude Code, Cursor vb.) kurarsın; agent oturum açık tarayıcın üzerinden sayfaya gider, tıklar, yazar, form doldurur, veri çeker.
- **Yeni adapter yazma:** `opencli browser` ve `opencli-adapter-author` skill'i ile bir site için yeni komut yazılır ve `opencli adapter test` ile denenir.

Komutlar varsayılan olarak JSON döndürür (`{ "ok": true, "data": ... }`; hata durumunda `"ok": false` ve hata kodu), bu da agent'ların sonucu okumasını kolaylaştırır. Lisansı Apache-2.0.

## Gereksinimler

- Chrome ya da Chromium tarayıcı (Browser Bridge eklentisi buna kurulur).
- Masaüstünde: macOS ya da Windows için OpenCLIApp (README'nin önerdiği yol). README'ye göre uygulama OpenCLI çalışma ortamını içinde getiriyor; Node.js sürüm şartı npm yolu için yazılmış.
- npm ile kuracaksan (yalnız CLI, CI ya da sunucu): **Node.js >= 20.18.1**.
- Skill'leri kurmak için `npx` (Node.js ile gelir) ve skill destekleyen bir AI agent.

## Kurulum

**1. OpenCLI'ı kur.** İki seçenek:

- **A — OpenCLIApp (macOS / Windows için önerilen):** https://opencli.info/download adresinden son sürümü indirip kur, uygulamayı bir kez aç ve System sayfasından `opencli` komutunu kur ya da onar. Uygulama sistem tepsisinden kurulum, tanılama, güncelleme, tarayıcı oturumunu açık tutma ve Web → Markdown işlerini de yapar.
- **B — npm ile genel kurulum (yalnız CLI / CI / sunucu):**

```bash
node --version
npm install -g @jackwener/opencli
```

**2. Browser Bridge eklentisini kur.** OpenCLI, Chrome/Chromium'a bu küçük eklenti ve yerel bir daemon üzerinden bağlanır; daemon gerektiğinde kendiliğinden başlar.

- **A — Chrome Web Store (önerilen):** https://chromewebstore.google.com/detail/opencli/ildkmabpimmkaediidaifkhjpohdnifk adresinden **OpenCLI** eklentisini kur.
- **B — Elle kurulum:** GitHub Releases sayfasından son `opencli-extension-v{version}.zip` dosyasını indir, aç, `chrome://extensions` sayfasında **Developer mode**'u etkinleştir, **Load unpacked** ile açtığın klasörü seç.

**3. AI agent için skill'leri kur** (var olan kurulumları da tazeler):

```bash
npx skills add jackwener/opencli
```

Yalnız ihtiyacın olanı kurmak için, örneğin agent'ın tarayıcıyı kullanması için:

```bash
npx skills add jackwener/opencli --skill opencli-browser
```

Öbür skill'ler: `opencli-adapter-author`, `opencli-autofix`, `opencli-usage`.

## İlk çalıştırma

1. Kurulumu doğrula:

```bash
opencli doctor
```

2. Birden fazla Chrome profili kullanıyorsan (isteğe bağlı) bağlı profilleri listele ve birine ad ver; tek profil varsa OpenCLI onu kendiliğinden kullanır:

```bash
opencli profile list
opencli profile rename <contextId> work
opencli profile use work
```

3. İlk komutlar (README'nin örnekleri):

```bash
opencli list
opencli hackernews top --limit 5
opencli bilibili hot --limit 5
```

   `opencli list` hazır komutları listeler; ikinci satır Hacker News'in ilk 5 gönderisini getirir.

4. Agent ile kullanım: `opencli-browser` skill'ini kurduktan sonra agent'ına bir sayfada yapılacak işi anlat. README bu kısım için adım adım bir istek örneği vermiyor. Komut satırında `opencli browser *` sayfa işlemleri açık bir `--session <name>` seçeneği ister; oturumu `opencli browser --session <session> close` ile kapatırsın.

## Sık takılınan yerler

- Birden fazla Chrome profili bağlıysa ve varsayılan seçilmemişse OpenCLI tahmin etmez, seçmeni ister. `opencli profile use <ad>` ya da `OPENCLI_PROFILE` ortam değişkeniyle varsayılanı belirle (README).
- Tarayıcı bağlantısı varsayılan olarak 45 saniye, tek bir tarayıcı komutu 60 saniye bekler; yavaş makinede `OPENCLI_BROWSER_CONNECT_TIMEOUT` ve `OPENCLI_BROWSER_COMMAND_TIMEOUT` ile artırılabilir (README'deki ayar tablosu).
- Ayrıntılı kayıt için `-v` bayrağı ya da `OPENCLI_VERBOSE` (README).
- README'ye göre OpenCLI artık sitemap skill'lerini dağıtmıyor. Güncellemeden sonra agent'ın skill klasöründe eski `opencli-sitemap-author` ve `opencli-browser-sitemap` kopyaları kalabilir; agent'ın kaldırma yolu varsa onu kullan, yoksa yalnız bu iki klasörü sil, skill klasörünün geri kalanına dokunma.

## Bağlantılar

- Repo: https://github.com/jackwener/OpenCLI
- Site ve indirme: https://opencli.info/ · https://opencli.info/download
- npm paketi: https://www.npmjs.com/package/@jackwener/opencli
- Chrome eklentisi: https://chromewebstore.google.com/detail/opencli/ildkmabpimmkaediidaifkhjpohdnifk
- Sürümler ve elle kurulacak eklenti: https://github.com/jackwener/OpenCLI/releases (son sürüm v2.0.3, 7 Kasım 2026)
- Issues: https://github.com/jackwener/OpenCLI/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-07-7 videosu için hazırlandı: https://www.youtube.com/shorts/Nb7ijCs1N_I. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
