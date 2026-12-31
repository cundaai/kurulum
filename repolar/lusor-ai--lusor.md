---
repo: lusor-ai/lusor
url: https://github.com/lusor-ai/lusor
lisans: MIT
surum: v0.7.27 (2026-12-29)
readme_tarihi: 2026-12-29
dogrulama: denenmedi
bolum: trend-short/t2026-12-30-7
ozet: AI agent'ların gerçek iPhone ve Android telefonlarda uygulama kullanmasını sağlayan araç ve SDK.
---

# Lusor — kurulum ve ilk örnek

> **Bu belge, README'nin 29 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Lusor, Claude, ChatGPT, Cursor ya da Codex gibi agent'ların ve kendi kodunun gerçek bir telefonu kullanmasını sağlar: ekranı okur, dokunur, uygulamalar arasında gezer. Kendi telefonunda `npx lusor-ai` ile yerel olarak ya da Lusor'un buluttaki telefonlarında çalışır. Yerel kullanım Lusor hesabı istemez; bulut telefonları hesap ve ücretli plan ister. Lisansı MIT.

## Gereksinimler

- Node 22.19 ya da üstü, ya da Bun.
- Android: `PATH`'te `adb` ve Wi-Fi, USB ya da emülatörle bağlı bir telefon.
- iPhone: Xcode kurulu bir Mac ve reponun WebDriverAgent runner'ı (`apps/ios-wda`).
- Agent görevleri için bir model API anahtarı. Varsayılan model DeepSeek; `--model` ile başka sağlayıcı seçilir. Yalnız ekran okumak için anahtar gerekmez.

## Kurulum

Kurmadan çalışır; bağlı telefonları listele:

```bash
npx lusor-ai devices
```

`lusor` komutunu kalıcı eklemek için:

```bash
npm install -g lusor-ai
```

Coding agent'ına Lusor skill'lerini eklemek için:

```bash
npx skills add lusor-ai/lusor
```

Claude Code'a uzak MCP sunucusu olarak eklemek için (Lusor hesabıyla oturum açılır):

```bash
claude mcp add --transport http lusor https://mcp.lusor.ai/mcp
```

## İlk çalıştırma

1. Ayarlar ekranını Markdown olarak oku (model anahtarı gerekmez):

```bash
npx lusor-ai scrape app://settings --formats markdown
```

2. Model anahtarını tanımla ve bir görev ver:

```bash
export DEEPSEEK_API_KEY="<API_ANAHTARI>"
```

```bash
npx lusor-ai run "Open Settings and tell me which Android version this phone runs." --record
```

`--record` verirsen kayıt `./lusor-artifacts/sessions/` altında bilgisayarında kalır.

iPhone için önce `apps/ios-wda/README.md` belgesindeki runner'ı derle, sonra:

```bash
export LUSOR_WDA_URL=http://127.0.0.1:8100
npx lusor-ai devices --wda-url "$LUSOR_WDA_URL"
```

## Sık takılınan yerler

- `devices` boş liste (`[]`) veriyorsa bağlı telefon yoktur; `adb` yoksa komut hata verip 2 koduyla çıkar.
- Yerel kullanımda da ekran içeriği seçtiğin model sağlayıcısına gider. Kişisel hesaplarının açık olduğu telefonda buna dikkat et.
- README: yalnız kullanma iznin olan hesap ve uygulamalarda kullan, her uygulamanın koşullarına uy.
- README'deki AndroidWorld sonucu Lusor'un üretim sürümüne ait; repodaki açık kaynak CLI ölçülmemiş.

## Bağlantılar

- Repo: https://github.com/lusor-ai/lusor
- Belgeler: https://docs.lusor.ai
- Sürümler: https://github.com/lusor-ai/lusor/releases
- Issues: https://github.com/lusor-ai/lusor/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-30-7 videosu için hazırlandı: https://www.youtube.com/shorts/zgQB4ufiXXI. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
