This page walks through what happens from your first `llamdrop` command to your first AI conversation.

---

## Step 1 — First Launch

Type `llamdrop` and press Enter. On your very first launch, llamdrop runs the **Dynamic Backend Prober** (when `llama-cli` is available) and shows a one-time **Welcome / Device Profile card** detailing what it detected:

- RAM total, available, swap/zram, and effective headroom
- CPU chip name (80+ Android SoC codes mapped, e.g. `MT6853V` → `Dimensity 800U`)
- CPU core layout (big.LITTLE aware — skips slow efficiency cores on phones)
- CPU instruction flags (`AVX2`, `AVX512`, `NEON`)
- GPU vendor and whether GPU acceleration is usable
- Free disk storage, OS/distro, and architecture
- Your **device tier** (`Micro < 2GB` / `Low 2–4GB` / `Low-Mid 4–6GB` / `Mid 6–12GB` / `High 12GB+`)
- Backend selected (`llama.cpp` CPU, CUDA, ROCm, Vulkan, IPEX-LLM, or Ollama)
- Recommended starter models for your device tier

This welcome screen runs once (`~/.llamdrop/.welcomed`). On subsequent launches, hardware detection runs once at startup and powers every menu.

---

## Step 2 — Main Menu

Navigate with `↑` / `↓` arrow keys, select with `Enter`, or press `Q` / `Esc` to quit.

| Option | What it does |
|---|---|
| 🚀 Start chatting | Pick a local GGUF model and start chatting |
| ⬇️ Browse & download | Browse the 26-model curated catalog filtered to your tier & live RAM |
| 🔎 Search HuggingFace | Search public GGUF repos or paste a direct HuggingFace URL |
| 📂 My downloaded models | Launch managed/device GGUFs, scan storage, or delete with `X<n>` |
| 💾 Resume saved session | Resume a saved conversation or delete with `D<n>` |
| 🤖 Ollama Chat | Shown automatically when a local Ollama server is running |
| 🔧 Device info | Full hardware profile, tier, GPU decision, runtime flags & live RAM dashboard |
| 🩺 Doctor | Run diagnostics, cleanup partials, or press `[F]` to auto-repair |
| ⚙️ Config | Interactive editor for `~/.llamdrop/config.json` (with `auto` and `[R]` reset) |
| 🆙 Update App | Pull the latest published GitHub Release (`llamdrop update`) |
| ⚡ Update Engine | Update the underlying `llama.cpp` binary independently |
| 🌐 Language / भाषा | Switch UI language (`English`, `Hindi`, `Spanish`, `Portuguese`, `Arabic`) |
| ❓ Help | In-app quick-start guide and slash commands |

The top bar shows your hardware summary, colour-coded live RAM bar, battery percentage, `llama.cpp` + GPU status, and any available release update notice.

---

## Step 3 — Browse and Pick a Model

Select **Browse & download**. By default you see models tailored to **your device tier and current RAM**. Each entry shows:

- Model name, parameter count, verified badge (`✓`), and categories
- Selected quantization (`Q8_0` → `Q2_K` / `IQ2_M`), download size, and minimum RAM
- Fit status: **Great fit** / **Good fit** / **Tight on RAM** (or **EXCEEDS RAM** when unhidden)
- `⚡ Xt/s` benchmark speed (rolling average from up to 5 previous chat runs)

**Browser filters & hotkeys:**
- **`[C]`** — cycle Category (`All`, `💬 Chat`, `💻 Coding`, `🧠 Reasoning`, `🌐 Multilingual`, `⚡ Fast`, `🔢 Math`)
- **`[P]`** — cycle Provider (`All`, `Alibaba`, `Meta`, `Google`, `Microsoft`, `DeepSeek`, `Mistral`, `Cohere`, `HuggingFace`, `Other`)
- **`[U]`** — toggle hiding/showing models that exceed your tier or RAM (**EXCEEDS RAM** warning shown before download)
- **`[Q]`** / **`Esc`** — return to main menu

**Recommended starting points:**
- **Under 2 GB RAM (`Micro`):** `Qwen3 0.6B`, `SmolLM2 135M` / `360M`, `Gemma 3 1B`
- **2–4 GB RAM (`Low`):** `Qwen2.5 1.5B`, `Qwen3 1.7B`, `Llama 3.2 1B`, `Phi-4 Mini 3.8B`
- **4–6 GB RAM (`Low-Mid`):** `SmolLM3 3B`, `Llama 3.2 3B`, `Qwen2.5 3B`, `Mistral 7B v0.3`
- **6 GB+ RAM (`Mid` / `High`):** `Qwen3 8B`, `Llama 3.1 8B`, `Gemma 3 12B`, `Mistral NeMo 12B`

---

## Step 4 — Download

Press `Enter` on a model. llamdrop:

1. Re-checks live available RAM (minus safety buffer) and picks the best quantization that fits (`Q8_0` → `Q2_K`)
2. Validates the HuggingFace repository ID and target filename via `modules/validation.py`
3. Checks available disk storage before downloading
4. Downloads with a live progress bar + ETA (`wget` or Python `urllib` with HTTP `Range` auto-resume and up to 5 retries)
5. Verifies the downloaded file size against remote `Content-Length`
6. Deletes incomplete partial files immediately if you cancel with `Ctrl+C` (and `llamdrop doctor --cleanup` removes any orphaned partials later)

---

## Step 5 — Chat

Before inference starts, llamdrop prints the exact runtime flags (`threads`, `context`, `batch`, `gpu_layers`, `mmap`) and lets you optionally attach a file (`.txt`, `.md`, `.pdf`, `.csv`, `.json`, or code) for focused-mode chat.

```text
  You: hello

  🦙  Hello! How can I help you today?

🟢 RAM: 2.4GB free
  You: 
```

### Chat commands

| Command | Action |
|---|---|
| `/help` | Show available chat commands |
| `/save` | Save conversation to `~/.llamdrop/sessions/` |
| `/export` | Export chat as `llamdrop-<model>-<timestamp>.md` in Downloads (or `~/.llamdrop/exports`) |
| `/trim` | Manually trim old middle turns to free RAM (preserving opening exchange) |
| `/clear` | Clear conversation history |
| `/ram` | Show current colour-coded live RAM status |
| `/quit` | Prompt to save and exit chat (aliases: `/exit`, `/q`) |

### Automatic & Advanced features

- **RAM-aware context trimming** — background watcher monitors live RAM every 1.5s during inference; automatically trims middle history when RAM drops below `1.5 GB` (`LOW`) or `0.8 GB` (`CRITICAL`), always keeping your opening exchange intact
- **Battery guard & tracking** — warns before starting chat when battery drops below `warn_battery_below` (default `15%`, bypassable via `allow_thermal_melt`) and reports per-response `%` battery drop on Android
- **Session auto-save** — saves automatically every 5 exchanges (10 messages) when `auto_save_sessions` is enabled
- **Interactive Config editor** — edit `threads`, `context_size`, `batch_size`, `max_tokens`, `temperature`, `system_prompt`, `auto_save_sessions`, `warn_battery_below`, `backend`, and `allow_thermal_melt` right inside the TUI
- **Auto-healing Doctor** — press `[F]` inside `llamdrop doctor` to repair broken binaries, missing directories, corrupted `models.json`, invalid `config.json`, or Termux storage permissions

---

## Step 6 — Resume & Manage Local Models

- **My downloaded models:** Select a model number to launch chat, or type `X<number>` (e.g., `X1`) to delete a managed model stored under `~/.llamdrop/models/`.
- **Resume saved session:** Select a session number to reload full conversation history, or type `D<number>` (e.g., `D2`) to delete a saved session.

---

## Next Steps

- [Model Catalog](Model-Catalog) — all 26 curated models with tiers, min RAM, and prompt templates
- [FAQ & Troubleshooting](FAQ-and-Troubleshooting) — if something didn't work
- [Device Compatibility](Device-Compatibility) — tested phones, SBCs, and Linux laptops
