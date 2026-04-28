This page covers llamdrop's internal architecture, modules, and key design decisions.

---

## Technology Stack

| Component | Details |
|---|---|
| Language | Python 3.8+ |
| Inference engine | llama.cpp (prebuilt binary, no compilation required) |
| Ollama backend | Auto-detected on Linux/macOS for GPU-accelerated inference |
| Model format | GGUF |
| UI | Terminal curses menus |
| RAM detection | Reads `/proc/meminfo` directly via shared `read_available_ram_gb()` in `specs.py` |
| Battery detection | Reads `/sys/class/power_supply/battery/` |
| Model source | HuggingFace direct URLs — no login, no API key |
| Config | Local JSON files in `~/.llamdrop/` |

---

## Module Overview

```
llamdrop/
├── llamdrop.py          # Main entry point — menu, routing, CLI commands
├── install.sh           # One-line installer (Linux / Android / macOS / WSL)
├── install.ps1          # Native Windows PowerShell installer
├── models.json          # Verified model catalog (41 models, 6 tiers)
└── modules/
    ├── specs.py         # Full device profiling — DeviceProfile dataclass, tier, backend, flags
    ├── device.py        # Hardware detection bridge + legacy compatibility
    ├── browser.py       # Curses model browser — catalog + HF search + benchmarks
    ├── downloader.py    # Resilient downloader + phone-wide GGUF scanner
    ├── launcher.py      # llama.cpp wrapper + Vulkan + mmap + DeviceProfile-aware
    ├── chat.py          # Chat loop — context trim, RAM monitor, prompt formats
    ├── ram_monitor.py   # RAM reading utilities
    ├── hf_search.py     # Live HuggingFace search
    ├── i18n.py          # Multi-language UI strings (EN/HI/ES/PT/AR)
    ├── updater.py       # Self-update + background catalog checker
    ├── benchmarks.py    # Tokens/sec score storage (rolling average, last 5 runs)
    ├── doctor.py        # Install health checker (+ Ollama check)
    ├── config.py        # User config file — mtime-aware hot-reload
    ├── battery.py       # Battery monitoring during inference
    ├── filecontext.py   # File attachment for chat context
    └── backends/
        ├── __init__.py  # Backends package
        └── ollama.py    # Ollama HTTP backend (auto-detected)
```

---

## Key Design Decisions

### DeviceProfile — Single Source of Truth
All device knowledge is captured once at startup into a `DeviceProfile` dataclass in `specs.py`. This includes tier, backend selection, thread count, context size, GPU flags, and more. Every other module receives this object — there is no repeated hardware detection mid-session.

Before v0.8, hardware detection ran three separate times at launch, firing subprocess calls to `getprop`, `lspci`, `nvidia-smi`, and others each time. Now it runs exactly once. On slow devices this is a noticeable improvement.

### Prebuilt Binary
llama.cpp is downloaded as a prebuilt binary during install. No compilation. This was the core problem that blocked most phone users — compilation fails on Android/Termux. By shipping prebuilts for ARM64, x86_64, CUDA, ROCm, Vulkan, and Metal (via Ollama), llamdrop works on first try. The installer verifies the binary via SHA-256 checksum before accepting it.

### Prompt Delivery — `-p` Flag, Not stdin
Chat works by building the prompt and passing it via the `-p` flag to llama-cli. On Android, passing prompts via stdin caused some llama.cpp builds to enter interactive mode and print the full startup banner into the chat window. The `-p` flag is the canonical non-interactive method and works on all builds. llamdrop captures stdout and stderr, filters noise, and prints only the model's response.

### Chat Output Filtering
llamdrop captures all llama-cli output and applies a clean extraction pipeline:

1. Timing stats line (`[ Prompt: X t/s | Generation: Y t/s ]`) signals end of real response — collection stops there
2. Everything before the assistant marker is prompt echo → discarded
3. Format boundary tags (`<|im_start|>`, `<|im_end|>`, etc.) stripped from response
4. Noise filter (lines like `llama_`, `ggml_`) applied **only to stderr** — stdout is passed through untouched so model responses containing those strings are never corrupted

### Prompt Format Auto-Detection
Different models use different chat templates. llamdrop reads `prompt_format` from `models.json` and builds the correct prompt — ChatML for Qwen/SmolLM2, Llama3 format for Llama/Mistral, Gemma format for Gemma series, Phi3 format for Phi series. Without this, models receive malformed prompts and give degraded responses.

### Incremental Prompt Buffer
Before v0.8.7, llamdrop rebuilt the entire conversation prompt from scratch on every turn — re-serialising kilobytes of unchanged history every message. Now it keeps an incremental buffer and appends only the new turn. A full rebuild only happens when context is trimmed.

### RAM Decision Algorithm
Runs before every download and every launch:
1. Read MemAvailable from `/proc/meminfo` (one shared function in `specs.py`)
2. Subtract safety buffer (1.4× overhead for KV cache accuracy)
3. Pick best quantization variant that fits (Q5 > Q4 > IQ3 > IQ2 > Q2)
4. During chat — background thread polls RAM every 1.5 seconds
5. If RAM hits critical (<0.8GB) mid-inference — auto-trim to 2 recent turns after response
6. If RAM hits low (<1.5GB) — auto-trim to 4 recent turns
7. First exchange is **always preserved** — trimming removes from the middle, not the tail

### Device-Aware Model Browser
Every model in `models.json` has a `min_device_level` and `max_device_level`. The browser runs the full device compatibility check once when it opens (cached — not re-run on every keypress). Category switching (C key) is a plain in-memory slice. You only see models that make sense for your hardware — a 70B model doesn't appear on a phone; a 135M model doesn't appear on a workstation.

### Cancelled Download Cleanup
If you cancel a download (Ctrl+C), the partial file is deleted immediately. The "My Downloaded Models" screen ignores any `.gguf` file under 50MB — real models are never that small. The green "already downloaded" tick in the browser also checks file size before showing — a partial file never looks complete.

### Ollama Backend
On Linux/desktop and macOS, llamdrop checks for a running Ollama instance at startup. If found, an **Ollama Chat** option appears in the menu and inference is routed through Ollama's HTTP API. On Apple Silicon, this uses Metal GPU acceleration automatically.

### Config File & Hot-Reload
`~/.llamdrop/config.json` lets power users override any auto-detected setting. The config module tracks the file's mtime — if you edit the file while llamdrop is running, changes are picked up on the next launch without restarting.

### Self-Update
`llamdrop update` pulls every code file from GitHub using atomic writes (temp file → rename). Models, sessions, and bin/ are never touched. `UPDATE_FILES` in `updater.py` lists exactly what gets updated — adding new modules requires updating this list. The update resolves the correct install root regardless of where llamdrop was installed.

---

## Chat Auto-Save

The auto-save threshold is defined as `_AUTOSAVE_EVERY_TURNS = 10` in `chat.py`. This counts both user and assistant turns, so it saves every **5 exchanges**. The help text reflects this: "auto-saves every 5 exchanges (10 messages)".

---

## Background GGUF Scanner

When you open My Downloaded Models, llamdrop scans your storage directories (Downloads, Documents, sdcard) for existing `.gguf` files. This runs in a background thread — the UI stays responsive with a live counter (`Scanning... 3 found`). Files under 50MB are ignored as incomplete.
