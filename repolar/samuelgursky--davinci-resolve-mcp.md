---
repo: samuelgursky/davinci-resolve-mcp
url: https://github.com/samuelgursky/davinci-resolve-mcp
lisans: MIT
surum: v5.7.14 (2026-12-03)
readme_tarihi: 2026-12-03
dogrulama: denenmedi
bolum: 2026-W49-3
ozet: AI asistanlarının DaVinci Resolve Studio'yu resmî Scripting API üzerinden kurgu, renk, render ve medya düzeni işlerinde yönetmesini sağlayan MCP server.
---

# davinci-resolve-mcp — kurulum ve ilk örnek

> **Bu belge, README'nin 3 Aralık 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

DaVinci Resolve MCP Server, Claude, Cursor, Codex gibi AI asistanlarının DaVinci Resolve'u resmî Scripting API üzerinden yönetmesini sağlayan bir MCP server. README'ye göre API'nin tamamını kapsıyor; üstüne kurgu, media pool düzeni, render ayarı, review marker'ları, renk, Fusion, Fairlight ve proje işleri için korumalı iş akışı yardımcıları ekliyor. Kaynak medyaya dokunmaz: analiz araçları kaynak dosyaları yalnız okur, raporları ayrı klasörlere yazar; yıkıcı her işlem plan → inceleme → onay sırasıyla ilerler. Resolve durumunu incelemek ve medya analizi yapmak için tarayıcıda açılan yerel bir kontrol paneli de geliyor. İki kip var: çoğu asistan için önerilen compound kip (37 tool) ve her API metoduna bir tool veren full kip (390 tool). Lisansı MIT.

README'nin açıkça söylediği sınırlar: en iyi çekimi seçmez, müzik kurgusunu bitmiş hâle getirmez, kurgunun iyi olup olmadığına karar vermez, editörün yerini almaz; çıktı bir ilk montaj taslağıdır.

## Gereksinimler

- **DaVinci Resolve Studio (ücretli sürüm) önerilen yol.** README'ye göre Blackmagic dış scripting'i yalnız Studio'ya açıyor. Resolve 18.5 ve üstü, macOS, Windows ya da Linux.
- Studio'da **Preferences > General > External scripting using** ayarı **Local** olmalı.
- **Ücretsiz sürüm** için README bir uygulama içi köprü (in-app bridge) anlatıyor; ama README'ye göre Resolve 21.1 Python scripting'i Studio'ya taşıdı, bu yüzden köprüyü yalnız 21.0.x sürümleri için güvenilir say. README bunun lisans aşma olmadığını, ama Blackmagic'in bu yolu kapatabileceğini yazıyor.
- Python 3.10 ve üstü; en az riskli aralık 3.10–3.12. 3.13 ve 3.14 yeni Resolve sürümlerinde çalışıyor, eski sürümlerde bağlanamayabilir.
- `npx` ile kurulum için Node.js (README'nin hızlı kurulum komutu npm launcher'ı kullanıyor).
- Bir MCP istemcisi: kurulum aracı Claude Desktop, Claude Code, Cursor, VS Code, Windsurf, Zed, Continue, Cline, Roo Code, OpenCode, Codex CLI ve JetBrains IDE'lerini ayarlayabiliyor.
- Bazı Resolve 21 özellikleri (`AnalyzeForIntellisearch`, `AnalyzeForSlate`, `GenerateSpeech`) ayrıca indirilen AI Extras paketini istiyor.

## Kurulum

Önce DaVinci Resolve Studio'yu aç ve External scripting ayarını **Local** yap. Sonra README'nin hızlı kurulum komutu:

```bash
npx davinci-resolve-mcp setup
```

Bu komut kullanıcı uygulama verisi klasörüne yönetilen bir kopya kurar, sonra Python kurulum aracını çalıştırır; araç bir sanal ortam açar, Resolve yollarını bulur ve seçtiğin MCP istemcisini ayarlayabilir.

Kaynaktan kurulum:

```bash
git clone https://github.com/samuelgursky/davinci-resolve-mcp.git
cd davinci-resolve-mcp
python install.py
```

Claude Code ya da Codex'e plugin olarak (domain skill'leri ve MCP server'larıyla) kurmak için README'deki marketplace komutları:

```sh
codex plugin marketplace add samuelgursky/davinci-resolve-mcp
codex plugin add davinci-resolve-mcp@davinci-resolve-mcp

claude plugin marketplace add samuelgursky/davinci-resolve-mcp
claude plugin install davinci-resolve-mcp@davinci-resolve-mcp
```

Ücretsiz sürümde (21.0.x) köprüyü kurmak için:

```bash
python scripts/install_resolve_bridge.py
# restart Resolve, open a project, then: Workspace > Scripts > resolve_bridge
```

Platform yolları, istemciye özel ayarlar ve elle kurulum için `docs/install.md`.

## İlk çalıştırma

1. DaVinci Resolve'u aç ve bir proje yükle.
2. MCP istemcini (ör. Claude Code ya da Claude Desktop) yeniden başlat; kurulum aracı server'ı onun ayarına eklemiş olmalı.
3. Asistana README'deki örnek isteklerden birini yaz, örneğin:

```text
"List all projects and open the one called 'My Film'"
"Create a timeline called 'Assembly Cut' from all clips in the current bin"
```

4. İstersen kaynak kurulumunda repo kökünden yerel kontrol panelini aç:

```bash
venv/bin/python -m src.control_panel
```

Panel tarayıcıda, her açılışta değişen bir erişim anahtarı taşıyan `http://127.0.0.1:8765/#token=…` adresiyle açılır; tam o adresi kullan, anahtarsız istekleri reddeder.

## Sık takılınan yerler

- Bağlanmıyorsa README `python3 scripts/doctor.py` komutunu öneriyor: server'ın çalıştığı Python'u denetler ve 32 bit ya da yanlış mimari Python, Resolve sürümü için fazla yeni Python ya da MCP istemcisinin yanlış Python'u başlatması gibi sorunlar için tam düzeltmeyi yazar.
- Ücretsiz sürümde External scripting ayarı işe yaramaz; köprü gerekir (Resolve 21.1'de Scripts menüsü artık `.py` dosyalarını listelemiyor, issue #203).
- macOS'ta köprü betiği menüde görünmüyorsa: Resolve Python 3'ü yalnız `PYTHON3HOME` ortam değişkeninde ve `/usr/local/bin/python3`'te arar; Homebrew, pyenv, uv ve conda kurulumları bu yerlerde değildir. README'nin önerisi (`export` değil `launchctl setenv`, sonra Resolve'u yeniden başlat):

```bash
launchctl setenv PYTHON3HOME "$(python3 -c 'import sys; print(sys.prefix)')"
```

- `launchctl setenv` yeniden başlatmadan sonra kalmaz; haftalar sonra betikler menüden kaybolursa sebep budur. Ayrıca seçilen Python klasöründe hem `lib/libpython3.X.dylib` hem sürüm numarasız `bin/python3` olmalı; Homebrew framework kurulumları çoğu zaman yalnız `bin/python3.13` verir (issue #182).
- v2.70.3'ten eski bir sürümde Windows köprüsü Resolve kapandıktan sonra portu tutmaya devam edebilir; köprü cevap vermiyorsa portu tutan eski bir `fuscript.exe` süreci var mı bak.

## Bağlantılar

- Repo: https://github.com/samuelgursky/davinci-resolve-mcp
- npm: https://www.npmjs.com/package/davinci-resolve-mcp
- Kurulum ve ayar: https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/docs/install.md
- Kontrol paneli rehberi, medya analizi rehberi, API kapsamı: https://github.com/samuelgursky/davinci-resolve-mcp/tree/main/docs
- Sürümler: https://github.com/samuelgursky/davinci-resolve-mcp/releases (son sürüm v5.7.14, 3 Aralık 2026)
- Issues: https://github.com/samuelgursky/davinci-resolve-mcp/issues
- DaVinci Resolve: https://www.blackmagicdesign.com/products/davinciresolve
- Video: Haftanın Popüler Repoları, 2–4 Aralık 2026 Cuma bölümü (listenin 9. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-3 bölümü](../bolumler/2026-W49-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=_J1YrJsOimE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
