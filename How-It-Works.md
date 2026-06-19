This page covers llamdrop's internal architecture, modules, and key design decisions.

---

## Technology Stack

| Component | Details |
|---|---|
| Language | Python 3.8+ |
| Inference engine | llama.cpp (prebuilt binary, no compilation required) |
| Ollama backend | Auto-detected on Linux for GPU-accelerated inference |
| Model format | GGUF |
| UI | Terminal curses menus |
| RAM detection | Reads `/proc/meminfo` directly via shared `read_available_ram_gb()` in `specs.py` |
| Battery detection | Reads `/sys/class/power_supply/battery/` |
| Model source | HuggingFace direct URLs — no login, no API key |
| Config | Local JSON files in `~/.llamdrop/` |

---

## Module Overview

```text
llamdrop/
├── llamdrop.py          # Main entry point — menu, routing, CLI commands
├── install.sh           # One-line installer (Linux / Android / Raspberry Pi)
├── models.json          # Verified model catalog
└── modules/
    ├── specs.py         # Full device profiling — DeviceProfile dataclass, tier, backend, flags
    ├── device.py        # Hardware detection bridge + legacy compatibility
    ├── browser.py       # Curses model browser — catalog + HF search + benchmarks
    ├── downloader.py    # Resilient downloader + phone-wide GGUF scanner
    ├── launcher.py      # llama.cpp wrapper + DeviceProfile-aware
    ├── chat.py          # Chat loop — context trim, RAM monitor, prompt formats
    ├── ram_monitor.py   # RAM reading utilities
    ├── hf_search.py     # Live HuggingFace search
    ├── i18n.py          # Multi-language UI strings (EN/HI/ES/PT/AR)
    ├── updater.py       # Self-update + background catalog checker
    ├── benchmarks.py    # Tokens/sec score storage (rolling average, last 5 runs)
    ├── doctor.py        # Install health checker (+ auto-healing)
    ├── config.py        # User config file — mtime-aware hot-reload
    ├── battery.py       # Battery monitoring during inference
    ├── filecontext.py   # File attachment for chat context
    ├── prober.py        # Dynamic backend probing (CPU vs Vulkan benchmarking)
    └── backends/
        ├── __init__.py  # Backends package
        └── ollama.py    # Ollama HTTP backend (auto-detected)
```

---

## Key Design Decisions

### DeviceProfile — Single Source of Truth
All device knowledge is captured once at startup into a `DeviceProfile` dataclass in `specs.py`. This includes tier, backend selection, thread count, context size, GPU flags, and more. Every other module receives this object — there is no repeated hardware detection mid-session.

### Prebuilt Binary
llama.cpp is downloaded as a prebuilt binary during install. No compilation. This was the core problem that blocked most phone users — compilation fails on Android/Termux. By shipping prebuilts for ARM64, x86_64, CUDA, ROCm, Vulkan, and Linux Ollama, llamdrop works on first try. The installer verifies the binary via SHA-256 checksum before accepting it. You can now update the engine independently from the main app via `[Update Engine]`.

### Dynamic Backend Probing
On first run, llamdrop triggers a 10-second micro-benchmark with a dummy 15M parameter model (`prober.py`). It compares CPU speeds vs. Vulkan speeds to definitively determine the fastest stable backend for your exact hardware, taking the guesswork out of GPU offloading.

### Chat Output Filtering
llamdrop captures all llama-cli output and applies a clean extraction pipeline:
1. Timing stats line signals end of real response — collection stops there
2. Everything before the assistant marker is prompt echo → discarded
3. Format boundary tags (`<|im_start|>`, `<|im_end|>`, etc.) stripped from response
4. Noise filter applied **only to stderr** — stdout is passed through untouched so model responses are never corrupted

### RAM Decision Algorithm
1. Read MemAvailable from `/proc/meminfo`
2. Subtract safety buffer (1.4× overhead for KV cache accuracy)
3. Pick best quantization variant that fits (Q5 > Q4 > IQ3 > IQ2 > Q2)
4. During chat — background thread polls RAM every 1.5 seconds
5. If RAM hits critical (<0.8GB) mid-inference — auto-trim to 2 recent turns after response
6. If RAM hits low (<1.5GB) — auto-trim to 4 recent turns
7. First exchange is **always preserved** — trimming removes from the middle, not the tail

### Device-Aware Model Browser
Every model in `models.json` has a `min_device_level` and `max_device_level`. You only see models that make sense for your hardware. The catalog now dynamically fetches updates in the background on launch, so you always see new models even without a full app update.

### Config File & Hot-Reload
`~/.llamdrop/config.json` lets power users override any auto-detected setting, like forcing a `backend` or enabling `allow_thermal_melt` to ignore battery safety thresholds. The config module tracks the file's mtime — if you edit the file while llamdrop is running, changes are picked up on the next launch without restarting.

### Self-Update & Auto-Healing
`llamdrop update` pulls code files from GitHub using atomic writes. Models, sessions, and bin/ are never touched. If the install gets corrupted, the new `llamdrop doctor` has an auto-fix `[F]` key to repair broken binaries or configs.

---

## Chat Auto-Save

The auto-save threshold is defined as `_AUTOSAVE_EVERY_TURNS = 10` in `chat.py`. This counts both user and assistant turns, so it saves every **5 exchanges**. 

---

## Background GGUF Scanner

When you open My Downloaded Models, llamdrop scans your storage directories for existing `.gguf` files. This runs in a background thread — the UI stays responsive with a live counter. Files under 50MB are ignored as incomplete.
