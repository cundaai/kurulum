---
repo: genspark-ai/genoffice
url: https://github.com/genspark-ai/genoffice
lisans: Apache-2.0
surum: v0.14.625 (2026-12-09)
readme_tarihi: 2026-11-22
dogrulama: denenmedi
bolum: trend-short/t2026-12-11-5
ozet: Word, Excel, PowerPoint ve PDF dosyalarını yapay zekâyla düzenleyen ücretsiz, açık kaynak ofis programı.
---

# GenOffice — kurulum ve ilk örnek

> **Bu belge, README'nin 22 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

GenOffice, Word, Excel ve PowerPoint dosyalarını açıp aynı biçimde kaydeden açık kaynak bir ofis programıdır; PDF, Markdown ve HTML de düzenler. Her belgenin yanında bir yapay zekâ paneli durur: tabloyu özetler, soruna hangi hücrelerden bulduğunu göstererek cevap verir, tek cümleden sunum kurar. Değişiklikler geri alınabilir. Claude Code, Codex ve Cursor gibi agent'lar için `genoffice` komutu ve skill'i de var. Lisansı Apache-2.0.

## Gereksinimler

- macOS 11 ya da üstü; Windows 10 ya da üstü (ARM için Windows 11); ya da x86_64 Linux (glibc 2.34+, örneğin Ubuntu 22.04 ve üstü).
- Dosya düzenlemek internetsiz çalışır. Yapay zekâ özellikleri için internet ve ya Genspark hesabı ya da kendi model anahtarın (Claude, OpenAI, Gemini, yerel model sunucusu…) gerekir.

## Kurulum

macOS ve Windows: https://github.com/genspark-ai/genoffice/releases/latest adresinden sana uygun dosyayı indir (Mac'te Apple Silicon ya da Intel `.dmg`, Windows'ta `-x64.exe` ya da `-arm64.exe`) ve kur. README'ye göre bu kurulum dosyaları imzalı.

Debian ve Ubuntu (`<version>` yerine indirdiğin sürüm):

```bash
sudo apt install ./genoffice_<version>_amd64.deb
```

Fedora, RHEL ve openSUSE:

```bash
sudo dnf install ./genoffice-<version>.x86_64.rpm     # Fedora / RHEL family
sudo zypper install ./genoffice-<version>.x86_64.rpm  # openSUSE
```

Öbür Linux dağıtımları (AppImage; önce FUSE 2):

```bash
chmod +x GenOffice-<version>.AppImage
./GenOffice-<version>.AppImage
```

Agent'ına skill olarak eklemek için uygulamada Settings → Integrations, ya da:

```bash
npx skills add genspark-ai/genoffice
```

## İlk çalıştırma

1. Uygulamayı aç; yapay zekâ için Genspark ile oturum aç ya da Settings → AI bölümüne kendi anahtarını gir.
2. Bir Excel dosyası açıp panele sorunu yaz; ya da yeni bir sunumda konuyu ve sayfa sayısını yaz.

Terminalden:

```bash
genoffice --version
genoffice info report.docx --json                  # headings and blocks; or sheets, slides, pages
genoffice convert report.md --to pdf               # md/html/docx/xlsx/pptx → pdf, pdf → docx/xlsx/pptx/md/html, odt/ods/odp → docx/xlsx/pptx, doc/dot → docx, ppt → pptx, …
genoffice create --type docx --from notes.md --out notes.docx
```

Komutların tam listesi: `genoffice help`.

## Sık takılınan yerler

- AppImage açılmıyorsa FUSE 2 eksiktir: `sudo apt install libfuse2` (Ubuntu 24.04'te paketin adı `libfuse2t64`).
- Eski `.doc`, `.xls`, `.ppt` ve ODF dosyaları dönüştürülmüş kopya olarak açılır; kayıt hep yeni Office biçiminde yapılır.
- Yapay zekâ panelini istemiyorsan Settings → AI içindeki "Show the AI sidebar" anahtarını kapat.

## Bağlantılar

- Repo: https://github.com/genspark-ai/genoffice
- Site: https://genoffice.ai/
- İndirme: https://github.com/genspark-ai/genoffice/releases/latest
- Komut satırı belgesi: https://github.com/genspark-ai/genoffice/blob/main/packages/cli/README.md
- Issues: https://github.com/genspark-ai/genoffice/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-11-5 videosu için hazırlandı: https://www.youtube.com/shorts/QjCHQ2L6L9E. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
