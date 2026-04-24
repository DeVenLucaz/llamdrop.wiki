# How It Works

This page covers llamdrop's internal architecture, modules, and the key design decisions behind them.

---

## Technology Stack

| Component | Details |
|---|---|
| Language | Python 3.8+ (compatible with older Termux Python versions) |
| Inference engine | llama.cpp (prebuilt binary, no compilation required) |
| Model format | GGUF — the universal standard for local LLMs |
| UI | Terminal-based interactive menus (`curses` + `rich`) |
| Download | `wget` or `curl` (already available in Termux) |
| RAM detection | Reads `/proc/meminfo` directly — no extra tools needed |
| Model source | HuggingFace direct URLs — no login, no API key |
| Config storage | Local JSON files in `~/llamdrop/` |

---

## Module Overview

```
llamdrop/
├── llamdrop.py          # Main entry point — menu, routing, banner
├── install.sh           # One-line installer
├── models.json          # Verified model catalog
└── modules/
    ├── device.py        # Hardware detection
    ├── browser.py       # Model browser UI (catalog + HF search)
    ├── downloader.py    # Resilient downloader with resume and retry
    ├── launcher.py      # llama.cpp wrapper with auto-tuned flags
    ├── chat.py          # Chat loop with context trimming and RAM monitor
    ├── hf_search.py     # Live HuggingFace search integration
    ├── ram_monitor.py   # RAM reading, live bar, warning logic
    ├── updater.py       # Background catalog update checker
    └── i18n.py          # Multi-language UI string system
```

---

## Module Details

### `device.py` — Hardware Detection

On first run (and on demand via the Device Info menu), llamdrop silently reads your hardware from Linux's standard system files:

- **RAM:** reads `MemTotal` and `MemAvailable` from `/proc/meminfo`
- **CPU:** reads core count and chip name from `/proc/cpuinfo`
- **OS:** detects Android/Termux vs. standard Linux vs. Raspberry Pi
- **Storage:** checks free disk space in the `~/llamdrop/` directory
- **Architecture:** detects ARM64 vs. x86_64 for binary selection

The result is a device profile saved locally and used for every subsequent decision. No data leaves your device.

---

### `browser.py` — Model Browser

The browser has two modes accessible from the main menu:

**Verified catalog mode:** Reads `models.json`, filters models to those your current available RAM can support, and displays them in a scrollable curses UI. Shows name, size, tier, RAM requirement, what it's good for, and download status.

**Live HuggingFace search mode:** Queries the HuggingFace API for GGUF models matching your search term, fetches metadata, estimates RAM requirements from file size and quantization suffix, and displays results marked as unverified.

---

### `downloader.py` — Resilient Downloader

Before starting any download, the downloader:

1. Re-checks available RAM at that exact moment
2. Applies the RAM selection algorithm (see below) to confirm or adjust quantization
3. Checks available storage against download size
4. Constructs the direct HuggingFace download URL

During download:
- Shows a progress bar with speed and estimated time remaining
- Writes to a `.part` temp file
- On connection drop or interruption, the partial file is preserved and resumed automatically on the next run using HTTP range requests

After download:
- Verifies the file size against the expected size to catch incomplete downloads

---

### `launcher.py` — Auto-Tuned llama.cpp Wrapper

When you launch a model, llamdrop builds the `llama.cpp` command automatically rather than exposing raw flags. It sets:

| Flag | How llamdrop sets it |
|---|---|
| `--threads` | Set to the number of physical CPU cores detected |
| `--ctx-size` | Capped at 2048 tokens by default to prevent RAM spikes |
| `--batch-size` | Tuned down for mid-range chips |
| `--n-gpu-layers` | Set to 0 (CPU only) in v0.3. Vulkan support planned for v0.4. |

The binary used is a prebuilt `llama.cpp` downloaded during install, matched to your architecture (ARM64 or x86_64).

---

### `chat.py` — Chat Loop

The chat loop handles:

- **Input/output:** Streams model responses as they generate
- **Context trimming:** Tracks conversation length in tokens. When approaching the context limit, trims the oldest messages automatically and notifies you. This is the primary cause of OOM crashes in other tools.
- **RAM monitoring:** Polls `MemAvailable` periodically during chat. If free RAM drops below a safe threshold, shows a warning and offers to trim context immediately.
- **Session save/load:** Conversations can be saved as JSON and resumed in a future session.

---

### `ram_monitor.py` — RAM Reading

Reads `/proc/meminfo` directly. No external tools required. Used by both the device profiler (at startup) and the live chat monitor (during conversation).

---

### `hf_search.py` — HuggingFace Search

Queries the HuggingFace model hub API for GGUF-format models. Parses file sizes and quantization type from filenames to estimate RAM requirements. Results are clearly marked as unverified in the UI.

---

### `i18n.py` — Multi-Language UI

All UI strings are stored in a translation table inside `i18n.py`. The active language is saved in the local config. Currently supported: English and Hindi. Community translations are welcome — see [Contributing](Contributing).

---

### `updater.py` — Background Updater

Runs in a background thread at startup. Checks the GitHub repo for a newer version of `models.json` and downloads it if available. Also checks for a new llamdrop version. Any pending notices are shown as a non-blocking banner at the top of the home screen.

---

## RAM Decision Algorithm

This logic runs before every download and every model launch:

```
1. Read MemAvailable from /proc/meminfo
2. Subtract 800 MB safety buffer (the OS needs headroom)
3. Compare usable RAM against model variant requirements:
   - If usable >= Q4_K_M requirement  →  use Q4_K_M (best quality)
   - If usable >= Q2_K requirement    →  use Q2_K (safe fallback)
   - If usable < Q2_K requirement     →  warn user, suggest closing apps
4. If RAM drops >20% during chat     →  show warning, offer context trim
```

The 800 MB buffer is conservative by design. Android's OOM killer is aggressive, and giving the OS headroom reduces mid-conversation kills.

---

## Why llama.cpp

llama.cpp is the most widely supported inference engine for running GGUF models on CPU with minimal RAM. It has ARM64 optimization, active maintenance, and prebuilt binaries available for all target platforms. It does not require a GPU.

## Why GGUF

GGUF is the universal format for quantized local LLMs. All major model providers publish GGUF versions. It supports multiple quantization levels in a single file family. HuggingFace hosts thousands of GGUF models downloadable without login.
