---
repo: Shubhamsaboo/awesome-llm-apps
url: https://github.com/Shubhamsaboo/awesome-llm-apps
lisans: Apache-2.0
surum: sürüm etiketi yok
readme_tarihi: 2026-12-08
dogrulama: denenmedi
bolum: 2026-W50-3
ozet: Klonlayıp çalıştırabileceğin 100'den fazla hazır yapay zekâ agent'ı, agent skill'i ve RAG uygulaması.
---

# awesome-llm-apps — kurulum ve ilk örnek

> **Bu belge, README'nin 8 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

awesome-llm-apps, 100'den fazla çalışan yapay zekâ örneğini tek repoda toplar: tek dosyalık başlangıç agent'ları, ekip hâlinde çalışan agent'lar, RAG uygulamaları, sesli agent'lar, agent skill'leri ve plugin'ler. Her biri ayrı klasörde. Claude, Gemini, GPT, DeepSeek, Llama, Qwen ve başka açık modellerle çalışan örnekler var. Lisansı Apache-2.0.

## Gereksinimler

- Örneklerin çoğu için Python ve `pip`; skill kurulumu için Node.js (`npx`) ve bir coding agent.
- README başlangıç agent'larının yalnız bir API anahtarıyla çalıştığını söylüyor; hangi anahtarın gerektiği örneğe göre değişir, ilgili klasöre bak. Bazı örneklerde yerel model seçeneği var.

## Kurulum

```bash
git clone https://github.com/Shubhamsaboo/awesome-llm-apps.git
cd awesome-llm-apps/starter_ai_agents/ai_travel_agent
pip install -r requirements.txt
```

Bu komutlar seyahat planlayan örneği hazırlar; başka bir örnek için onun klasörüne gir.

## İlk çalıştırma

```bash
streamlit run travel_agent.py
```

Coding agent'ına hazır bir skill eklemek istersen README'nin örneği, yarım kalan projelerini inceleyen Project Graveyard:

```bash
npx skills add https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/agent_skills/project-graveyard
```

Sonra agent'ına sor: "why do I never finish my side projects?"

## Sık takılınan yerler

- Örnekler birbirinden bağımsız ve kendi `requirements.txt` dosyaları var; her biri için ayrı bir Python sanal ortamı açmak karışıklığı önler (bu belgenin notu).
- API anahtarını koda yazma; ortam değişkeni ya da uygulamanın giriş alanını kullan (bu belgenin notu).

## Bağlantılar

- Repo: https://github.com/Shubhamsaboo/awesome-llm-apps
- Adım adım anlatımlar: https://www.theunwindai.com
- Issues: https://github.com/Shubhamsaboo/awesome-llm-apps/issues
- Video: Haftanın Popüler Repoları, 9–11 Aralık 2026 Cuma bölümü (listenin 6. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W50-3 bölümü](../bolumler/2026-W50-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=m2JY2KerDI4. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
