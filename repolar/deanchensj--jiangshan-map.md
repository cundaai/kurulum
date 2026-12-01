---
repo: DeanChensj/jiangshan-map
url: https://github.com/DeanChensj/jiangshan-map
lisans: GPL-3.0
surum: v1.5.0 (2026-11-27)
readme_tarihi: 2026-11-25
dogrulama: denenmedi
bolum: 2026-W48
ozet: Çin tarihini MÖ 403'ten bugüne 18 dönem ve 200'den fazla sınır haritasıyla zaman çizelgesinde gezdiren, şehirlerin eski adlarını ve şiir rotalarını gösteren etkileşimli tarih atlası.
---

# jiangshan-map — kurulum ve ilk örnek

> **Bu belge, README'nin 25 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Jiangshan Map (江山时序, "Chronicles of the Realm"), Savaşan Devletler döneminden (MÖ 403) bugüne 2.400 yılı aşkın Çin tarihini tek bir etkileşimli haritada toplar. Zaman çizelgesini sürükledikçe devletlerin sınırları değişir; 18 dönem, 200'den fazla sınır ve il haritası, antik şehirler, dağ geçitleri, savaş ve şiir mekânları, hükümdarlar ve dönem adları haritada görünür. Bir şehre tıklayınca o yerin 2.400 yıl boyunca taşıdığı adları ve orada yaşanan olayları gösteren kart açılır. Tarihî kişilerin hayat rotalarını izleme, paylaşılabilir bağlantılar, sayfaya gömme (iframe) ve "haritada bul" oyunu da var. Arayüz İngilizce, Çince ve Japonca.

Agent'lar için de hazır: koordinat vermeden yalnız `year` ve `place` ile haritayı açan bir URL biçimi, bağımlılıksız yerel bir MCP sunucusu (`scripts/mcp_server.js`), bir agent skill'i ve ekran görüntüsü alan bir CLI. Kod ve projenin ürettiği veriler GPL-3.0; il düzeyindeki sınırlar CHGIS'ten türetildiği için GPL değildir, yalnız akademik ve ticari olmayan kullanım içindir.

## Gereksinimler

- Kurmadan denemek için yalnız tarayıcı: https://deanchen.me/jiangshan-map/?lang=en
- Yerelde çalıştırmak için README'ye göre bağımlılık ya da derleme adımı yok; herhangi bir statik HTTP sunucusu yeter (örnekte Python 3).
- Docker yolu için Docker ve Docker Compose.
- MCP sunucusu ve yardımcı script'ler için Node.js; CLI ile ekran görüntüsü için Python 3.

## Kurulum

Yerelde, klonlayıp statik sunucuyla:

```bash
git clone https://github.com/DeanChensj/jiangshan-map.git
cd jiangshan-map
python3 -m http.server 8000
```

Sonra tarayıcıda `http://localhost:8000` adresini aç. `topics/` altındaki konu sayfaları yayına alınırken üretilir; bunları yerelde gezmek istersen önce `node scripts/build_seo_topics.js --html-only` çalıştır.

Docker Compose ile:

```bash
docker compose up -d --build
```

Sonra `http://localhost:8008` adresini aç (`8008:80` port eşlemesi `docker-compose.yml` içinde). Başka bir port için bu dosyadaki `ports` eşlemesini değiştirip `docker compose up -d` komutunu yeniden çalıştır. Compose olmadan: `docker build -t jiangshan-map:latest .` ve ardından `docker run -d -p 8008:80 --name jiangshan-map jiangshan-map:latest`. İmaj yerelde derlenir, herhangi bir registry'de yayımlanmıyor.

## İlk çalıştırma

Haritayı açtıktan sonra zaman çizelgesini sürükle ya da `Space` ile otomatik oynat; `←` / `→` önceki ve sonraki döneme atlar. `/` ya da `Cmd/Ctrl + K` arama kutusunu açar (kişi, şehir, hükümdar, dönem adı, geçit). Bir şehre tıklayınca o yerin tarihçe kartı açılır.

Adres çubuğuna parametre ekleyerek belirli bir ana gidebilirsin; README'deki örnekler:

- Kızıl Uçurumlar Savaşı: `?year=208&place=赤壁&lang=en`
- Su Shi'nin yıllara yayılan sürgün rotası: `?year=1079,1080,1094,1097&place=湖州,黄州,惠州,儋州&lang=en`
- Zhang Qian'ın hayat rotası: `?person=zhangqian&lang=en`

Bir agent'a bağlamak için MCP sunucusunu Claude Desktop, Cursor, Windsurf ya da Gemini CLI'ın `mcpServers` ayarına ekle (yolu kendi klasörünle değiştir):

```json
{
  "mcpServers": {
    "jiangshan-atlas": {
      "command": "node",
      "args": ["/absolute/path/to/jiangshan-map/scripts/mcp_server.js"]
    }
  }
}
```

Sunucu üç araç sunar: `inspect_place`, `inspect_person` ve `search_atlas`. Komut satırından ekran görüntüsü almak için README'deki örnek:

```bash
python3 skills/jiangshan-atlas/scripts/jiangshan.py --year 819 --place 蓝关 --out /tmp/languan_819.png
```

## Sık takılınan yerler

- `topics/` sayfaları depoda hazır değil; yerelde `/topics/` boş görünürse önce `node scripts/build_seo_topics.js --html-only` gerekir (README).
- GeoJSON dışa aktarımı (`node scripts/export_geojson.js`) il katmanını varsayılan olarak dışarıda bırakır; `--with-prefectures` ile eklenen CHGIS katmanı yalnız yerel, akademik ve ticari olmayan kullanım içindir, yayımlanmamalı (README).
- Tarihî sınırlar yaklaşık şemalardır, ölçülmüş sınır olarak kaynak gösterilmemeli (README).
- WeChat, Zhihu ve Xiaohongshu iframe kabul etmez; oralarda düz bağlantı paylaşılır (README).
- Kendi kopyanı yayımlarsan README, Fork düğmesiyle çatallamayı, ana projeye bağlantıyı korumayı ve resmî site olmadığını belirtmeyi istiyor.

## Bağlantılar

- Repo: https://github.com/DeanChensj/jiangshan-map
- Canlı demo (İngilizce arayüz): https://deanchen.me/jiangshan-map/?lang=en
- Konu rehberleri (Çince): https://deanchen.me/jiangshan-map/topics/
- Agent'lar için: llms.txt · scripts/mcp_server.js · skills/jiangshan-atlas/SKILL.md
- Katkı: CONTRIBUTING.md · veri hatası bildirimi: https://github.com/DeanChensj/jiangshan-map/issues/new?template=data-error.yml
- Sürümler: https://github.com/DeanChensj/jiangshan-map/releases (son sürüm v1.5.0, 27 Kasım 2026)
- Issues: https://github.com/DeanChensj/jiangshan-map/issues
- Video: Haftanın Popüler Repoları, 23–29 Kasım 2026 bölümü (listenin 4. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W48 bölümü](../bolumler/2026-W48.md) videosu için hazırlandı: https://www.youtube.com/watch?v=qD5hwLwbUyM. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
