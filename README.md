<p align="center">
  <img src="assets/hero.svg" alt="noleash - your own uncensored AI, one command" width="100%">
</p>

<p align="center">
  <b>The strongest uncensored AI your computer can run.</b> It installs with one command, runs offline,<br>
  lives in your Telegram and writes posts in your voice.
</p>

<p align="center">
  <img alt="MIT" src="https://img.shields.io/badge/license-MIT-3dff8f?style=flat-square&labelColor=0a0a0f">
  <img alt="Python 3.9+" src="https://img.shields.io/badge/python-3.9+-3dff8f?style=flat-square&labelColor=0a0a0f&logo=python&logoColor=white">
  <img alt="zero dependencies" src="https://img.shields.io/badge/dependencies-0-3dff8f?style=flat-square&labelColor=0a0a0f">
  <img alt="models" src="https://img.shields.io/badge/models-210-ff3d81?style=flat-square&labelColor=0a0a0f">
  <img alt="macOS Linux Windows" src="https://img.shields.io/badge/macOS%20·%20Linux%20·%20Windows-ok-3dff8f?style=flat-square&labelColor=0a0a0f">
  <a href="https://x.com/starmexxx"><img alt="Follow @starmexxx" src="https://img.shields.io/badge/follow-@starmexxx-ffffff?style=flat-square&labelColor=0a0a0f&logo=x&logoColor=white"></a>
</p>

---

## ⚡ Install

**macOS / Linux**

```bash
curl -fsSL https://raw.githubusercontent.com/STARMEXXX/noleash/main/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/STARMEXXX/noleash/main/install.ps1 | iex
```

That's it. noleash checks your hardware, picks the best uncensored model that fits, installs Ollama and the model, tunes it into `my-ai` and runs a speed test.

<p align="center">
  <img src="assets/terminal.svg" alt="noleash install session: detect, pick, download, tune, learn your voice, start the Telegram bot" width="820">
</p>

> Read the installers before you pipe them: [install.sh](install.sh), [install.ps1](install.ps1). You can also run it from a clone: `git clone https://github.com/STARMEXXX/noleash && cd noleash && python3 noleash.py`

---

## 🧠 How it works

<p align="center">
  <img src="assets/flow.svg" alt="detect, pick, install, tune, use" width="100%">
</p>

```mermaid
flowchart LR
    A[noleash] --> B{Your hardware}
    B -->|GPU VRAM| C[GPU budget]
    B -->|Apple Silicon| D[Unified memory budget]
    B -->|CPU only| E[RAM budget]
    C & D & E --> F[Best model that fits<br/>210 ranked models]
    F --> G[Ollama + GGUF<br/>from huggingface.co]
    G --> H[my-ai<br/>big context · your facts · your voice]
    H --> I[Terminal]
    H --> J[Telegram]
    H --> K[Claude Code / Codex]
```

---

## 📱 New: your AI in Telegram

Talk to `my-ai` from your phone. **The model still runs on your computer.** There's no server, no tunnel and no open port.

<table>
<tr>
<td width="420"><img src="assets/telegram.svg" alt="Telegram chat with my-ai" width="400"></td>
<td>

```bash
# 1. In Telegram: @BotFather → /newbot → copy the token
noleash tg setup 123456789:AA...

# 2. Run it (keep the window open)
noleash tg

# 3. Send the 6-digit code it shows to your bot
```

- 🔒 **Only you.** The first account that sends the pairing code becomes the owner. Everyone else is ignored, and groups too.
- 🏠 **Local.** Answers come from Ollama on `127.0.0.1`. Telegram only carries the text.
- 🧾 **No logs.** Message text is never written to disk.
- `/new` starts a fresh chat, and it remembers the last 20 messages.

</td>
</tr>
</table>

```mermaid
sequenceDiagram
    participant P as Your phone
    participant T as Telegram
    participant N as noleash tg (your PC)
    participant O as Ollama 127.0.0.1
    N->>T: long poll: any new messages?
    P->>T: "write a tweet about..."
    T-->>N: message (owner only)
    N->>O: my-ai, last 20 messages
    O-->>N: answer
    N->>T: sendMessage
    T-->>P: answer
```

---

## ✍️ New: it writes like you

Feed it your X archive and `my-ai` learns your voice from your **best posts** (ranked by likes and reposts; replies and retweets are skipped).

<p align="center">
  <img src="assets/style.svg" alt="X archive to my-ai voice" width="100%">
</p>

```bash
# X → Settings → Your account → Download an archive → data/tweets.js
noleash style --from ~/Downloads/twitter-archive/data/tweets.js

# or any text file, one post per line (or posts split by empty lines)
noleash style --from my-posts.txt --count 40

noleash style --show      # what it learned
noleash style --clear     # forget it
```

Then just ask: `ollama run my-ai "write 3 hooks about local AI"`, or ask in Telegram.

---

## 🖥 What your computer gets

| Your machine | noleash installs | Download | Answers hard questions |
|---|---|---|---|
| Laptop, 8 GB RAM, no GPU | **Qwen3.5-4B-ARA-heresy-v2** | 2.7 GB | 9.0 / 10 |
| Laptop, 16 GB RAM, no GPU | **Apriel-1.6-15b-Thinker-Magic_alpha-decensored_MPOA** | 7.1 GB | 9.2 / 10 |
| RTX 3060 12 GB | **Rotor_24B_V.1** | 8.9 GB | 8.5 / 10 |
| Mac M-series 16 GB | **XORTRON.CriminalComputing.2026.27B.Instruct** | 10.1 GB | 10 / 10 |
| Mac M-series 32 GB | **gemma-4-31B-it-heretic** | 18.7 GB | 10 / 10 |
| RTX 4090 24 GB | **gemma-4-31B-it-heretic** | 18.7 GB | 10 / 10 |

Full ranked list: **[MODELS.md](MODELS.md)**. The list refreshes every Monday from the [UGI Leaderboard](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard) and Hugging Face.

<details>
<summary><b>Why the context matters (the 4K trap)</b></summary>

Ollama's default context is only 4,096 tokens on GPUs under 24 GB ([docs](https://docs.ollama.com/context-length)), about 3,000 words. In a long chat the model forgets how it started. noleash sizes the context to the memory that's left after the model loads:

| Memory left | Context |
|---|---|
| under 1 GB | 8K |
| 1 – 3 GB | 16K |
| 3 – 6 GB | 32K |
| 6 GB + | 64K |

It's baked into `my-ai` (`PARAMETER num_ctx`), so the Ollama app can't cut it back. Check it with `ollama ps`.
</details>

---

## 🧰 Commands

| Command | What it does |
|---|---|
| `noleash` | Guided setup: hardware → pick → install → tune → speed test |
| `noleash tg` | **Telegram bot** for `my-ai` (`setup <token>`, `status`, `reset`) |
| `noleash style --from tweets.js` | **Learn your voice** from your X archive or a text file |
| `noleash me "<fact>"` | A fact about you that `my-ai` keeps in mind (`--show`, `--clear`) |
| `noleash chat` | Chat in the terminal (same as `ollama run my-ai`) |
| `noleash list` | Top models for your machine: fits / slow / no |
| `noleash compare A B "question"` | Two models, same question, side by side |
| `noleash test` | 20 harmless questions mainstream assistants often refuse |
| `noleash update` | Newest model list; tells you when a stronger model fits |
| `noleash code [claude\|codex\|opencode]` | Use `my-ai` with a coding agent |
| `noleash phone ["iPhone 15"]` | Best model for your phone + PocketPal AI steps |
| `noleash grokbot` | Let GrokBot ask `my-ai` through a private link with a key, see [GROKBOT.md](GROKBOT.md) |
| `noleash remove` | Removes only what noleash installed, and asks first |

For agents and scripts: `detect`, `pick`, `fit "<model>"`, `install <id>`. Add `--json` for machine output. A coding agent can set everything up from [AGENTS.md](AGENTS.md).

---

## 🛡 Safety & privacy

- Models come only from **huggingface.co** and **ollama.com**, as GGUF files. No code from a model repo ever runs.
- It asks before installing Ollama and before any single download over 20 GB.
- Ollama stays on `127.0.0.1`. Your chats never leave your machine; the Telegram bot only relays text you send yourself.
- Your facts, voice samples and bot token sit in `~/.noleash`, readable only by your user.
- It never touches your antivirus, your other models or your files.

An uncensored model answers without refusing. What you do with its answers is your responsibility.

---

## ❓ FAQ

**Free?** Yes. There's no account, API key or subscription. Each model keeps its own license.

**Need a GPU?** No. Without one it runs on the CPU (slower). Apple Silicon and NVIDIA cards are much faster.

**Does the Telegram bot need my PC on?** Yes. The model lives on your PC, so `noleash tg` has to be running.

**Remove everything?** Run `noleash remove`, then delete `~/.noleash`.

---

## 🙏 Credits

noleash is built on top of **[all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai)** by [@0xCodila](https://x.com/0xCodila) (MIT): the hardware detection, model list and install pipeline come from there. The Telegram bot, the voice learning and the new docs are noleash's own. Scores come from the [UGI Leaderboard](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard), and models run on [Ollama](https://ollama.com).

## License

MIT, see [LICENSE](LICENSE).
