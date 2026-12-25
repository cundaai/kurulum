---
repo: Anil-matcha/open-skydive
url: https://github.com/Anil-matcha/open-skydive
lisans: MIT
surum: v0.1.4 (2026-12-18)
readme_tarihi: 2026-12-19
dogrulama: denenmedi
bolum: trend-short/t2026-12-24-2
ozet: Sesle ya da yazıyla verdiğin işi ekranı izleyip fare ve klavyeyi kullanarak yapan açık kaynak agent.
---

# Open Skydive — kurulum ve ilk örnek

> **Bu belge, README'nin 19 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Open Skydive, ne istediğini söylediğinde ya da yazdığında ekranı izleyip fare ve klavyeyi kullanarak işi yapan açık kaynak bir agent. OpenAI, Anthropic, Google, OpenRouter ya da DeepSeek API anahtarıyla, kendi makinende çalışan bir modelle ya da Codex ve Claude Code komut satırı araçları üzerinden var olan ChatGPT ya da Claude aboneliğinle çalışır. Geri alması zor işlerden (gönderme, silme, ödeme, kimlik bilgisi girme) önce sorar. Lisansı MIT.

## Gereksinimler

- README'nin kurulum bölümü macOS 14 ve üstü, Apple silicon içindir. Windows ve Linux istemcileri de var; README onlar için adım adım kurulum vermiyor, Releases sayfasına bak.
- Kaynaktan kurulum için Command Line Tools ve Python 3.11+ ya da `uv`. Xcode gerekmez.
- Bir model: API anahtarı, yerel model ya da oturum açılmış Codex CLI / Claude Code CLI.
- macOS izinleri: Screen Recording, Accessibility ve Input Monitoring.

## Kurulum

1. Son sürümden `OpenSkydive-macOS.dmg` dosyasını indir (https://github.com/Anil-matcha/open-skydive/releases/latest) ve uygulamayı Applications klasörüne sürükle.
2. Uygulama henüz Apple tarafından onaylanmadığı (notarized olmadığı) için macOS ilk açılışı engeller. README, System Settings → Privacy & Security bölümünden Open Anyway seçmeni söylüyor. Bu bir güvenlik uyarısını geçmek demektir: yalnız dosyayı reponun kendi Releases sayfasından indirdiysen ve projeye güveniyorsan yap.
3. Açılıştaki adımları izle: izinleri ver, modeli seç, deneme çalıştırmasını yap.

Kaynaktan (`<this repository>` yerine reponun adresini yaz):

```bash
git clone <this repository> && cd open-skydive
make app                  # brain in .venv plus the app bundle
open app/build/OpenSkydive.app
make demo                 # scripted dry run, no key needed
make doctor               # what is missing, in plain words
```

## İlk çalıştırma

Önce hiçbir şey yapmayan deneme kipiyle başla; `--live` gerçek girdi gönderir ve önce onay ister:

```bash
openskydive doctor                                       # permissions, keys, models
openskydive run --dry-run --text "open Safari and search for flights"
openskydive run --live --text "scroll down"              # real input; asks first
```

Uygulamada konuşma kısayolunu (varsayılan Control+Space) basılı tut, konuş ve bırak. Kipler: Dry-run yalnız ne yapacağını gösterir, Background imlecine dokunmadan başka bir uygulamada çalışır, Drive gerçek fare ve klavyeyi kullanır, Guide yalnız anlatır ve ekranda gösterir.

Modeli komut satırında `--provider vendor:model` ile seçersin: ChatGPT aboneliği için `chatgpt:`, Claude aboneliği için `claudecode:`, yerel model için `ollama:`, `lmstudio:` ya da `vllm:`.

## Sık takılınan yerler

- Durdurmak için Esc'e iki kez bas; fareye ya da klavyeye dokunmak duraklatır.
- Ekran görüntüleri seçtiğin model sağlayıcısına gider. Bunu istemiyorsan yerel model seç. README'ye göre parola alanları okunmaz ve gönderilmez.
- Neyin eksik olduğunu `openskydive doctor` yazar.
- Cihazda çalışan ses tanıma Python 3.12 ya da 3.13 ister; kaynaktan kurulumda ek paket gerekir: `pip install -e ".[local-stt]"`. macOS DMG'sinde hazır gelir.

## Bağlantılar

- Repo: https://github.com/Anil-matcha/open-skydive
- Sürümler: https://github.com/Anil-matcha/open-skydive/releases (son sürüm v0.1.4, 18 Aralık 2026)
- Güvenlik: https://github.com/Anil-matcha/open-skydive/blob/main/SECURITY.md
- Issues: https://github.com/Anil-matcha/open-skydive/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-24-2 videosu için hazırlandı: https://www.youtube.com/shorts/4Rj8FjGYTVU. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
