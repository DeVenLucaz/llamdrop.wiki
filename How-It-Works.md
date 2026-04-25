# How It Works

This page covers llamdrop's internal architecture, modules, and key design decisions.

---

## Technology Stack

| Component | Details |
|---|---|
| Language | Python 3.8+ |
| Inference engine | llama.cpp (prebuilt binary, no compilation required) |
| Model format | GGUF |
| UI | Terminal curses menus |
| RAM detection | Reads `/proc/meminfo` directly |
| Battery detection | Reads `/sys/class/power_supply/battery/` |
| Model source | HuggingFace direct URLs — no login, no API key |
| Config | Local JSON files in `~/.llamdrop/` |

---

## Module Overview

```
llamdrop/
├── llamdrop.py       # Main entry point — menu, routing, CLI commands
├── install.sh        # One-line installer
├── models.json       # Verified model catalog with prompt formats
└── modules/
    ├── device.py     # Hardware detection (RAM, CPU, OS, architecture)
    ├── browser.py    # Curses model browser — catalog + HF search + benchmarks
    ├── downloader.py # Resilient downloader + phone-wide GGUF scanner
    ├── launcher.py   # llama.cpp wrapper + Vulkan GPU detection
    ├── chat.py       # Chat loop — context trim, RAM monitor, prompt formats
    ├── ram_monitor.py# RAM reading utilities
    ├── hf_search.py  # Live HuggingFace search
    ├── i18n.py       # Multi-language UI strings
    ├── updater.py    # Self-update + background catalog checker
    ├── benchmarks.py # Tokens/sec score storage and display
    ├── doctor.py     # Install health checker
    ├── config.py     # User config file — override auto-detected settings
    └── battery.py    # Battery monitoring during inference
```

---

## Key Design Decisions

### Prebuilt Binary
llama.cpp is downloaded as a prebuilt binary during install. No compilation. This was the core problem that blocked most phone users — compilation fails on Android/Termux. By shipping prebuilts for ARM64 and x86_64, llamdrop works on first try.

### Direct Terminal Handoff
Chat works by building the prompt, writing it to a temp file, and calling llama-cli with `--single-turn`. llamdrop captures stdout and stderr, filters out noise (banner, memory stats, prompt echo), and prints only the model's response. This is simpler and more reliable than a server/API approach.

### Prompt Format Auto-Detection
Different models use different chat templates. llamdrop reads `prompt_format` from `models.json` and builds the correct prompt automatically — ChatML for Qwen/SmolLM2, Llama3 format for Llama/Mistral, Gemma format for Gemma 2, Phi3 format for Phi-3/3.5. Without this, models would receive malformed prompts and give degraded responses.

### RAM Decision Algorithm
Runs before every download and every launch:
1. Read MemAvailable from `/proc/meminfo`
2. Subtract 400MB safety buffer
3. Pick best quantization variant that fits (Q5 > Q4 > Q2)
4. During chat — background thread polls RAM every 1.5 seconds
5. If RAM hits critical (<0.8GB) mid-inference — auto-trim to 2 turns after response
6. If RAM hits low (<1.5GB) — auto-trim to 4 turns

### Config File
`~/.llamdrop/config.json` lets power users override any auto-detected setting without editing code. The file is created with defaults on first install. Auto-detection fills any key not in the file — delete a key to go back to auto.

### Self-Update
`llamdrop update` pulls every code file from GitHub using atomic writes (temp file → rename). Models, sessions, and bin/ are never touched. UPDATE_FILES in updater.py lists exactly what gets updated — adding new modules requires updating this list.

---

## Chat Output Filtering

llama-cli prints a lot of noise: banner art, backend load messages, memory breakdown stats, and the full prompt echo. llamdrop captures all output via pipes, then:

1. Splits on the last occurrence of the assistant marker (`<|im_start|>assistant` for ChatML, etc.)
2. Everything before the marker = prompt echo → discarded
3. Everything after = model response → filtered for any remaining noise lines → printed

This gives clean output without needing `--no-display-prompt` to work reliably (which varies by llama.cpp build).
