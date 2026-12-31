---
repo: usestrix/strix
url: https://github.com/usestrix/strix
lisans: Apache-2.0
surum: v1.8.1 (2026-12-11)
readme_tarihi: 2026-10-26
dogrulama: denenmedi
bolum: trend-short/t2026-12-30-9
ozet: Kendi uygulamandaki güvenlik açıklarını arayan, kanıtlayan ve düzeltme öneren AI sızma testi aracı.
---

# Strix — kurulum ve ilk örnek

> **Bu belge, README'nin 26 Ekim 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Strix, uygulamanı çalıştırıp güvenlik açığı arayan AI agent'larıdır. Bulduğu açığı çalışan bir örnekle doğrular, düzeltme yolu ve rapor verir. Yerel kod klasörüne, GitHub reposuna ya da çalışan bir siteye yöneltilebilir; GitHub Actions'ta pull request'leri de tarar. Lisansı Apache-2.0.

**Yalnız izinli kullanım:** README, aracı yalnız kendi sistemlerinde ya da açık, yazılı iznin olan sistemlerde çalıştırmanı ve kararlaştırılan kapsamda kalmanı istiyor. İzinsiz test çoğu ülkede suçtur; sorumluluk kullanandadır.

## Gereksinimler

- Çalışan Docker.
- Desteklenen bir sağlayıcıdan model API anahtarı (OpenAI, Anthropic, Google ve başkaları) ya da ChatGPT Plus/Pro aboneliği. Bazı modeller ayrıca siber güvenlik erişim onayı ister; liste README'de.

## Kurulum

```bash
# Install Strix
curl -sSL https://strix.ai/install | bash
```

Güncellemek için:

```bash
strix --update
```

## İlk çalıştırma

1. Modelini ve anahtarını tanımla:

```bash
export STRIX_LLM="vercel_ai_gateway/zai/glm-5.3"   # Vercel AI Gateway
# export STRIX_LLM="openrouter/z-ai/glm-5.3"       # OpenRouter
export LLM_API_KEY="<API_ANAHTARI>"
```

2. Kendi projenin klasörünü tara:

```bash
strix --target ./app-directory
```

İlk çalıştırmada sandbox Docker imajı iner. Sonuçlar `strix_runs/<run-name>` klasörüne yazılır.

3. Etkileşimsiz çalıştırmak için (sunucu ve otomatik işler; adres kendi siten olmalı):

```bash
strix -n --target https://your-app.com
```

API anahtarı yerine ChatGPT aboneliğiyle:

```bash
strix auth login chatgpt             # sign in with your ChatGPT account
export STRIX_LLM="chatgpt/gpt-5.4"   # chatgpt/<model> runs on the subscription
```

## Sık takılınan yerler

- Strix hedefe gerçekten saldırı dener. README'nin izin uyarısına ek olarak bizim önerimiz: önce canlı sistemde değil, deneme ortamında çalıştır.
- Etkileşimsiz kipte açık bulunursa komut sıfırdan farklı kodla çıkar; CI'da bu işi durdurur.
- Ayarlar `~/.strix/cli-config.json` dosyasına kaydedilir.
- pipx, uv ya da pip ile kurduysan `strix --update` sana uygun güncelleme komutunu yazar.

## Bağlantılar

- Repo: https://github.com/usestrix/strix
- Belgeler: https://docs.strix.ai · Hızlı başlangıç: https://docs.strix.ai/quickstart
- CLI seçenekleri: https://docs.strix.ai/usage/cli
- Issues: https://github.com/usestrix/strix/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-30-9 videosu için hazırlandı: https://www.youtube.com/shorts/Fh0Nis7pL3k. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
