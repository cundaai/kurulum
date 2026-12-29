---
repo: anthropics/claude-code-action
url: https://github.com/anthropics/claude-code-action
lisans: MIT
surum: v1 (2025-08-26)
readme_tarihi: 2026-05-21
dogrulama: denenmedi
bolum: 2026-W52
ozet: GitHub'daki pull request ve issue'larda Claude'a soru sorduran, kod inceleten ve değişiklik yaptıran GitHub Action.
---

# claude-code-action — kurulum ve ilk örnek

> **Bu belge, README'nin 21 Mayıs 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Claude Code Action, Claude Code'u GitHub'daki pull request ve issue'lara bağlar. Bir yorumda `@claude` yazınca soruyu cevaplar, kodu inceler ya da küçük düzeltmeleri ve yeni özellikleri uygular. Zamanlanmış bakım ya da issue etiketleme gibi işler için hazır istemle de çalışır. İş senin GitHub runner'ında yürür; model çağrıları seçtiğin sağlayıcıya gider (Anthropic API, Amazon Bedrock, Google Vertex AI ya da Microsoft Foundry). Lisansı MIT.

## Gereksinimler

- Repoda yönetici yetkisi (GitHub uygulamasını kurmak ve secret eklemek için).
- Hızlı kurulum için terminalde Claude Code ve doğrudan Anthropic API kullanımı.
- Elle kurulumda repo secret'ı olarak `ANTHROPIC_API_KEY` ya da `CLAUDE_CODE_OAUTH_TOKEN` (Pro ve Max kullanıcıları `claude setup-token` ile üretir).

## Kurulum

En kolay yol: terminalde `claude` aç ve şunu yaz:

```text
/install-github-app
```

Komut, GitHub uygulamasını ve gereken secret'ları adım adım kurdurur.

Elle kurulum (docs/setup.md):

1. Claude GitHub uygulamasını repona kur: https://github.com/apps/claude
2. Repo secret'larına `ANTHROPIC_API_KEY` ya da `CLAUDE_CODE_OAUTH_TOKEN` ekle.
3. `examples/claude.yml` dosyasını kendi reponun `.github/workflows/` klasörüne kopyala.

Workflow dosyasında action şu satırla çağrılır:

```yaml
- uses: anthropics/claude-code-action@v1
```

## İlk çalıştırma

1. Workflow dosyası reponda dururken bir pull request ya da issue aç.
2. Yorumda `@claude` yazıp ne istediğini söyle.
3. Claude ilerlemesini aynı yorumda güncellenen onay kutularıyla gösterir.

Hazır örnekler (otomatik pull request incelemesi, issue etiketleme, belge eşitleme) docs/solutions.md dosyasında.

## Sık takılınan yerler

- Anahtarı workflow dosyasına yazma; yalnız repo secret'ı olarak ekle.
- `/install-github-app` yalnız doğrudan Anthropic API kullananlar için. Bedrock, Vertex AI ve Foundry adımları docs/cloud-providers.md dosyasında.
- v0.x'ten geçiyorsan docs/migration-guide.md dosyasını izle; ayar adları değişti.

## Bağlantılar

- Repo: https://github.com/anthropics/claude-code-action
- Kurulum rehberi: https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md
- Hazır örnekler: https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md
- Güvenlik: https://github.com/anthropics/claude-code-action/blob/main/docs/security.md
- Sık sorulanlar: https://github.com/anthropics/claude-code-action/blob/main/docs/faq.md

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52 bölümü](../bolumler/2026-W52.md) videosu için hazırlandı: https://www.youtube.com/watch?v=6VXiO5Xqcy4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
