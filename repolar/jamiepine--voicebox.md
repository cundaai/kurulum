---
repo: jamiepine/voicebox
url: https://github.com/jamiepine/voicebox
lisans: MIT
surum: v0.7.3 (2026-12-11)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: trend-short/t2026-12-11-8
ozet: Metni sese çeviren, ses kopyalayan ve dikte alan, bilgisayarında çalışan açık kaynak ses stüdyosu.
---

# Voicebox — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Voicebox, bilgisayarında çalışan bir ses stüdyosudur: metni sese çevirir, birkaç saniyelik kayıttan ses kopyalar, herhangi bir yazı alanına dikte yazdırır. 9 ses motoru ve 23 dil destekler; birden çok sesli hikâye ve sesli kitap kurabilir. Claude Code ve Cursor gibi agent'lara MCP ile ses verir. README, modellerin ve ses verisinin bilgisayardan çıkmadığını söylüyor. Kaynak kodu MIT.

Başkasının sesini izni olmadan kopyalama.

## Gereksinimler

- macOS, Windows ya da x86_64 Linux (AppImage için glibc 2.35 ve üstü); ya da Docker.
- Ekran kartı zorunlu değil: Apple Silicon, NVIDIA ve Linux'ta AMD kartlarıyla hızlanır; işlemciyle de çalışır ama daha yavaştır.
- Intel Mac için hazır dosyası olan son sürüm dizisi 0.7.

## Kurulum

Hazır dosyalar:

- macOS (Apple Silicon): https://voicebox.sh/download/mac-arm
- macOS (Intel): https://voicebox.sh/download/mac-intel
- Windows: https://voicebox.sh/download/windows
- Linux (AppImage ya da deb): https://github.com/jamiepine/voicebox/releases/latest

Debian ve Ubuntu'da indirdiğin `.deb` dosyasını kurmak için:

```bash
sudo apt install ./Voicebox_<version>_amd64.deb
```

Docker ile, indirdiğin repo klasöründe:

```bash
docker compose up
```

Kaynaktan çalıştırmak için (önce just, Bun, Rust, Python 3.12, Tauri gereksinimleri ve macOS'ta Xcode):

```bash
git clone https://github.com/jamiepine/voicebox.git
cd voicebox

just setup   # creates Python venv, installs all deps
just dev     # starts backend + desktop app
```

## İlk çalıştırma

README ilk kullanım için adım adım bir anlatım vermiyor. Uygulamayı aç, bir ses motoru indir, hazır bir ses seç ya da kendi kaydını ekle ve metnini yaz.

Claude Code'a ses vermek için uygulama açıkken:

```bash
claude mcp add --transport http voicebox \
  http://127.0.0.1:17493/mcp \
  --header "X-Voicebox-Client-Id: claude-code"
```

Uygulama açıkken API belgesi `http://127.0.0.1:17493/docs` adresinde.

## Sık takılınan yerler

- Her modelin lisansı ayrı: OmniVoice ticari kullanıma kapalı (CC-BY-NC), TADA Llama 3.2 lisansıyla gelir. Kaynak kodu MIT; hazır uygulama dosyaları GPL-3.0 bileşenler içerdiği için GPL-3.0 ile dağıtılıyor.
- Intel Arc ve Windows'ta DirectML hızlandırması yalnız kaynaktan kurulumda var.
- Uygulamaya reverse proxy, yerel ağ adı ya da Docker port yönlendirmesiyle ulaşıyorsan 0.7'ye geçmeden önce CHANGELOG'daki 0.7.0 Security bölümünü oku.

## Bağlantılar

- Repo: https://github.com/jamiepine/voicebox
- Site: https://voicebox.sh · Belgeler: https://docs.voicebox.sh
- Sorun giderme: https://github.com/jamiepine/voicebox/blob/main/docs/content/docs/overview/troubleshooting.mdx
- Issues: https://github.com/jamiepine/voicebox/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-11-8 videosu için hazırlandı: https://www.youtube.com/shorts/6h8NY5lLFYc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
