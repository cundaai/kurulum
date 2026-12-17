---
repo: paperclipai/paperclip
url: https://github.com/paperclipai/paperclip
lisans: MIT
surum: v2026.1214.0 (2026-12-14)
readme_tarihi: 2026-12-14
dogrulama: denenmedi
bolum: trend-short/t2026-12-16-7
ozet: Claude Code, Codex, Cursor gibi yapay zekâ agent'larına hedef verip yaptıkları işi, bütçeyi ve yetkileri tek panelden yöneten, kendi sunucunda çalışan açık kaynak uygulama.
---

# paperclip — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Paperclip, README'ye göre iş için yapay zekâ agent'larını yönetmeye yarayan açık kaynak bir orkestrasyon uygulamasıdır: bir Node.js sunucusu ve React arayüzü. Kendi agent'larını getirirsin, onlara hedef verirsin, yapılan işi ve maliyeti tek bir panelden izlersin. Her agent için model ve harness seçebilir, görevleri, skill'leri, izinleri ve geçmişi tek yerde tutabilirsin. Görünüşte bir görev yöneticisi; arkasında organizasyon şeması, bütçe, yönetişim ve agent'lar arası koordinasyon var. README'de listelenen agent'lardan bazıları: Claude Code, Codex, Cursor, Gemini CLI, OpenCode, GitHub Copilot. Kendi sunucunda çalışır, Paperclip hesabı gerekmez. Lisansı MIT.

## Gereksinimler

- Node.js 24.11 ya da yenisi (README'nin hızlı kurulumu için).
- Kaynaktan çalıştırmak için ayrıca pnpm 9.15 ya da yenisi; Paperclip Runner derlenecekse Rust toolchain (ya da `PAPERCLIP_RUNNER_BINARY` ile hazır bir runner).
- Claude ve Codex aboneliğiyle yerel oturum açmak için Paperclip'in çalıştığı makinede Python 3 ve ilgili sağlayıcının CLI'ı (Docker image'ında hazır geliyor).
- Agent'ların kullanacağı yapay zekâ sağlayıcısının anahtarı ya da aboneliği.

## Kurulum

README'deki hızlı kurulum:

```bash
npx paperclipai@latest onboard --yes
```

CLI npm'in cache'inden çalışır; ayarlar ve veriler yerelde kalır. Bu yol varsayılan olarak yalnız bu bilgisayardan erişilen (local loopback) kipte açılır. Oturum açmalı ve yerel ağdan ya da Tailscale'den erişilen kipte başlatmak için:

```bash
npx paperclipai@latest onboard --yes --bind lan
# or:
npx paperclipai@latest onboard --yes --bind tailnet
```

Ayarları sonradan değiştirmek için `npx paperclipai configure`.

Kaynaktan çalıştırmak için README'deki komutlar:

```bash
git clone https://github.com/paperclipai/paperclip.git
cd paperclip
pnpm install
pnpm dev
```

Bu, arayüzü ve API'ı `http://localhost:3100` adresinde başlatır; gömülü bir PostgreSQL veritabanı kendiliğinden kurulur.

## İlk çalıştırma

1. Kurulumdan sonra arayüzü tarayıcıda aç ve README'nin önerdiği rehberli başlangıcı izle: https://docs.paperclip.ing/guides/getting-started/five-minute-path/ (ilk agent'ı kurmayı adım adım anlatıyor).
2. Ayrı ve hazır kurulmuş bir deneme örneği için README `test-drive` komutunu veriyor; bir CEO agent'ı hazır gelir, servis kurmaz ve ilk görevi oluşturmaz. Örnek (anahtarı kendi anahtarınla değiştir):

```bash
ANTHROPIC_API_KEY=<API_ANAHTARI> npx paperclipai test-drive
```

   Codex ile denemek için `OPENAI_API_KEY=<API_ANAHTARI> npx paperclipai test-drive --harness codex`. `--data-dir` verilmezse her çalıştırma yeni bir geçici klasör kullanır ve yolunu başta yazar.

## Sık takılınan yerler

- `npx` `paperclipai` için `E404` veriyorsa ve global `~/.npmrc` ile özel bir npm registry kullanıyorsan, komut paketi o registry'de arıyor olabilir. README'deki kontrol ve çözüm:

```bash
npm config get registry
npx --registry https://registry.npmjs.org paperclipai@latest onboard --yes
```

- Zaten kurulu bir Paperclip'te `onboard`'u yeniden çalıştırmak mevcut ayarları korur; değiştirmek için `npx paperclipai configure` (README).

## Bağlantılar

- Repo: https://github.com/paperclipai/paperclip
- Site: https://paperclip.ing
- Belgeler: https://docs.paperclip.ing
- Kurulum rehberi: https://docs.paperclip.ing/reference/cli/installation/
- test-drive rehberi: https://docs.paperclip.ing/reference/cli/test-drive/
- Sürümler: https://github.com/paperclipai/paperclip/releases
- Issues: https://github.com/paperclipai/paperclip/issues
- Lisans: MIT

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-16-7 videosu için hazırlandı: https://www.youtube.com/shorts/DX6a1WdlLgA. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
