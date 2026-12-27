<p align="center">
  <img src="https://raw.githubusercontent.com/OstroCowork/ostro-cowork/main/assets/banner.svg" alt="Ostro Cowork — Desktop & Web-Remote AI Software Engineering Platform" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v5.1.3-0ea5e9?style=for-the-badge" alt="Version" />
  <img src="https://img.shields.io/badge/Release-Staging_for_Production-f59e0b?style=for-the-badge" alt="Release Status" />
  <a href="https://github.com/OstroCowork/plugins"><img src="https://img.shields.io/badge/Ecosystem-109_Assets-6366f1?style=for-the-badge" alt="Ecosystem" /></a>
  <img src="https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge" alt="MIT License" />
</p>

> **Release Status — Production Build Staging**  
> This repository is the official **home, architecture overview, and release portal** for **Ostro Cowork `v5.1.3`**.  
> Application source code and signed platform installers (macOS, Windows, Linux) will be published here once the final production build passes release sign-off.  
> In the meantime, all **109 open-source plugins, providers, agents, orchestrations, skills, tools, MCP servers, prompts, and schedulers** are live under [**@OstroCowork**](https://github.com/OstroCowork) and [**marketplace.ostrojs.com**](https://marketplace.ostrojs.com).

---

## Why Ostro Cowork?

**Ostro Cowork** combines a fast native desktop workspace (**Electron + Node.js + React 19 + TypeScript**) with an extensible micro-kernel built for autonomous software engineering at scale:

| Pillar | What You Get |
| :--- | :--- |
| **Micro-Kernel & Marketplace** | Zero bloated built-ins. Every capability installs into isolated storage from [https://marketplace.ostrojs.com](https://marketplace.ostrojs.com) or manual upload, passing a 5-layer `AssetValidationEngine`. |
| **4-Plane Namespace Architecture** | Strictly validated IoC Services, Event Stream, Reactive Event-State (`set`/`get`/`watch`), and Interceptable Intents + dynamic `/` slash commands. |
| **Multi-Stage DAG Orchestration** | Visual ADLC workflow graph (`@xyflow/react`) with parallel developer & QA lanes, verification gates, retry budgets, and live stage telemetry. |
| **13 AI Providers & Smart Failover** | Unified wire adapters with native prompt KV caching, dynamic per-model reasoning efforts (`low` → `xhigh`/`max`), account pools, and `(account × model)` cooldowns. |
| **Deterministic Tier Routing** | Automatic capability mapping across `general`, `coding`, `reasoning`, `fast`, `long_context`, `text`, `vision`, `image`, `audio`, `video`, `tool_calling`, `research`, and `embedding`. |
| **Zero-Trust Security & Isolation** | Immutable `audience` (`system_only` vs `agent_callable`), scoped `plugin_<slug>__*` SQLite migrations with auto-revert, OS-level `node --permission` sandboxing, and stripped secret env for third-party plugins. |
| **URL-Persisted React UI** | Lazy chunked routes with full reload persistence, keyboard shortcut customization, `Esc` popup stacking, and live activity loaders. |
| **Chunked Marketplace Updates** | Concurrent batch updates (configurable chunk size) with SHA-256 verification and automatic rollback safety. |

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph UI["Desktop & Web-Remote Shell (React 19 + TypeScript)"]
        CHAT["Chat Workspace & Execution Tree"]
        GRAPH["ADLC Orchestration Graph"]
        SETTINGS["Providers, Tiers & Account Pools"]
        MKT["Marketplace & Plugin Details"]
    end

    subgraph KERNEL["Ostro Cowork Micro-Kernel (Electron + Node.js)"]
        IOC["1. IoC Container<br/>ostro.&lt;lifecycle&gt;.&lt;scope&gt;.&lt;slug&gt;"]
        EVT["2. Event Bus<br/>ostro.event.*"]
        STA["3. Reactive Event-State<br/>ostro.state.*"]
        INT["4. Intent Broker &amp; / Commands<br/>ostro.intent.*"]
        VAL["5-Layer AssetValidationEngine"]
        DB["SQLite Core + Scoped plugin_&lt;slug&gt;__*"]
        SEC["Vault &amp; node --permission Sandbox"]
    end

    subgraph ECO["Open-Source Ecosystem (109 Packages)"]
        PL["38 Plugins"]
        PR["13 AI Providers"]
        AG["20 Agents · 5 Orchestrations"]
        SK["12 Skills · 9 MCP · 4 Tools"]
    end

    UI <--> KERNEL
    KERNEL <--> VAL
    KERNEL <--> DB
    KERNEL <--> SEC
    KERNEL <--> ECO
```

---

## Supported Platforms & Targets

| Platform | Target | Status |
| :--- | :--- | :---: |
| **macOS** (Apple Silicon & Intel) | `.dmg` / `.zip` (macOS 12+) | `Production Staging` |
| **Windows** (x64) | NSIS Installer | `Production Staging` |
| **Linux** (x64) | AppImage / `.deb` | `Production Staging` |
| **Web Remote** | Via [`ostro-cloud-remote-plugin`](https://github.com/OstroCowork/ostro-cloud-remote-plugin) | `Plugin Live` |

---

## Explore the Ecosystem Now

While the final production app build is being prepared, every extension category is open and browsable today:

- **[Plugins (38)](https://github.com/OstroCowork/plugins)** — UI slots, execution trees, caching, browsers, slash commands, work items & sandboxes
- **[AI Providers (13)](https://github.com/OstroCowork/providers)** — Anthropic, OpenAI, Google Gemini, Kilo Code, Omniroute, Ollama, OpenRouter, DeepSeek, Groq, xAI, Mistral, Together, Fireworks
- **[Specialist Agents (20)](https://github.com/OstroCowork/agents)** — BA, Team Lead, Full-Stack, UI/UX, Database, API, DevOps, QA, Security, Swift, Rust, Go, Java, Python & more
- **[Orchestrations (5)](https://github.com/OstroCowork/orchestrations)** — Enterprise Product Pod, Enterprise SDLC/ADLC, Rapid ADLC Loop, Security & SOLID Audit, Direct
- **[Skills (12)](https://github.com/OstroCowork/skills)** · **[MCP Servers (9)](https://github.com/OstroCowork/mcp)** · **[Tools (4)](https://github.com/OstroCowork/tools)** · **[Prompts (6)](https://github.com/OstroCowork/prompts)** · **[Schedulers (2)](https://github.com/OstroCowork/schedulers)**

---

## Security & Governance

- Found a vulnerability? Please review [`SECURITY.md`](./SECURITY.md) before filing a public issue.
- Third-party Node plugins run isolated with `node --permission` and stripped secret environment variables.
- Core ships with **zero** bundled plugin code; every extension is independently checksummed and sandbox-validated.

---

## License

**Ostro Cowork** main application: [MIT License](./LICENSE).  
Ecosystem packages under [@OstroCowork](https://github.com/OstroCowork): **Apache License 2.0**.
