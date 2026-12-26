---
repo: mlflow/mlflow
url: https://github.com/mlflow/mlflow
lisans: Apache-2.0
surum: v3.19.0 (2026-12-21)
readme_tarihi: 2026-12-14
dogrulama: denenmedi
bolum: 2026-W52-3
ozet: Yapay zekâ uygulamalarının ve makine öğrenmesi modellerinin ne yaptığını kaydeden, ölçen ve izleyen açık kaynak platform.
---

# MLflow — kurulum ve ilk örnek

> **Bu belge, README'nin 14 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README'deki üç adım aşağıda; pip ile kurulum reponun belgelerindeki Tracing Quickstart sayfasından (25 Aralık 2026'da okundu).

## Ne işe yarar

MLflow, agent'lar, dil modeli uygulamaları ve makine öğrenmesi modelleri için bir geliştirme platformu. Uygulamanın modele ne sorduğunu, ne yanıt aldığını ve ne kadar sürdüğünü adım adım kaydediyor; yanıtları 50'den fazla hazır ölçüt ve model hakemiyle değerlendiriyor; prompt sürümlerini tutuyor. AI Gateway bölümü farklı model sağlayıcılarını tek adresten kullandırıyor. Klasik tarafta deney takibi, model kaydı ve modeli yayına alma araçları var. Tamamını kendi sunucunda çalıştırabiliyorsun. Lisansı Apache-2.0.

## Gereksinimler

- `uvx` komutu için `uv`, ya da pip ile kurmak için Python 3.11 ya da üstü.
- Aşağıdaki örnek için bir OpenAI API anahtarı. Başka sağlayıcılar da destekleniyor.

## Kurulum

README'deki yol, sunucuyu kurmadan çalıştırır:

```bash
uvx mlflow server
```

pip ile (Quickstart sayfası):

```bash
pip install --upgrade mlflow
mlflow server
```

## İlk çalıştırma

1. Sunucu çalışırken tarayıcıda `http://localhost:5000` adresini aç.
2. Python kodunun başında kaydı aç:

```python
import mlflow

mlflow.set_tracking_uri("http://localhost:5000")
mlflow.openai.autolog()
```

3. Kodunu her zamanki gibi çalıştır (`OPENAI_API_KEY` ortam değişkeninde `<API_ANAHTARI>` tanımlı olmalı):

```python
from openai import OpenAI

client = OpenAI()
client.responses.create(
    model="gpt-5.4-mini",
    input="Hello!",
)
```

4. Çağrının kaydını MLflow arayüzünde gör.

README bir de kurulum sihirbazı veriyor: Claude Code, Codex ya da OpenCode kuruluyken projenin Git klasöründe çalışıyor ve kaydı koduna coding agent'ına ekletiyor. İnternetten inen bir script çalıştırdığı için önce içeriğine bakman iyi olur:

```bash
curl -LsSf https://mlflow.org/wizard/setup.sh | sh
```

## Sık takılınan yerler

- Kayıtlarda prompt'lar ve yanıtlar da saklanır. Kişisel veri işliyorsan sunucuyu ağa açmadan önce kimlerin erişebileceğini belirle.

## Bağlantılar

- Repo: https://github.com/mlflow/mlflow
- Belgeler: https://mlflow.org/docs/latest · Tracing Quickstart: https://mlflow.org/docs/latest/genai/tracing/quickstart/
- Kendi sunucunda çalıştırma: https://mlflow.org/docs/latest/self-hosting/
- Sürümler: https://github.com/mlflow/mlflow/releases (son sürüm v3.19.0, 21 Aralık 2026)
- Issues: https://github.com/mlflow/mlflow/issues
- Video: Haftanın Popüler Repoları, 23–25 Aralık 2026 bölümü (listenin 10. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-3 bölümü](../bolumler/2026-W52-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=fX9iKjDZyYU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
