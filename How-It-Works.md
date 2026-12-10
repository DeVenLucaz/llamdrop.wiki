This page covers llamdrop's internal architecture, modules, security boundaries, and design decisions as of **v0.10.5**.

---

## Technology Stack

| Component | Details |
|---|---|
| Language | Python 3.10+ (core runtime uses stdlib only; `pdfminer.six` optional for PDFs) |
| Inference engine | `llama.cpp` (`llama-cli` prebuilt binary — no compilation required) |
| Ollama backend | Auto-detected on Linux for GPU-accelerated inference |
| Model format | GGUF |
| UI | Terminal `curses` menus |
| RAM detection | Reads `/proc/meminfo` via shared `read_available_ram_gb()` / `read_ram_full()` |
| Battery detection | Reads `/sys/class/power_supply/battery/` (and Android Termux APIs where available) |
| Validation & safety | Centralized boundary validation in `modules/validation.py` |
| Logging | Rotating file logger at `~/.llamdrop/logs/llamdrop.log` (`modules/logger.py`) |
| Testing & CI | `unittest` / `pytest` (58 tests, 45%+ coverage gate), `ruff`, `mypy`, `bandit`, `pip-audit` |

---

## Module Architecture (`< 500 LOC` per file)

```text
llamdrop/
├── llamdrop.py                  # Main entrypoint & CLI (specs, doctor, update, version, help)
├── install.sh                   # Release-pinned installer (Termux / Linux / RPi)
├── models.json                  # Curated 26-model catalog across 5 tiers
├── pyproject.toml               # PEP 621 metadata + ruff / mypy / bandit / pytest / coverage config
├── requirements.txt / .lock     # Runtime manifest (stdlib only)
├── requirements-dev.txt         # Dev/CI tools (pytest, pytest-cov, ruff, mypy, bandit, pip-audit)
├── .env.example                 # Optional log & release env overrides
├── Dockerfile / .devcontainer/  # Container & VS Code DevContainer setup
├── .github/                     # dependabot.yml & CI workflows (code-check, release-validation, test-linux)
└── modules/
    ├── tui_menu.py              # Curses main menu & banner display
    ├── views.py                 # Interactive screens (HF search, device info, local models, sessions, Ollama)
    ├── specs.py / specs_types.py / hw_detect.py / specs_format.py
    │                            # Hardware probing, 5-tier classification & DeviceProfile formatting
    ├── device.py                # Hardware detection bridge + legacy dict compatibility
    ├── validation.py            # HF repo IDs, HTTPS URLs, filenames, sessions & safe path checks
    ├── logger.py                # Rotating file logger with non-fatal fallback
    ├── browser.py               # Curated catalog browser ([C] category, [P] provider, [U] unhide)
    ├── downloader.py / download_transport.py
    │                            # Live-RAM quant picker, GGUF scanner, Range resume & progress bar
    ├── launcher.py              # llama-cli discovery, Vulkan/mmap/IQ-quant launch flags
    ├── prober.py                # 10-second CPU vs Vulkan micro-benchmark prober
    ├── chat.py / chat_ui.py / prompts.py / inference.py
    │                            # Chat loop, slash commands, prompt builders, non-blocking runner & export
    ├── ram_monitor.py           # Live RAM formatting & background inference monitor
    ├── hf_search.py             # Live HuggingFace trending GGUF search & direct URL parser
    ├── i18n.py                  # UI strings (EN, HI, ES, PT, AR)
    ├── updater.py               # Release-pinned self-update, engine update & catalog refresh
    ├── benchmarks.py            # Tokens/sec rolling 5-run benchmark store
    ├── doctor.py / doctor_checks.py
    │                            # Install diagnostics, partial cleanup & release-pinned auto-fix ([F])
    ├── config.py                # Schema-validated ~/.llamdrop/config.json with mtime hot-reload
    ├── battery.py               # Battery % tracking & per-inference drop telemetry
    ├── filecontext.py           # Focused file attachment (.txt, .md, .pdf, .csv, .json)
    └── backends/ollama.py       # Local Ollama HTTP backend
```

---

## Key Design Decisions

### `DeviceProfile` — Single Source of Truth
All hardware traits (platform, total/available/effective RAM, CPU topology, instruction flags, GPU usability, tier, backend, threads, context size, batch size) are captured once at startup into `DeviceProfile` (`modules/specs_types.py` / `specs.py`). Downstream modules consume this object instead of re-probing hardware repeatedly.

### Prebuilt Binary & Release-Pinned Distribution
- **Zero-compilation binaries:** `install.sh` fetches prebuilt `llama.cpp` tarballs for ARM64 Android, ARM64 Linux, or x86_64 CPU/Vulkan/ROCm builds and verifies `.sha256` checksums when published.
- **Release-pinned scripts:** Since `v0.10.4`, `install.sh`, `llamdrop update`, `models.json` catalog refreshes, and `doctor` repairs all resolve the latest published GitHub Release (`/releases/latest`) rather than reading raw commits from `main`.
- **Independent engine updates:** `Update Engine` in the main menu updates `llama.cpp` separately from llamdrop's Python files.

### Dynamic Backend Probing
On first launch when `llama-cli` is installed, `modules/prober.py` runs a quick benchmark comparing CPU (`-ngl 0`) and Vulkan (`-ngl 999`) with a 15M test model, saving the faster stable choice to `~/.llamdrop/config.json`.

### Boundary Validation (`modules/validation.py`)
Untrusted inputs pass through centralized boundary checks before touching the network or filesystem:
- `validate_hf_repo_id()` — strictly validates `owner/repo` slugs
- `validate_https_url()` / `validate_hf_url()` — enforces safe HTTPS schemes/hosts
- `sanitize_filename()` / `validate_session_name()` — prevents path separators and traversal tokens
- `resolve_safe_path()` — verifies resolved targets remain inside their intended directory (`~/.llamdrop/models/`, `~/.llamdrop/sessions/`)

### Chat Output Filtering
`modules/prompts.py` & `modules/inference.py` clean `llama-cli` output:
1. Collect stdout/stderr cleanly in non-blocking readers without starving the thinking spinner
2. Strip prompt echo, format boundary tags (`<|im_start|>`, `<|im_end|>`, etc.), banners, and timing stats from the model reply
3. Keep noise filtering scoped so model content isn't corrupted

### RAM Decision Algorithm
1. Read `MemAvailable` from `/proc/meminfo` (plus zram/swap weighting in `hw_detect.py`)
2. Reserve safety headroom (`avail_ram - 0.5 GB` in `browser.py`, `avail_ram - 0.4 GB` in `downloader.py`)
3. Pick highest fitting variant in `_PREF_QUANT_ORDER` (`Q8_0` → `IQ2_M` / `Q2_K`)
4. During chat, `_InferenceRamWatcher` polls RAM every `1.5s`; `should_trim()` triggers middle-turn trimming at `< 1.5 GB` (`keep_turns=4`) and `< 0.8 GB` (`keep_turns=2`), always preserving the opening exchange (`anchor = 2`)

### Device-Aware Model Browser
Catalog entries use `min_tier` and `max_tier` (`micro`, `low`, `low_mid`, `mid`, `high`). Users only see models matching their tier unless they press `[U]` to unhide larger models or use live HuggingFace search. Freshness compares modification times between bundled `models.json` and `~/.llamdrop/models.json`.

### Config Hot-Reload & Structured Logging
`~/.llamdrop/config.json` supports mtime-aware hot-reloading, range/type clamping against `CONFIG_SCHEMA`, interactive editing inside TUI **Config**, and generates `~/.llamdrop/config_README.txt`. Diagnostics are logged to `~/.llamdrop/logs/llamdrop.log` unless disabled (`LLAMDROP_DISABLE_FILE_LOG=1`).

---

## Chat Auto-Save & GGUF Scanner

- **Auto-save:** `autosave_every_turns = 10` in `modules/chat.py` (saves every **5 exchanges**).
- **Device GGUF scanner:** `downloader.py` scans common directories in a background thread (`SCAN_PATHS`), ignoring dummy probe files and files under `50 MB`.
