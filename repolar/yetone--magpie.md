---
repo: yetone/magpie
url: https://github.com/yetone/magpie
lisans: MIT
surum: v0.1.5863 (2026-12-07)
readme_tarihi: 2026-12-06
dogrulama: denenmedi
bolum: trend-short/t2026-12-07-4
ozet: Claude, ChatGPT, Copilot gibi ödediğin bütün abonelikleri ve API anahtarlarını tek havuzda toplayıp Claude Code, Codex gibi her agent'ın kullanmasını sağlayan, kota bitince sıradakine geçen yerel gateway ve uygulama.
---

# magpie — kurulum ve ilk örnek

> **Bu belge, README'nin 6 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

Her coding agent modelini kendi dosyasında, kendi biçiminde, kendi anahtarı ve adresiyle tutar; bir aboneliği yalnız aldığın agent'ta kullanabilirsin. magpie bunları tek bir uygulamanın ve bilgisayarında çalışan tek bir gateway'in (`127.0.0.1:3425`) arkasına toplar. README'ye göre:

- **Bütün planlar tek havuzda:** oturum açtığın Claude, ChatGPT, Copilot, Gemini ya da Grok planı; anahtarla satılan coding planları (GLM, Kimi Code ve diğerleri); kullandıkça öde anahtarları ve yerel modeller. Her agent hepsini kullanabilir; örneğin Claude Code'u ChatGPT planınla, Codex'i Claude planınla çalıştırırsın.
- **Her agent için tek listeden model seçimi:** magpie agent'ın kendi ayar dosyasında yalnız ilgili anahtarı değiştirir; yorumlar, sıra ve biçim korunur.
- **Kota bitince devam:** bir sağlayıcının sıradaki hesabı devralır; routing group başka bir modele ya da sağlayıcıya geçer, agent hatayı görmez. Tek hesap ve grup yoksa hata agent'a ulaşır.
- **Gizlilik maskeleme** (varsayılan kapalı): açınca istemdeki anahtar, parola, e-posta gibi değerler bilgisayarından çıkmadan yer tutucuyla değiştirilir, yanıtta geri konur.

Ayrıca kullanım ve maliyet sayfası (token, kota, oturumlar), profiller, eklentiler (plugin), yerel ağda paylaşım, Docker ile sunucuda çalıştırma ve web araması gibi araçlar var. Desteklenen agent listesi uzun: Claude Code, Claude Desktop, Codex, Gemini CLI, OpenCode, Cursor CLI, Copilot CLI, Zed, Cline, T3 Code ve daha fazlası. Base URL alan başka her araç da gateway'i kullanabilir.

README'ye göre magpie birden fazla agent, sağlayıcı ya da hesap kullanan için; tek agent'ı kendi satıcısının planıyla kullanıyorsan gerek yok. Lisansı MIT.

## Gereksinimler

- macOS, Windows ya da Linux (menü çubuğu uygulaması, pencere, TUI, web arayüzü ve CLI); ayrıca Docker ve Termux.
- En az bir sağlayıcı: oturum açılmış bir abonelik (örneğin Claude Code ya da Codex'te açık oturum) ya da bir API anahtarı.
- Kullanacağın agent'ların bilgisayarında kurulu olması; magpie yalnız kurulu agent'ları gösterir.
- Linux'ta masaüstü uygulaması için WebKitGTK 4.1 (yoksa kurulum betiği paket yöneticisiyle kurar, sudo parolası sorar).
- Eklentiler için Bun (bir eklenti ilk gerektiğinde kendiliğinden indirilir).

## Kurulum

Uygulamayı https://usemagpie.ai adresinden indir ya da README'deki komutu çalıştır:

```sh
curl -fsSL https://usemagpie.ai/install.sh | sh
```

README'nin notları:

- Mac sürümleri imzalı ve notarize; her sürüm dosyası GitHub Actions build attestation taşır (`gh attestation verify <file> -R yetone/magpie-releases`) ve her sürüm kendini günceller.
- Linux'ta betik masaüstü uygulamasını kurar; masaüstü yoksa ya da soru sorulacak terminal yoksa terminal sürümünü kurar. `--gui` ya da `--tui` ile seçebilirsin. Güvenlik duvarı arkasındaysan `--proxy` ya da `--mirror`.
- Nix ile: `nix profile install github:yetone/magpie-releases` (terminal sürümü için `#magpie-cli`; Linux ve Apple silicon Mac).
- Go ile: `go install github.com/yetone/magpie@latest`. Docker imajı için https://usemagpie.ai/docs/docker.
- Kaldırmak için: `curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --uninstall`. README'ye göre agent'larını eski hâline getirir, sonra betiğin kurduklarını kaldırır; `~/.config/magpie` içindeki ayarların, `--purge` eklemezsen kalır.

## İlk çalıştırma

README'nin üç adımı:

1. magpie'yi kur (yukarıda).
2. Sağlayıcı ekle: magpie'yi aç, **Providers → Add provider**'a git. Bir hazır ayar (preset) seçip anahtarını yapıştır ya da bir abonelikle oturum aç.
3. **Agents** sayfasında her agent için model seç. Yeni bir oturum başlattığında agent yeni modelle çalışır.

Aynı işleri terminalden de yapabilirsin. README'deki örneklerden bazıları (`<API_ANAHTARI>` yerine kendi anahtarını yaz):

```sh
magpie provider add deepseek <API_ANAHTARI>     # a preset needs only the key
magpie claude deepseek/deepseek-v4-pro          # Claude Code on DeepSeek
magpie codex moonshot/kimi-k2.5                 # Codex on Kimi
magpie quota                                    # what's left on every plan
magpie tui                                      # the whole thing, in a terminal
```

Kota bitince abonelikler arasında geçiş için README routing group örneği veriyor:

```sh
magpie group add "Opus anywhere" models=claude/claude-opus-5-5,copilot/claude-opus-5.5 routing=smart
magpie claude group/opus-anywhere               # fails over between subscriptions
```

Profiller için `magpie save work && magpie use work`. magpie'nin desteklemediği ama base URL alan bir araç için README'deki ortam değişkenleri:

```sh
export OPENAI_BASE_URL=http://127.0.0.1:3425/v1     OPENAI_API_KEY=magpie
export ANTHROPIC_BASE_URL=http://127.0.0.1:3425     ANTHROPIC_API_KEY=magpie
export GOOGLE_GEMINI_BASE_URL=http://127.0.0.1:3425 GEMINI_API_KEY=magpie
```

Bütün komutlar, sağlayıcı ayarları ve gateway uç noktaları README'nin bağlantı verdiği `docs/reference.md` belgesinde; rehberli tur https://usemagpie.ai/docs/start adresinde.

## Sık takılınan yerler

- Oturum bilgilerinin okunması: README'ye göre magpie, agent'larının oturum açtığı abonelikleri onların oturum dosyalarını (Claude Code ve Codex dosyaları, Keychain) okuyarak bulur. İstemiyorsan Settings → Privacy → *Subscription accounts*'u kapat ya da `magpie accounts discovery off` çalıştır (`on` geri açar). Tek seferlik kapatmak için `MAGPIE_NO_ACCOUNTS=1`. API anahtarlı sağlayıcılar her iki durumda da çalışır.
- Kullanım bildirimi: README'ye göre yayımlanmış magpie günde bir kez rastgele bir kimlik, sürüm, sistem ve hangi agent, sağlayıcı ve modellerle kullanıldığını bildirir (ad, adres, hesap, anahtar, istem yok). Kısmen ya da tamamen kapatmak için Settings → Privacy ya da `DO_NOT_TRACK=1`.
- Maskeleme açıkken model gerçek değeri değil `{{API_KEY_…}}` gibi bir yer tutucu görür; değerin kendisiyle ilgili bir iş (örneğin "bu token neden reddediliyor?") yapılamaz. README böyle değerleri **Never mask** altına koymayı söylüyor. Maskeleme açıkken çalışamazsa istek gönderilmez (503).
- Tek hesap ve routing group yoksa kota bitince hata doğrudan agent'a ulaşır.
- Bu repo pull request kabul etmiyor; README düzeltme ve özellik isteklerini Discord'a yönlendiriyor.
- magpie'nin Apache Magpie ya da Apache Software Foundation ile ilgisi yok (README).

## Bağlantılar

- Repo: https://github.com/yetone/magpie
- Site ve indirme: https://usemagpie.ai
- Belgeler: https://usemagpie.ai/docs/start · Reference: https://github.com/yetone/magpie/blob/main/docs/reference.md
- Gizlilik sayfası (magpie'nin kendiliğinden gönderdiği her şey ve anahtarları): https://usemagpie.ai/docs/privacy
- Sürüm dosyaları: https://github.com/yetone/magpie-releases/releases (son sürüm v0.1.5863, 7 Aralık 2026)
- Issues: https://github.com/yetone/magpie/issues · Discord: https://discord.gg/vGSnD3ZKQF
- Eklentiler: https://github.com/magpie-community/plugins
- Lisans: MIT (https://github.com/yetone/magpie/blob/main/LICENSE)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-07-4 videosu için hazırlandı: https://www.youtube.com/shorts/suEW8RnT69Q. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
