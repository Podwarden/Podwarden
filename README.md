# PodWarden

**Fleet operations as a product: run your own apps on the servers you already have, on bare metal, VMs or LXC, without becoming a Kubernetes company.**

```mermaid
flowchart LR
  subgraph pick["1. Pick an app"]
    direction TB
    cat["One of 4,500+ catalog apps"]
    own["Your own Docker Compose stack"]
  end
  pw["2. PodWarden<br/>GPU-aware placement · ingress and HTTPS<br/>storage checks · backups · rollback"]
  subgraph run["3. It runs on your hardware"]
    direction TB
    bm["Bare metal"]
    vm["VMs"]
    lxc["LXC"]
  end
  ai["Claude Code, Cursor or any MCP client<br/>151 tools"]
  pick --> pw --> run
  ai -.-> pw
```

**[Get started: install PodWarden on your server](https://podwarden.com/docs/getting-started)** · [Documentation](https://podwarden.com/docs) · [App catalog](https://podwarden.com/catalog)

```bash
curl -fsSL https://www.podwarden.com/install.sh | bash
```

Needs Docker with Compose v2 and a host with 2 CPU cores, 2 GB RAM and 20 GB disk. The installer asks a few questions, writes `/opt/podwarden/.env` and `docker-compose.yml`, pulls three images (PostgreSQL, API, UI) and starts them. Hosts you want to manage need root SSH with a key. [Full install guide](https://podwarden.com/docs/getting-started).

You have a few servers: a box under the desk, two VMs at a provider, a GPU machine nobody wants to babysit. Every app on them was set up by hand over SSH, with a compose file only one person can find. Nobody knows which box has room for the next workload. The NFS share mounts on some hosts and not others. Someone deployed something last week, it broke, and rolling back means remembering what changed. PodWarden is the answer to that list: add your hosts, pick a workload, choose a server, deploy. K3s runs underneath; you never write YAML or open `kubectl`.

- **Placement that knows your hardware.** CPU, RAM and GPU (with VRAM) are tracked per host, so a workload lands on a box that has room for it. [Resource requirements](https://podwarden.com/docs/guides/resource-requirements)
- **Deployments with history.** Every deploy is recorded with what changed; roll back to an earlier version from the UI. [Deployment guide](https://podwarden.com/docs/guides/deployment)
- **Networking done for you.** Gateway hosts, ingress rules, Let's Encrypt certificates and DDNS, including a free `*.podwarden.com` subdomain. [Ingress and DDNS](https://podwarden.com/docs/guides/ingress-ddns)
- **Storage checks before you deploy.** A warning when the volume you picked is not reachable from the server you picked. [Storage guide](https://podwarden.com/docs/guides/storage)
- **Backups built in.** Restic backups with schedules, retention and one-click restore. [Backups guide](https://podwarden.com/docs/guides/backups)
- **Your AI can operate it.** The whole fleet is exposed as 151 MCP tools behind an instance-wide read / mutate / destroy switch, with every call in the audit log. [AI and MCP integration](https://podwarden.com/docs/mcp)

Everything runs on your infrastructure; the hosted Hub (catalog, DDNS, MCP proxy) is optional and PodWarden works without it. The honest objections are answered on [Hard questions](https://podwarden.com/docs/hard-questions).

<sub>The source of PodWarden Core is not published yet; it will be released under AGPL-3.0. The installer, docs and catalog above do not wait for that.</sub>

---

## LM Warden

**Your own OpenAI-compatible LLM API, on your own NVIDIA GPUs.**

<a href="https://github.com/Podwarden/lm-warden"><img src="https://raw.githubusercontent.com/Podwarden/lm-warden/main/app/landing/assets/demo-stats.gif" width="720" alt="LM Warden's Stats page under load: host VRAM, GPU utilisation, power draw and tokens per minute"></a>

- **Two engines, one endpoint.** vLLM and llama.cpp behind one control plane, one port and a browser UI. Pull a model from Hugging Face, load it, point any OpenAI client at it.
- **Keys and accounting.** A separate API key per consumer, with usage and wait times attributed to each one, and a live view of what every GPU is doing.
- **Claude Code on your cards.** An optional router answers some of Claude Code's requests with a model you loaded and passes the rest through untouched. Nothing else leaves the host.

**[lmwarden.com](https://lmwarden.com)** · [Source on GitHub](https://github.com/Podwarden/lm-warden) · [Install from the PodWarden catalog](https://podwarden.com/catalog/vllm-warden)\
<sub>Python · Apache-2.0 · Docker Compose</sub>

## chat-ui

**A persisted, streaming chat UI for React, and the backend contract it talks to.**

<a href="https://podwarden.github.io/chat-ui/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Podwarden/chat-ui/main/docs/assets/chat-dark.png">
  <img src="https://raw.githubusercontent.com/Podwarden/chat-ui/main/docs/assets/chat-light.png" width="720" alt="A seeded conversation in chat-ui with a highlighted Python block and a KaTeX formula">
</picture></a>

- **Survives a reload mid-answer.** The UI reattaches to a turn that is still running on the server instead of losing it.
- **Stop really stops.** The Stop button cancels the generation on the backend, not just the local stream, and markdown never breaks at a token boundary.
- **Bring your own backend.** An OpenAPI spec, an HTTP adapter and a conformance suite any backend can run against. It is the chat surface in PodWarden Hub and LM Warden.

**[Open the live demo](https://podwarden.github.io/chat-ui/)**, no install, no backend · [Source on GitHub](https://github.com/Podwarden/chat-ui) · [npm](https://www.npmjs.com/package/@podwarden/chat-ui)\
<sub>TypeScript · Apache-2.0 · `npm install @podwarden/chat-ui`</sub>

---

## More projects

**[saandal](https://github.com/Podwarden/saandal)**\
A reliability plugin for [hermes-agent](https://github.com/NousResearch/hermes-agent) when it runs on a self-hosted or small local model. It stops tool-call loops, empty or garbled answers and leaked secrets, and used 69% fewer tokens over the 15 prompts of [the project's own benchmark](https://github.com/Podwarden/saandal#token-consumption--with-vs-without-saandal). Installs out of tree; every guard turns off with one config key. Not affiliated with Nous Research.\
<sub>Python · AGPL-3.0</sub>

**[PageWarden](https://github.com/Podwarden/page-warden)**\
An AI-native web development platform with a built-in OAuth/MCP server. Install it from [the PodWarden catalog](https://podwarden.com/catalog/pagewarden), connect Claude Code or ChatGPT, and build full-stack web apps by talking to it. The repo is the landing page; the app installs from the catalog.\
<sub>Apache-2.0 · Install from the catalog</sub>

### Side projects

<a href="https://github.com/Podwarden/SkyWarden"><img src="https://raw.githubusercontent.com/Podwarden/SkyWarden/main/media/shot_flight.png" width="400" align="right" alt="Sky Warden in flight: a 1-bit hot-air balloon between wind layers with flak incoming"></a>

**[Sky Warden](https://github.com/Podwarden/SkyWarden)**\
A hot-air balloon game for the [Playdate](https://play.date), written in C. Crank the burner to climb between wind layers, dodge the flak and land on the tower, to an adaptive AY chiptune soundtrack. A build ready to sideload is on the [Releases page](https://github.com/Podwarden/SkyWarden/releases/latest).\
<sub>C · Playdate · MIT</sub>

<br clear="right">

---

## All public repositories

| Repository | What it is | Stack · Licence |
|---|---|---|
| [lm-warden](https://github.com/Podwarden/lm-warden) | OpenAI-compatible LLM API on your own NVIDIA GPUs: vLLM and llama.cpp behind one control plane. | Python · Apache-2.0 |
| [chat-ui](https://github.com/Podwarden/chat-ui) | Persisted, streaming chat UI for React, plus the backend contract it speaks. | TypeScript · Apache-2.0 |
| [saandal](https://github.com/Podwarden/saandal) | Reliability plugin for hermes-agent on self-hosted and small local models. | Python · AGPL-3.0 |
| [page-warden](https://github.com/Podwarden/page-warden) | Landing page for PageWarden, an AI-native web development platform installed from the PodWarden catalog. | Apache-2.0 |
| [SkyWarden](https://github.com/Podwarden/SkyWarden) | Hot-air balloon game for the Playdate, written in C. | C · MIT |

[podwarden.com](https://podwarden.com) · [Documentation](https://podwarden.com/docs) · [App catalog](https://podwarden.com/catalog) · Contact: [info@podwarden.com](mailto:info@podwarden.com)

<sub>"PodWarden" is a trademark of its owner. Each repository carries its own licence.</sub>
