---
repo: ccch1mneyyy/dsh-Go
url: https://github.com/ccch1mneyyy/dsh-Go
lisans: AGPL-3.0
surum: v2.3.3 (2026-12-23)
readme_tarihi: 2026-12-22
dogrulama: denenmedi
bolum: trend-short/t2026-12-26-5
ozet: DeepSeek Harness, Claude Code, Codex ve başka coding agent'ları telefondan ve bilgisayardan tek arayüzle kullandıran topluluk uygulaması.
---

# dsh-Go — kurulum ve ilk örnek

> **Bu belge, README'nin 22 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

DSH Go, DeepSeek Harness ve başka coding agent'lar için bir topluluk uygulaması; resmî değil. Telefonunda DSH ile konuşabilir ya da aynı arayüzde Claude Code, Codex, Antigravity, Gemini CLI, OpenCode, Qwen Code, Goose, Pi ve ACP destekleyen kendi agent'larına geçebilirsin. DSH kurulu olmayan makinelere de SSH ile bağlanır. Agent Hive bölümü telefon, PC, Mac ve Linux sunucularındaki agent'ları tek haritada toplar ve işi aralarında bölüştürür. Lisansı AGPL-3.0.

## Gereksinimler

- Android 8.0 ve üstü (arm64), iOS 15.0 ve üstü, HarmonyOS 7.0 ve üstü, Windows x64, macOS 13 ve üstü ya da Linux x64.
- Kullanacağın model sağlayıcısının API anahtarı ya da agent'ların kurulu olduğu, SSH ile erişebildiğin bir bilgisayar. Model istekleri doğrudan seçtiğin sağlayıcıya gider ve onun ücretlendirmesine tabidir.

## Kurulum

Dosyalar https://github.com/ccch1mneyyy/dsh-go/releases/latest sayfasında:

- **Android:** `arm64` APK dosyasını indir; güncellemeler uygulamanın içinden gelir.
- **iOS:** `*-ios-unsigned.ipa` dosyasını indirip kendin imzala ya da kaynaktan derle.
- **HarmonyOS:** `*-ohos-unsigned.hap` dosyasını indirip elle yükle.
- **Windows:** `dsh-go-windows-x64-*.zip` dosyasını indir, aç ve çalıştır.
- **macOS:** Apple silicon için `dsh-go-macos-arm64-*.dmg`, Intel için `dsh-go-macos-x64-*.dmg`; DSH Go'yu Applications klasörüne sürükle.
- **Linux:** `dsh-go-linux-x64-*.AppImage` dosyasına çalıştırma izni ver ve aç; ya da `dsh-go-linux-x64-*.tar.gz` dosyasını açıp `./dsh_go` çalıştır.

Android sürümünü kaynaktan derlemek için (Linux x86_64; ön koşullar CONTRIBUTING.en.md içinde):

```bash
git clone https://github.com/ccch1mneyyy/dsh-go.git && cd dsh-go
bash tooling/setup-toolchain.sh && source tooling/env.sh
bash runtime/build-runtime.sh arm64-v8a
bash tooling/build-apk.sh -f arm64 --no-companion
```

## İlk çalıştırma

1. İlk açılışta kipi seç: **This phone** (agent telefonda çalışır), **Remote host** (başka bir makineye bağlanır) ya da **Tavern only**. Son ikisi yerel çalışma ortamının kurulumunu atlar.
2. Model kullanacaksan **Model Channels** bölümüne API anahtarını bir kez gir (`<API_ANAHTARI>`); uyumlu agent'lar bunu paylaşır.
3. Windows'taki uygulamaya yerel ağdan bağlanmak için ekrandaki QR kodunu telefonla okut.

README örnek bir ilk görev vermiyor; ayrıntılar kullanım rehberinde.

## Sık takılınan yerler

- macOS sürümü Apple tarafından onaylanmamış (notarize edilmemiş): ilk açılış engellenirse System Settings › Privacy & Security altında **Open Anyway** seçilir. Bunu yalnız dosyayı reponun kendi sürümler sayfasından indirdiysen yap.
- iOS ve HarmonyOS dosyaları imzasız gelir; doğrudan kurulmaz.
- Kullanmadığın bölümleri **Settings › Interface › Simple mode** ile gizleyebilirsin; veri silinmez.
- Anonim kullanım istatistiği **Settings › Privacy and sharing** altından kapatılır.

## Bağlantılar

- Repo: https://github.com/ccch1mneyyy/dsh-Go
- İndirme sayfası: https://go.chimneys.ai/download
- Kullanım rehberi: https://github.com/ccch1mneyyy/dsh-go/blob/main/docs/guide/README.md
- Sık sorulanlar: https://github.com/ccch1mneyyy/dsh-go/blob/main/docs/guide/en/11-faq.md
- Issues: https://github.com/ccch1mneyyy/dsh-Go/issues

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki trend Short t2026-12-26-5 videosu için hazırlandı: https://www.youtube.com/shorts/o_2jtr-YmPs. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
