<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img alt="PodWarden" src="assets/logo-light.svg" width="300">
  </picture>
</p>

<p align="center"><b>Frontier model experience on your own GPUs.</b><br>
Run coding agents and LLM apps on your own GPUs, with the prompt cache, the keys and the data under your control.</p>

<p align="center">
  <a href="https://lmwarden.com">lmwarden.com</a> ·
  <a href="https://github.com/Podwarden/lm-warden">LM Warden on GitHub</a> ·
  <a href="https://pypi.org/project/kvsig/">kvsig</a> ·
  <a href="https://podwarden.github.io/chat-ui/">chat-ui demo</a> ·
  <a href="mailto:info@podwarden.com">Contact</a>
</p>

---

A coding agent resends its whole conversation to the model at every step, so most GPU work is re-reading text it has already seen. In agent traffic, **the prompt cache decides speed and cost**, and every other layer has to preserve it: a load balancer that picks the shortest queue throws the cache away, and a redaction filter that changes placeholders between turns breaks it. Gateways do not run the engines, and engines do not know what a conversation is. We build the one layer that does both, where the GPUs are, in the open under Apache-2.0.

## LM Warden

**One OpenAI- and Anthropic-compatible port in front of vLLM, llama.cpp and MLX on your own NVIDIA GPUs or Apple silicon Mac.** A key per consumer with its usage, a live view of every GPU, and conversations kept on the replica that already holds their cache. Point Claude Code at it and the model names you choose are answered on your GPUs; the rest go to Anthropic on your own login. A per-key data guard swaps credentials for placeholders before a request leaves and restores them as the answer streams.

<a href="https://github.com/Podwarden/lm-warden"><img src="https://raw.githubusercontent.com/Podwarden/lm-warden/main/assets/screenshots/12-router-rules.jpg" width="830" alt="LM Warden's Claude Code router page: requests for claude-haiku models are answered by a local Qwen model, 1,981 answered locally (99%), every other Claude model goes to Anthropic"></a>

On a seven-GPU box, a farm of Claude Code agents had 1,981 of its `claude-haiku*` requests answered by a local Qwen model, with no per-token bill ([how it works](https://github.com/Podwarden/lm-warden#claude-code-and-coding-agents-on-your-gpus)).

<img src="assets/lmwarden-tokens-cached.webp" width="830" alt="LM Warden's tokens per second chart: prompt tokens split into cached and computed, cache hit 78% over the last hour, with completion tokens below">

**[lmwarden.com](https://lmwarden.com)** · [Source](https://github.com/Podwarden/lm-warden) · [Mac app (beta)](https://lmwarden.com/download/mac)

## The building blocks

| Project | What it does | Get it |
|---|---|---|
| **[kvsig](https://github.com/Podwarden/kvsig)** | An open spec and library that recognises which conversation a stateless LLM request belongs to, from its content, so a gateway can route it to the server that holds its cache. | `pip install kvsig` · `npm install @kvsig/core` |
| **[leanprompt](https://github.com/Podwarden/leanprompt)** | *Get more from every LLM call your app makes.* Skills that teach your coding agent to make the app's prompts cacheable, cut dead weight, stop wasted output and speed up first tokens, without changing the answers, with a score taken from your provider's own usage numbers. By the LM Warden Team. | [Source](https://github.com/Podwarden/leanprompt) · pre-release |
| **[chat-ui](https://github.com/Podwarden/chat-ui)** | A streaming chat UI for React that survives a page reload mid-answer and really stops the model on Stop, plus the backend contract it speaks. The chat in LM Warden. | [Live demo](https://podwarden.github.io/chat-ui/) · `npm install @podwarden/chat-ui` |

<p align="center">
  <a href="https://github.com/Podwarden/chat-ui">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Podwarden/chat-ui/main/docs/assets/tool-call-dark.png">
      <img src="https://raw.githubusercontent.com/Podwarden/chat-ui/main/docs/assets/tool-call-light.png" width="640" alt="chat-ui showing a chat with an inline tool call: the get_weather call, its arguments and result, then the model's answer">
    </picture>
  </a>
</p>

## Also from the team

- **[PodWarden](https://podwarden.com)**: runs apps and GPU workloads across your own servers from one screen, operated by people or AI agents through permissioned, audited tools. Early access.
- **[saandal](https://github.com/Podwarden/saandal)**: a reliability plugin for hermes-agent on small local models; it stops tool-call loops and leaked secrets.
- **[PageWarden](https://github.com/Podwarden/page-warden)**: an AI-native web development platform with a built-in MCP server.
- **[Sky Warden](https://github.com/Podwarden/SkyWarden)**: a hot-air balloon game for the Playdate, written in C, for fun.

We build all of this with an AI software factory that runs on LM Warden itself, so every problem it hits in the product stops our own work first.

---

<p align="center"><b>Investors, partners and GPU appliance vendors:</b> <a href="mailto:info@podwarden.com">info@podwarden.com</a></p>

<p align="center"><sub>Each repository carries its own licence. "PodWarden" and "LM Warden" are trademarks of their owner.</sub></p>
