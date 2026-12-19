---
repo: yikart/AiToEarn
url: https://github.com/yikart/AiToEarn
lisans: MIT
surum: v2.5.0 (2026-06-24)
readme_tarihi: 2026-12-14
dogrulama: denenmedi
bolum: 2026-W51-3
ozet: İçerik üretip TikTok, YouTube, Instagram, X gibi platformlarda yayımlayan, etkileşimi yöneten ve içerikten gelir sağlamaya yardım eden yapay zekâ agent platformu.
---

# AiToEarn — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

Reponun ana README'si Çince; bu belge aynı tarihli İngilizce README'yi (README_EN.md) esas alır ve uluslararası sürümü (aitoearn.ai) öne koyar. Çin sürümü (aitoearn.cn) yalnız fark olan yerlerde anılır.

## Ne işe yarar

AiToEarn, tek kişilik şirketler, içerik üreticileri ve markalar için bir içerik pazarlama agent'ı. Dört işi var: içerikten para kazanma (markaların tanıtım görevlerini satışa, etkileşime ya da izlenmeye göre ödeme alarak yapma), tek tıkla 14'ten fazla platforma yayın ve takvimle planlama, tarayıcı eklentisiyle etkileşim (beğeni, takip, yorumlara yapay zekâ yanıtı, "link please" gibi satın alma sinyallerini yakalama) ve içerik üretimi (video ve görsel modellerini çağırıp toplu üretim). Desteklenen platformlar: TikTok, YouTube, Facebook, Instagram, Threads, X, Pinterest, LinkedIn; Çin tarafında Douyin, Xiaohongshu, Kuaishou, Bilibili, WeChat. Üç kullanım yolu var: web sitesi (kurulum yok), MCP ile kendi yapay zekâ asistanına bağlama ve Docker ile kendi sunucunda çalıştırma. Lisansı MIT.

## Gereksinimler

- Web sitesi yolu: yalnız bir tarayıcı ve aitoearn.ai hesabı.
- Asistan plugin'i ya da MCP yolu: MCP destekleyen bir yapay zekâ asistanı (README'de Codex, Claude Desktop, Cursor, DeepSeek Harness, Doubao, WorkBuddy) ve OAuth onayı ya da bir AiToEarn API anahtarı (Settings → API Key → Create).
- Kendi sunucunda çalıştırma: Docker (README: "3 commands, no manual database setup") ve başlatmadan önce ayarlanmış kimlik doğrulama anahtarları ile `JWT_SECRET` ortam değişkeni.
- README'deki rozete göre proje Node.js 20.18.x ile geliştiriliyor (Docker yolunda ayrıca kurman gerekmez).

## Kurulum

README üç yol veriyor; birini seç.

**1. Web sitesi (kurulum yok).** Uluslararası kullanıcılar için https://aitoearn.ai (Çin için https://aitoearn.cn). Kaydol, oturum aç; gerisi tarayıcıda.

**2. Yapay zekâ asistanına plugin olarak kurma.** README, kurulumu asistanına bir istem (prompt) göndererek yaptırıyor. Codex için uluslararası sürüm istemi, olduğu gibi:

```text
Install the AiToEarn International edition for my Codex. Run the installer at https://docs.aitoearn.ai/zh/use/installer-pack/source-selector.md with --client codex --edition ai and install the plugin from the returned marketplace_root. Verify that Codex has enabled aitoearn at https://aitoearn.ai/api/ai/agent/mcp, guide me through OAuth if needed, then list the available publishing channels.
```

Türkçesi: Codex'e uluslararası sürümün kurucusunu çalıştırmasını, plugin'i kurmasını, bağlantıyı doğrulamasını, gerekirse OAuth onayında sana yol göstermesini ve yayın kanallarını listelemesini söylüyorsun.

Ayrı paketi olmayan öbür asistanlar (README'de "Other AI assistants"; ortak skill'i kullanırlar) için uluslararası sürüm istemi:

```text
Run the installer at https://docs.aitoearn.ai/zh/use/installer-pack/source-selector.md with --client generic --edition ai, then follow the returned instructions to install the shared skill, connect to aitoearn.ai, and list publishing channels after authorization.
```

Doubao ve DeepSeek Harness için ayrı istemler README'de; WorkBuddy'de kurulum yok, "Experts" sayfasında `aitoearn` aranıp "自媒体运营增长变现专家" (Türkçesi: "sosyal medya işletme, büyüme ve gelir uzmanı") açılıyor. Varsayılan site Çin sürümü olduğu için yeni kurulumda istemin "International" olanını seç. Asistanında skill yükleme yoksa `skills/aitoearn/SKILL.md` dosyasını sohbete ekleyebilirsin; taslak ve plan işleri sohbette çalışır, ama AiToEarn araçlarını çağırmak MCP ve OAuth onayı ister.

**3. MCP ile elle bağlama.** Önce bir API anahtarı al (Settings → API Key → Create). Claude Desktop'ta `claude_desktop_config.json` dosyasına README'deki bloğu ekle; anahtarı kendi anahtarınla değiştir:

```json
{
  "mcpServers": {
    "aitoearn": {
      "type": "http",
      "url": "https://aitoearn.ai/api/unified/mcp",
      "headers": {
        "x-api-key": "<API_ANAHTARI>"
      }
    }
  }
}
```

Cursor ve öbür asistanlarda MCP ayarına adres olarak `https://aitoearn.ai/api/unified/mcp`, başlık olarak `x-api-key: <API_ANAHTARI>` yazılır (SSE adresi `https://aitoearn.ai/api/unified/sse`). Kendi sunucunda çalıştırıyorsan `aitoearn.ai` yerine kendi adresini (örneğin `localhost:8080`) yaz.

**4. Docker ile kendi sunucunda.** README'deki üç komut:

```bash
git clone https://github.com/yikart/AiToEarn.git
cd AiToEarn
# Configure the required authentication secrets and export JWT_SECRET as described in DOCKER_DEPLOYMENT_EN.md.
docker compose up -d
```

Açıklama satırının Türkçesi: başlatmadan önce gerekli kimlik doğrulama anahtarlarını ayarla ve `JWT_SECRET` değişkenini dışa aktar. Sonra http://localhost:8080 adresini aç. README, Douyin, Xiaohongshu, TikTok gibi platformların OAuth onayını kendi geliştirici hesabını açmadan yapabilmek için Relay ayarını "strongly recommended" diye öneriyor; Relay, yapay zekâ model sağlayıcıları, üretim ayarı ve depolama için tam rehber https://docs.aitoearn.ai/en/use/installer adresinde.

## İlk çalıştırma

README'nin ilk örneği web sitesi yolu için: aitoearn.ai'de kaydolup oturum açtıktan sonra aşağıdaki istemi sohbet kutusuna yapıştırıp gönder, konuyu kendi konunla değiştir. Yapay zekâ metni yazar, görselleri üretir ve yayımlar.

```text
Create a TikTok post about "making pour-over coffee at home on weekends" for me, with a short engaging script and matching visuals, then publish it to my TikTok account.
```

Türkçesi: "hafta sonu evde filtre kahve demleme" konusunda kısa bir senaryo ve uygun görsellerle TikTok gönderisi hazırla ve TikTok hesabımda yayımla. Bu istem gerçekten yayın yapar; önce yayın kanalını (TikTok hesabını) bağlamış olman gerekir. Asistan plugin'i yolunda kurulum isteminin son adımı zaten yayın kanallarını listelemek; kanalları gördüğünde bağlantı çalışıyor demektir.

## Sık takılınan yerler

- MCP adresi API anahtarının ortamıyla aynı olmalı: uluslararası anahtar aitoearn.ai adresiyle, Çin anahtarı aitoearn.cn adresiyle. Uyuşmazsa `401` döner (README).
- İki sitenin onayı ayrı. Kurulu asistanı uluslararası sürüme geçirmek için README'deki "China → International" istemi kullanılır; yalnız `https://aitoearn.ai/api/ai/agent/mcp` bağlantısı açık bırakılır (README).
- README'deki Docker komutunun açıklaması DOCKER_DEPLOYMENT_EN.md dosyasına gönderiyor; 18 Aralık 2026'da bu dosya repoda görünmüyordu. Ayrıntılar için çevrimiçi Docker rehberine bak. `docker-compose.yml`, `JWT_SECRET` tanımlı değilse başlamaz.
- Proje dışarıdan pull request kabul etmiyor; sorunlar ve öneriler GitHub Issues'a yazılır (README).

## Bağlantılar

- Repo: https://github.com/yikart/AiToEarn · İngilizce README: https://github.com/yikart/AiToEarn/blob/main/README_EN.md
- Site: https://aitoearn.ai (uluslararası) · https://aitoearn.cn (Çin)
- Belgeler: https://docs.aitoearn.ai/en/home · Asistan kurulum rehberi: https://docs.aitoearn.ai/en/use/installer-pack · Docker rehberi: https://docs.aitoearn.ai/en/use/installer · API anahtarı: https://docs.aitoearn.ai/en/use/api-key
- Sürümler: https://github.com/yikart/AiToEarn/releases (son sürüm v2.5.0, 24 Haziran 2026)
- Issues: https://github.com/yikart/AiToEarn/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51-3 bölümü](../bolumler/2026-W51-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=8n7nA_wZIxs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
