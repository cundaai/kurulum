---
repo: ahmedkhaleel2004/gitdiagram
url: https://github.com/ahmedkhaleel2004/gitdiagram
lisans: MIT
surum: sürüm etiketi yok
readme_tarihi: 2026-12-10
dogrulama: denenmedi
bolum: 2026-W50-3
ozet: Bir GitHub reposunun mimarisini etkileşimli diyagrama ve yaklaşık bir dakikalık sesli videoya çeviren araç.
---

# GitDiagram — kurulum ve ilk örnek

> **Bu belge, README'nin 10 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

GitDiagram, herkese açık ya da özel bir GitHub reposunu etkileşimli bir mimari diyagrama çevirir. Diyagramdaki bir parçaya tıklayınca ilgili dosya ya da klasör açılır. Diyagramı PNG olarak indirebilir, Mermaid kaynağını kopyalayabilirsin. Yeni özelliği, repoyu yaklaşık bir dakikalık sesli videoyla anlatması; hazır videoları herkes izleyebilir, yeni video üretmek erken erişimde. Agent'lar için MCP sunucusu da var. Lisansı MIT.

## Gereksinimler

- Siteyi kullanmak için yalnız tarayıcı. Özel repo için GitHub token'ı.
- Kendi bilgisayarında çalıştırmak için: Bun, Cloudflare R2, Upstash Redis ve bir OpenAI ya da OpenRouter API anahtarı.

## Kurulum

Çoğu kişi için kurulum gerekmez (bkz. İlk çalıştırma). Kendi bilgisayarında çalıştırmak istersen:

```bash
git clone https://github.com/ahmedkhaleel2004/gitdiagram.git
cd gitdiagram
bun install
cp .env.example .env
```

`.env` dosyasını reponun kurulum belgesine göre doldur, sonra:

```bash
bun run dev
```

Tarayıcıda http://localhost:3000 adresini aç.

## İlk çalıştırma

Herhangi bir GitHub adresindeki `hub` sözcüğünü `diagram` yap: örneğin `github.com/fastapi/fastapi` yerine `gitdiagram.com/fastapi/fastapi`. Videosu varsa adresin sonuna `/video` ekle.

Agent'ına bağlamak için (anahtar ya da oturum gerekmez):

```bash
# Claude Code: the plugin adds the MCP server and a /gitdiagram skill
claude plugin marketplace add ahmedkhaleel2004/gitdiagram
claude plugin install gitdiagram@gitdiagram
# ...or just the MCP server
claude mcp add --transport http gitdiagram https://gitdiagram.com/mcp

# Codex
codex mcp add gitdiagram --url https://gitdiagram.com/mcp
```

Sonra README'nin örneği gibi sor: "how is fastapi/fastapi structured?"

## Sık takılınan yerler

- Kendi bilgisayarında açıklama videoları kapalı gelir; açmak için `.env` dosyasında `VIDEO_EXPLAINER_ENABLED=1`, `NEXT_PUBLIC_VIDEO_EXPLAINER=1` ve `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `OPENROUTER_API_KEY` gerekir.
- Diyagramları yapay zekâ üretir; önemli bir karar vermeden önce koda bakarak doğrula (bu belgenin notu).

## Bağlantılar

- Repo: https://github.com/ahmedkhaleel2004/gitdiagram
- Site: https://gitdiagram.com
- Kurulum belgesi: https://github.com/ahmedkhaleel2004/gitdiagram/blob/main/docs/dev-setup.md
- Issues: https://github.com/ahmedkhaleel2004/gitdiagram/issues
- Video: Haftanın Popüler Repoları, 9–11 Aralık 2026 Cuma bölümü (listenin 5. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-3 bölümü](../bolumler/2026-W50-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=m2JY2KerDI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
