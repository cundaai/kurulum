---
repo: pydantic/pydantic
url: https://github.com/pydantic/pydantic
lisans: MIT
surum: v2.14.4 (2026-11-19)
readme_tarihi: 2026-12-13
dogrulama: denenmedi
bolum: 2026-W52-3
ozet: Python'da gelen verinin beklediğin biçimde olup olmadığını tip bildirimleriyle denetleyen ve doğru türe çeviren kütüphane.
---

# Pydantic — kurulum ve ilk örnek

> **Bu belge, README'nin 13 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

README iki kurulum komutu veriyor; `uv` komutu ve ek paketler reponun docs/install.md belgesinden (25 Aralık 2026'da okundu).

## Ne işe yarar

Pydantic, Python'da veri doğrulama kütüphanesi. Verinin nasıl görünmesi gerektiğini normal Python tip bildirimleriyle bir sınıfta yazıyorsun; dışarıdan gelen veriyi (bir API yanıtı, bir form, bir ayar dosyası) bu sınıfa verince denetliyor, uygunsa doğru türe çeviriyor, değilse nerede sorun olduğunu söyleyen bir hata veriyor. Doğrulama çekirdeği Rust ile yazılmış. Lisansı MIT.

## Gereksinimler

- Python 3.11 ya da üstü (install belgesi).
- pip, uv ya da conda.

## Kurulum

README'deki komutlardan biri:

```bash
pip install -U pydantic
```

```bash
conda install pydantic -c conda-forge
```

uv ile:

```bash
uv add pydantic
```

E-posta doğrulaması gibi ek özellikler için:

```bash
pip install 'pydantic[email]'
```

## İlk çalıştırma

README'nin örneği. Bir dosyaya yazıp Python ile çalıştır:

```python
from datetime import datetime
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str = 'John Doe'
    signup_ts: datetime | None = None
    friends: list[int] = []

external_data = {'id': '123', 'signup_ts': '2017-06-01 12:22', 'friends': [1, '2', b'3']}
user = User(**external_data)
print(user)
#> User id=123 name='John Doe' signup_ts=datetime.datetime(2017, 6, 1, 12, 22) friends=[1, 2, 3]
print(user.id)
#> 123
```

Metin olarak gelen `'123'` sayıya, tarih metni de tarihe çevriliyor.

## Sık takılınan yerler

- Pydantic 2, sürüm 1'e göre baştan yazıldı ve bazı kullanımlar değişti. Eski kodu adım adım taşımak için sürüm 1 paketin içinde geliyor: `from pydantic import v1 as pydantic_v1`.
- README Pydantic Logfire'ı da tanıtıyor; o ayrı bir izleme platformu, kütüphaneyi kullanmak için gerekmiyor.

## Bağlantılar

- Repo: https://github.com/pydantic/pydantic
- Belgeler: https://pydantic.dev/docs/validation/latest/get-started/ · Kurulum: https://pydantic.dev/docs/validation/latest/get-started/install/
- Sürümler: https://github.com/pydantic/pydantic/releases (son sürüm v2.14.4, 19 Kasım 2026)
- Issues: https://github.com/pydantic/pydantic/issues
- Video: Haftanın Popüler Repoları, 23–25 Aralık 2026 bölümü (listenin 6. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W52-3 bölümü](../bolumler/2026-W52-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=fX9iKjDZyYU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
