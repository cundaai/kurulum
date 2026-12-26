---
repo: pydantic/monty
url: https://github.com/pydantic/monty
lisans: MIT
surum: v1.7.0 (2026-11-24)
readme_tarihi: 2026-12-09
dogrulama: denenmedi
bolum: 2026-W52-3
ozet: Yapay zekânın yazdığı Python kodunu, bilgisayarına dokunamadan çalıştıran, Rust ile yazılmış küçük Python sandbox'ı.
---

# Monty — kurulum ve ilk örnek

> **Bu belge, README'nin 9 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Monty, bir dil modelinin yazdığı Python kodunu güvenle çalıştırmak için yapılmış bir Python sandbox'ı. Sandbox'ın içinde dosya sistemi, ortam değişkenleri ve ağ yok; kod dışarıya yalnız senin verdiğin fonksiyonlar ve bağladığın klasörler üzerinden ulaşabiliyor. README'ye göre hazır bir havuzdan yeni sandbox 1 milisaniyenin altında açılıyor. Python, JavaScript/TypeScript ve Rust'tan kullanılıyor. İki biçimi var: paket olarak kurduğun MIT lisanslı açık kaynak sürüm ve Pydantic Logfire'da barındırılan Agent Sandboxes. Bu belge açık kaynak sürümü anlatıyor.

## Gereksinimler

- Kullanacağın dile göre: Python ve `uv`, ya da Node.js ve `npm`, ya da Rust ve `cargo`.
- README en düşük sürüm numaralarını yazmıyor; belgelerdeki başlangıç sayfalarına bak.

## Kurulum

```bash
uv add pydantic-monty        # Python
npm install @pydantic/monty  # JavaScript / TypeScript
cargo add monty              # Rust
```

Üçünden yalnız kullandığın dilin satırını çalıştır.

## İlk çalıştırma

README'nin Python örneği. `code` metni, modele "bir çikolata bir ampulü kaç saat yakar" diye sorulduğunda yazdığı kod:

```python
from pydantic_monty import Monty

code = """
kcal = nutrition('chocolate bar')['kcal']
hours = kcal * 4184 / (bulb_watts * 3600)
print(f'a chocolate bar powers a {bulb_watts} W bulb for {hours:.1f} hours')
"""

with Monty() as pool:
    with pool.checkout() as session:
        session.feed_run(
            code,
            inputs={'bulb_watts': 10},
            external_lookup={'nutrition': lambda food: {'kcal': 230}},
        )
        #> a chocolate bar powers a 10 W bulb for 26.7 hours
```

`nutrition` fonksiyonu senin tarafında çalışıyor; sandbox yalnız dönen değeri görüyor.

## Sık takılınan yerler

- Monty Python'un tamamını değil bir alt kümesini destekliyor. Hangi özelliklerin çalıştığı belgelerin "limitations" sayfasında.
- Sandbox'a verdiğin her fonksiyon dışarıya açılan bir kapıdır; yalnız gerekeni ver.

## Bağlantılar

- Repo: https://github.com/pydantic/monty
- Belgeler: https://pydantic.dev/docs/monty/ · Python başlangıç: https://pydantic.dev/docs/monty/quickstart/python/
- Desteklenen Python alt kümesi: https://pydantic.dev/docs/monty/limitations/
- Güvenlik modeli: https://pydantic.dev/docs/monty/concepts/security/
- Sürümler: https://github.com/pydantic/monty/releases (son sürüm v1.7.0, 24 Kasım 2026)
- Issues: https://github.com/pydantic/monty/issues
- Video: Haftanın Popüler Repoları, 23–25 Aralık 2026 bölümü (listenin 3. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-3 bölümü](../bolumler/2026-W52-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=fX9iKjDZyYU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
