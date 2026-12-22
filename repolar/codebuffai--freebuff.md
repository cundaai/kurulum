---
repo: CodebuffAI/freebuff
url: https://github.com/CodebuffAI/freebuff
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-14
dogrulama: denenmedi
bolum: 2026-W51
ozet: Uygulama içi reklamlarla finanse edilen, abonelik, kredi kartı ve API anahtarı istemeyen ücretsiz coding agent'ı; terminal, masaüstü, tarayıcı ve telefonda çalışır.
---

# Freebuff — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Freebuff, Codebuff ekibinin ücretsiz coding agent'ıdır. README'ye göre güçlü kodlama modellerini sınırsız ve ücretsiz verir; masraf uygulama içindeki reklamlarla karşılanır, abonelik, kredi kartı ya da API anahtarı gerekmez. Terminalde (CLI), masaüstünde (macOS, Windows, Linux; paralel agent'ları ayrı git worktree'lerinde çalıştırır), tarayıcıda ve iOS/Android uygulamasında çalışır. Yanında ücretsiz web sitesi ve uygulama kurucusu, sohbet aracı ve Buffy adlı kişisel asistan var. Masaüstü uygulaması bilgisayarındaki Claude Code ve Codex'i kendi hesabınla sekmelerde de çalıştırabilir. Lisansı Apache-2.0.

## Gereksinimler

- CLI için Node.js ve `npm`.
- Masaüstü uygulaması için macOS, Windows ya da Linux; telefon uygulaması App Store ve Google Play'de.
- Hesap: README CLI'nin hesap isteyip istemediğini ayrıca yazmıyor.

## Kurulum

README'nin hızlı başlangıcı:

```bash
npm install -g freebuff
cd ~/my-project
freebuff
```

Masaüstü uygulaması: https://freebuff.com adresinden indir.

## İlk çalıştırma

Proje klasöründe `freebuff` komutunu çalıştırdıktan sonra ne istediğini düz cümleyle yaz. README'ye göre Freebuff ilgili dosyaları bulur, değişikliği yapar ve projen için önemli denetimleri çalıştırır. Masaüstü, CLI, GitHub, skill, MCP sunucusu ve yayına alma kılavuzları belgelerde: https://freebuff.com/docs (yedek: https://docs.freebuff.page/).

## Sık takılınan yerler

- Ücretsizliğin bedeli veri: README'nin veri kullanımı bölümüne göre bazı model ve özellikler reklam, AI eğitimi ve üçüncü taraflarla paylaşım ya da satış için sınırlı veri toplar; mesajlar, agent kayıtları ve dosyalar reklamları kişiselleştirmek ve reklam modellerini eğitmek için incelenebilir. Model seçicide her modelin veri kullanımı notu başlamadan gösterilir. Gizli kod ya da müşteri verisi içeren projelerde Gizlilik Politikası'nı oku.
- Modeller README'ye göre sıkıştırılmış (Q80) bir derlemeden sunulabilir.
- Masaüstüne bağladığın kendi Claude Code, Codex, ChatGPT aboneliği ya da API anahtarların ücretsiz katalogdan ayrıdır; onların ücreti senin hesabına yazılır.

## Bağlantılar

- Repo: https://github.com/CodebuffAI/freebuff
- Site ve indirme: https://freebuff.com
- Belgeler: https://freebuff.com/docs · https://docs.freebuff.page/
- Gizlilik Politikası: https://freebuff.com/privacy-policy
- Issues: https://github.com/CodebuffAI/freebuff/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51 bölümü](../bolumler/2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=BwmwCLxhRsc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
