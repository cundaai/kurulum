---
repo: awslabs/cli-agent-orchestrator
url: https://github.com/awslabs/cli-agent-orchestrator
lisans: Apache-2.0
surum: v2.5.5 (2026-11-24)
readme_tarihi: 2026-11-25
dogrulama: denenmedi
bolum: 2026-W49-3
ozet: Claude Code, Kiro, Codex gibi AI coding CLI'larını ayrı tmux oturumlarında çalıştırıp bir supervisor agent'ın işi uzman agent'lara paralel ya da sırayla dağıtmasını sağlayan AWS aracı.
---

# cli-agent-orchestrator — kurulum ve ilk örnek

> **Bu belge, README'nin 25 Kasım 2026 tarihli hâline göre yazıldı; komutlar bu bilgisayarda denenmedi.** Takıldığın yerde önce reponun README'sine ve issues sayfasına bak; eksik ya da yanlış gördüğünde bu depoda issue aç.

## Ne işe yarar

CLI Agent Orchestrator (CAO), birden çok AI coding CLI'ını koordine eder: bir supervisor agent işi uzman worker agent'lara paralel ya da sırayla dağıtır. CAO yerelde bir `cao-server` çalıştırır, sağlayıcı CLI'larını birbirinden ayrı terminal (tmux) oturumlarında başlatır ve supervisor'a worker'ları yönetecek tool'lar verir. Agent'lar kendi oturum açma bilgileri ve yetenekleriyle tam CLI süreçleri olarak kalır. Web arayüzü, flow ve workflow'lar (zamanlanmış ve çok adımlı işler), skill'ler, kalıcı bellek, tool kısıtlamaları ve Kubernetes (EKS) kurulumu gibi ek parçaları var. Lisansı Apache-2.0.

## Gereksinimler

README'ye göre kurulması gerekenler:

- Python 3.11 ya da üstü
- tmux 3.3 ya da üstü
- [uv](https://docs.astral.sh/uv/)
- CAO'yu başlatmadan önce kurulmuş ve oturum açılmış en az bir desteklenen sağlayıcı CLI: Kiro CLI, Claude Code, Codex CLI, Antigravity CLI, Hermes, Kimi CLI, Qwen Code, MiniMax Code, GitHub Copilot CLI, OpenCode CLI, Oh My Pi (OMP) CLI, Cursor CLI ya da Grok Build CLI. Her sağlayıcının kurulum, oturum açma ve davranış ayrıntıları reponun `docs/` klasöründeki kendi rehberinde (ör. `docs/claude-code.md`).

## Kurulum

`main` dalını uv tool olarak kur ve çalıştığını kontrol et:

```bash
uv tool install git+https://github.com/awslabs/cli-agent-orchestrator.git@main --upgrade
cao --help
```

Etiketli bir sürüm istiyorsan README PyPI'deki `cli-agent-orchestrator` paketini gösteriyor; kaynaktan kurulum için DEVELOPMENT.md, container ile kurulum için devcontainer feature belgesi (`docs/devcontainer-feature.md`).

Kurulu CAO'yu güncellemek için:

```bash
cao update
```

## İlk çalıştırma

README'nin "First supervisor launch" adımları. Aşağıdaki komutlar CAO'nun varsayılan sağlayıcısı Kiro CLI'ı kullanır; başka bir sağlayıcı kurduysan aynı sırayı izle, sağlayıcıyı değiştirme ayarı için o sağlayıcının rehberine bak.

1. Hazır supervisor profilini kur:

```bash
cao install code_supervisor
```

2. A terminalinde yerel sunucuyu başlat ve açık bırak:

```bash
cao-server
```

3. B terminalinde agent'ların çalışacağı proje klasörüne geç ve supervisor'ı başlat:

```bash
cd /path/to/your/project
cao launch --agents code_supervisor
```

4. Supervisor'ı bağlı başlatma terminalinden izle, `http://localhost:9889` adresindeki web arayüzünü aç ya da tmux rehberine (`docs/tmux.md`) göre oturuma bağlan.
5. İş bitince oturumu adıyla durdur:

```bash
cao shutdown --session {session-name}
```

Bütün CAO oturumlarını birden durdurmak için `cao shutdown --all`.

## Sık takılınan yerler

- Agent Plugins özelliği (CLI, TUI, web paneli ve `/plugins*` HTTP yolları) isim kararı beklendiği için varsayılan olarak kapalı; `CAO_AGENT_PLUGINS_ENABLED` ayarlanmadıkça bu yollar `404` döner (README). CAO'nun kendi paketleri bu kapıdan bağımsız olarak Claude Code'da `/plugin marketplace add awslabs/cli-agent-orchestrator`, Codex'te `codex plugin marketplace add awslabs/cli-agent-orchestrator` ile kurulabilir.
- Sağlayıcı belirtilmeyen komutlar varsayılan olarak Kiro CLI'ı kullanır; Claude Code ya da Codex kullanıyorsan sağlayıcı ayarını o sağlayıcının rehberinden yap (README'nin ilk çalıştırma notu).

## Bağlantılar

- Repo: https://github.com/awslabs/cli-agent-orchestrator
- Belgeler (rehberler, başvuru ve iki etkileşimli kurs): https://awslabs.github.io/cli-agent-orchestrator/
- PyPI: https://pypi.org/project/cli-agent-orchestrator/
- Güncelleme: docs/updating.md · Web arayüzü: docs/web-ui.md · Agent profilleri: docs/agent-profile.md · Skill'ler: docs/skills.md (https://github.com/awslabs/cli-agent-orchestrator/tree/main/docs)
- Sürümler: https://github.com/awslabs/cli-agent-orchestrator/releases (son sürüm v2.5.5, 24 Kasım 2026)
- Issues: https://github.com/awslabs/cli-agent-orchestrator/issues
- Video: Haftanın Popüler Repoları, 2–4 Aralık 2026 Cuma bölümü (listenin 8. sırası)

---

*Bu belge, [Haftanın Popüler Repoları](https://www.youtube.com/@haftaninpopulerrepolari) kanalındaki [2026-W49-3 bölümü](../bolumler/2026-W49-3.md) videosu için hazırlandı: https://www.youtube.com/watch?v=_J1YrJsOimE. Metin lisansı [CC BY 4.0](../LICENSE) (Cunda AI); README'den alınan komut parçaları kendi repolarının lisansına tabidir.*
