---
repo: monid-ai/monid
url: https://github.com/monid-ai/monid
lisans: MIT
surum: catalog-v0.0.5 (2026-11-03)
readme_tarihi: 2026-12-16
dogrulama: denenmedi
bolum: 2026-W51
ozet: AI agent'larının tek adres ve tek anahtarla 72'den fazla sağlayıcıdaki 2.000'i aşkın araca (web arama, veri zenginleştirme, görsel ve ses üretimi) ulaşmasını sağlayan Monid'in açık kaynak connector katmanı.
---

# Monid — kurulum ve ilk örnek

> **Bu belge, README'nin 16 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Monid kendini "agent araçları için OpenRouter" diye tanımlar: tek temel adres ve tek anahtarla bir agent, 72'den fazla sağlayıcıdaki 2.000'i aşkın araca ulaşır (web arama ve kazıma, kişi ve şirket verisi, sosyal platformlar, yorumlar ve piyasa verisi, video, görsel ve ses üretimi). Kullanım çağrı başına ölçülür; sağlayıcı hata dönerse ücret sıfırlanır. Bu repo barındırılan hizmetin kendisi değil, her aracın nasıl çağrıldığını, ne aldığını, ne döndürdüğünü ve kullanımının nasıl sayıldığını tanımlayan connector katmanıdır. Connector'lar bildirimsel yazılır; README'ye göre bir coding agent'ı API belgelerinden yeni connector yazabilir ve bu bir pull request olur. Lisansı MIT.

## Gereksinimler

- Deno 2.x (https://deno.com).
- Gerçek bir uç noktayı denemek için o sağlayıcının kendi anahtarı (README'nin örneği TinyFish).
- Testler ağsız çalışır; kayıtlı yanıtlardan oynatılır, anahtar gerekmez.

## Kurulum

README'deki adımlar:

```bash
git clone https://github.com/monid-ai/monid.git
cd monid

deno task check && deno task test    # types + 188 replay tests, zero network
```

Barındırılan hizmeti kendi agent'ında kullanmak istersen README'nin yönergesi: agent'a https://monid.ai/SKILL.md dosyasını getirip skill klasörüne kaydettir.

## İlk çalıştırma

Kendi sağlayıcı anahtarınla gerçek bir uç noktayı çalıştır (README'nin örneği; değeri kendi anahtarınla değiştir):

```bash
export TINYFISH_CREDENTIALS_API_KEY=<API_ANAHTARI>
deno task engine:run 'tinyfish#search' \
  --query-params '{"query":"solid-state battery suppliers","domain_type":"news"}'
```

Derlenmiş kataloğa göz at:

```bash
deno task catalog providers                  # what exists
deno task catalog endpoints --provider exa   # under one provider
deno task catalog endpoints --category web-search
deno task catalog inspect 'exa#search'       # one endpoint's full contract
```

Kendi API'ni eklemek için README'nin yolu: örnek uygulama `connectors/exa/` klasörünü ve `DEVELOPMENT.md` rehberini oku, sağlayıcıyı ve uç noktayı yaz, `deno task record` ile kayıtlı yanıt al, `deno task ids:check --update` ile kimlik kilidini güncelle, `deno task check && deno task ids:check && deno task test` ağsız geçsin, pull request aç. Bu işi bir coding agent'ına vermek için `AGENT.md` dosyası hazır.

## Sık takılınan yerler

- Her anahtar alanının kendi değişkeni var: `<PROVIDER>_CREDENTIALS_<FIELD>` (örneğin `EXA_CREDENTIALS_API_KEY`; README'ye göre eski `EXA_API_KEY` de çalışır).
- `connectors/ids.lock.json` birleştirmede çakışırsa önce kaynak çakışmalarını çöz, sonra `deno task ids:check --update` çalıştırıp dosyayı yeniden ekle (README).
- Canlı testler yalnız sağlayıcının anahtarı ortamdaysa çalışır, yoksa atlanır.

## Bağlantılar

- Repo: https://github.com/monid-ai/monid
- Site ve araç kataloğu: https://monid.ai
- Geliştirme rehberi: repodaki `DEVELOPMENT.md`; agent'a verilecek yönerge: `AGENT.md`
- Issues: https://github.com/monid-ai/monid/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51 bölümü](../bolumler/2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=BwmwCLxhRsc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
