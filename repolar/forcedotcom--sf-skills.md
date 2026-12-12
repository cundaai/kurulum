---
repo: forcedotcom/sf-skills
url: https://github.com/forcedotcom/sf-skills
lisans: Apache-2.0
surum: 1.74.0 (2026-12-09)
readme_tarihi: 2026-10-27
dogrulama: denenmedi
bolum: 2026-W50-3
ozet: Coding agent'ına Salesforce geliştirmeyi öğreten, Salesforce'un kendi hazırladığı skill ve plugin kitaplığı.
---

# Salesforce Skills — kurulum ve ilk örnek

> **Bu belge, README'nin 27 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

sf-skills, Salesforce'un kendi hazırladığı agent skill'leri, plugin'ler ve örnek uygulamalardır. Agentforce agent'ları, Lightning uygulamaları, Flow, Apex, SOQL, Lightning Web Components, nesneler ve izin kümeleri gibi işleri coding agent'ına öğretir. Plugin'ler skill'lerin yanında agent, hook, komut ve MCP sunucusu da getirir. Kitaplık Agentforce Vibes için hazırlanmış ama skill destekleyen her araçla çalışır. README sık değişiklik beklenmesini söylüyor. Lisansı Apache-2.0.

## Gereksinimler

- Skill destekleyen bir coding agent: Agentforce Vibes, Claude Code, Codex, Cursor, OpenCode ve başkaları.
- Tek başına skill kurulumu için Node.js (`npx`).
- Codex'te Salesforce Development plugin'i için Codex CLI 0.145.0 ya da üstü.
- Uygulamayı yayına almak için bir Salesforce org'u (README ayrıntıyı plugin belgelerine bırakıyor).

## Kurulum

Skill'leri OpenCode, Claude Code, Codex, Cursor ve benzeri araçlara eklemek için README'deki tek komut:

```bash
npx skills add forcedotcom/sf-skills
```

Agentforce Vibes'ta skill'ler kendiliğinden kurulur ve güncellenir. Adım adım yönlendiren Salesforce Development plugin'i için README komut vermiyor, şu belgelere yönlendiriyor:

- Claude Code: https://developer.salesforce.com/docs/platform/salesforce-skills-plugins/guide/install-salesforce-development.html
- Codex: https://github.com/forcedotcom/sf-skills/blob/main/plugins/builder/salesforce-development/README.md#codex-lifecycle-support

## İlk çalıştırma

README bir ilk örnek vermiyor; yalnız doğal dille anlatılan bir isteğin Salesforce'ta çalışan uygulamaya dönüştüğü kısa gösterimler var. Skill'leri kurduktan sonra agent'ında yeni bir oturum açıp istediğin Salesforce işini (örneğin bir Apex sınıfı ya da bir Flow) tarif edebilirsin. Adım adım akış için Salesforce Development plugin'inin belgesinden başla.

Örnek uygulamayı yerelde eşitlemek için:

```bash
npm install
npm run sync-react-b2e-sample
```

## Sık takılınan yerler

- Claude Code'a özel agent'lar ve hook'lar başka araçlarda çalışmayabilir; Cursor gibi araçlarda yalnız skill'leri kullan (README).
- Codex'te plugin için Codex manifest'lerini içeren bir sürüm gerekir (README).

## Bağlantılar

- Repo: https://github.com/forcedotcom/sf-skills
- Salesforce Development plugin'i: https://github.com/forcedotcom/sf-skills/blob/main/plugins/builder/salesforce-development/README.md
- Plugin belgeleri: https://developer.salesforce.com/docs/platform/salesforce-skills-plugins/guide/salesforce-development-overview.html
- Sürümler: https://github.com/forcedotcom/sf-skills/releases
- Issues: https://github.com/forcedotcom/sf-skills/issues
- Video: Haftanın Popüler Repoları, 9–11 Aralık 2026 Cuma bölümü (listenin 3. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-3 bölümü](../bolumler/2026-W50-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=m2JY2KerDI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
