---
repo: future-agi/future-agi
url: https://github.com/future-agi/future-agi
lisans: Apache-2.0
surum: v1.68.0 (2026-12-16)
readme_tarihi: 2026-12-14
dogrulama: denenmedi
bolum: 2026-W51
ozet: AI agent'larının her çalışmasını kaydeden, puanlayan, sahte kullanıcılarla deneyen ve düzeltmeyi yayına çıkmadan kanıtlayan, kendi sunucunda da çalışan açık kaynak platform.
---

# Future AGI — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Future AGI, bir AI agent'ının etrafında döngü kuran açık kaynak bir platformdur. README'deki beş adım: agent'ın her çalışmasını adım adım kaydeder (tracing), her çalışmayı puanlar ve neden geçip kaldığını gösterir (evals), agent'ı sahte kullanıcılarla bir test ortamında dener (simulation), hataları düzelten değişikliği bulup yayına çıkmadan kanıtlar, canlı trafiği gateway ve guardrail'lerle korur. Yanında prompt yönetimi, agent playground, bilgi tabanı ve MCP sunucusu var. Bulutta ücretsiz başlanabilir ya da Docker ile kendi makinende çalışır. Lisansı Apache-2.0; README'ye göre panel içindeki Falcon AI agent'ı yalnız bulutta ya da Enterprise lisansıyla çalışır.

## Gereksinimler

- Kendi makinende çalıştırmak için Docker (Compose v2.24+), Docker'a en az 2 vCPU ve 4 GB bellek; Windows'ta PowerShell.
- İlk örnek için Python, `pip` ve bir OpenAI anahtarı (README'nin örneği OpenAI çağrısını izler).
- Ya da kurulum yerine ücretsiz Future AGI Cloud hesabı.

## Kurulum

Kendi makinende (README):

```bash
git clone https://github.com/future-agi/future-agi.git
cd future-agi
./bin/install          # Windows (PowerShell): .\bin\install.ps1
```

Kurucu bu kurulumun gizli değerlerini `.env` dosyasına yazar, ilk yönetici hesabını sorar, imajları çeker (yaklaşık 800 MB) ve ilk açılış veritabanı göçlerini çalıştırır: README'ye göre genellikle 10–15 dakika, en düşük donanımda 20 dakikaya kadar. Bitince http://localhost:3000 adresinden giriş yap.

Bulutta: https://app.futureagi.com adresinden ücretsiz hesap aç.

Her iki durumda da yan menüde **Keys** → **Add API Key** ile API anahtarını ve gizli anahtarı oluştur; pencereyi kapatmadan kopyala.

## İlk çalıştırma

1. SDK'yı kur ve anahtarları ver. Kendi kurulumunda (README):

```bash
pip install -U "fi-instrumentation-otel>=1.5.0" traceai-openai openai
export FI_API_KEY="<your API key>" FI_SECRET_KEY="<your secret key>" FI_PROJECT_NAME="my-agent"
export OPENAI_API_KEY="<your OpenAI key>"
export FI_BASE_URL="http://localhost:8000" FI_TRACES_URL="http://localhost:4318"
```

   Bulutta son satır gerekmez (varsayılan adres `https://api.futureagi.com`). Kendi kurulumunda uygulamadaki SDK örnekleri doğru `FI_BASE_URL` ve `FI_TRACES_URL` değerlerini gösterir; kurucu bir portu değiştirdiyse onları kullan.

2. Uygulamanı otomatik izlemeyle çalıştır. Kodda izleme satırı gerekmez; README'nin örneği düz bir OpenAI çağrısı (`app.py`):

```python
# app.py: plain OpenAI code, nothing added
from openai import OpenAI

response = OpenAI().chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Plan a three-step onboarding email."}],
)
print(response.choices[0].message.content)
```

```bash
fi-instrument python app.py      # also works with uvicorn, celery and other commands
```

3. Yan menüde **Tracing**'i aç ve `my-agent` projesini seç: çağrının girdisini, çıktısını, token sayısını ve süresini görürsün. Sonraki adım README'ye göre bir eval ile puanlamak ya da agent için test ortamı kurmak.

## Sık takılınan yerler

- İlk kurulum uzun sürer (10–20 dakika); kurucu bitmeden giriş sayfası açılmayabilir (README).
- Falcon AI özelliği kendi kurulumunda Enterprise lisans anahtarı ister (README).

## Bağlantılar

- Repo: https://github.com/future-agi/future-agi
- Site: https://futureagi.com · Belgeler: https://docs.futureagi.com
- SDK'lar: https://github.com/future-agi/traceAI
- Sürümler: https://github.com/future-agi/future-agi/releases (son sürüm v1.68.0, 16 Aralık 2026)
- Issues: https://github.com/future-agi/future-agi/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W51 bölümü](../bolumler/2026-W51.md) videosu için hazırlandı: https://www.youtube.com/watch?v=BwmwCLxhRsc. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
