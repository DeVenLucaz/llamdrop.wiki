---

## Installation

### `curl: command not found`
```bash
pkg install curl -y    # Termux
sudo apt install curl  # Debian/Ubuntu Linux
```

### `llamdrop: command not found` after install
Reload your shell config (or restart your terminal):
```bash
source ~/.bashrc   # bash
source ~/.zshrc    # zsh
```
For `fish`, `install.sh` runs `fish_add_path -U ~/.local/bin` automatically; if needed, run `fish_add_path ~/.local/bin`.

### Installer fails or Python version too old
Check Python version — llamdrop requires **Python 3.10+**:
```bash
python3 --version
pkg install python  # update in Termux if needed
```

### `llamdrop doctor` reports issues
Run `llamdrop doctor` and inspect each check. Inside the interactive summary, press **`[F]`** to attempt automatic repair (re-downloads `llama-cli` / `models.json` from the latest GitHub Release, fixes `~/.llamdrop` directories, resets invalid `config.json`, or triggers `termux-setup-storage`).

---

## Downloads

### Download keeps stopping
llamdrop auto-resumes using HTTP `Range` requests (`wget -c` / `urllib`) and retries up to 5 times. Re-select the model to pick up where you left off.

### "Download may be incomplete" / partial `.gguf` files
Run cleanup to remove incomplete `.gguf` files (< 50 MB) automatically:
```bash
llamdrop doctor --cleanup
```
Or delete a specific file manually:
```bash
rm ~/.llamdrop/models/<model-filename>.gguf
```

### "Not enough storage" warning
Check downloaded model sizes in `~/.llamdrop/models/` or open **My downloaded models** in the TUI and type `X<number>` (e.g. `X1`) to delete unused managed models.

---

## Chat

### Broken output or banner bleed with custom HuggingFace models
Uncensored or custom community GGUFs sometimes omit proper `tokenizer_config.json` / template conventions or use an unexpected prompt style. Stick to verified catalog models for guaranteed template matching, or report template quirks with the exact repo ID.

### Model loads but crashes immediately
Almost always out-of-memory (OOM):
1. Close background apps before launching
2. Choose a smaller model or lower quantization
3. Check free RAM + zram via `llamdrop specs`

### Responses are slow
Normal for CPU-only inference on phones or older CPUs:

| Device | Typical CPU Speed |
|---|---|
| 4–6 GB RAM phone | 5–15 t/s |
| 8 GB RAM phone | 15–30 t/s |
| Raspberry Pi 4 | 3–8 t/s |
| Linux laptop / GPU | 20–60+ t/s |

Run `llamdrop doctor` to confirm `llama-cli` is healthy and check your selected backend with `llamdrop specs`.

### "Context trimmed" message
When available RAM falls below `1.5 GB` (`LOW`) or `0.8 GB` (`CRITICAL`), llamdrop trims middle turns automatically while preserving your opening exchange so inference doesn't OOM crash.

### Prompt tokens appearing in output (`<|im_start|>`, etc.)
Run `llamdrop update` to ensure you have the latest `prompts.py` template cleanup rules.

### `/export` command — where is my exported chat saved?
Exports are written as `llamdrop-<model>-<timestamp>.md` in the first available directory:
- `~/storage/shared/Download/` (Termux with storage permission)
- `~/storage/downloads/`
- `~/Downloads/`
- `~/.llamdrop/exports/`

```bash
ls -lt ~/storage/shared/Download/llamdrop-*.md ~/Downloads/llamdrop-*.md 2>/dev/null
```

---

## Updating & Repair

### How does `llamdrop update` choose what version to install?
Since `v0.10.4`, both `llamdrop update` and `install.sh` pull strictly from the **latest published GitHub Release** (`/releases/latest`) — never work-in-progress commits on `main`.

### My installation is corrupted or missing new modules
Re-run the release-pinned installer cleanly (it preserves `~/.llamdrop/models` and `~/.llamdrop/sessions` — note it refreshes `config.json` metadata):
```bash
curl -fsSL https://github.com/DeVenLucaz/llamdrop/releases/latest/download/install.sh | bash
```
To install or pin a specific release tag:
```bash
LLAMDROP_RELEASE_TAG=v0.10.5 bash -c 'curl -fsSL https://github.com/DeVenLucaz/llamdrop/releases/download/v0.10.5/install.sh | bash'
```

---

## Config & Logs

### Where are config and logs stored?
- Config: `~/.llamdrop/config.json` (plus auto-generated reference `~/.llamdrop/config_README.txt`)
- Logs: `~/.llamdrop/logs/llamdrop.log` (rotating log; disable with `LLAMDROP_DISABLE_FILE_LOG=1` or override level with `LLAMDROP_LOG_LEVEL=DEBUG`)

### Do I need to restart after editing `config.json`?
You can edit settings interactively right inside the TUI **Config** screen (`[R]` resets all defaults, or type `auto` on any setting to clear overrides), and `config.py` also hot-reloads external edits automatically based on file modification time (`mtime`). If `config.json` contains invalid JSON, delete it (`rm ~/.llamdrop/config.json`) or run `llamdrop doctor` → `[F]`.

---

## General

### Does llamdrop send any telemetry or chat data?
No telemetry is ever collected. Network traffic occurs only for:
1. Checking/installing published releases on GitHub (`install.sh` / `llamdrop update` / background catalog check)
2. Searching or downloading GGUF models from HuggingFace when requested

### Can I use llamdrop offline?
Yes — once installed with at least one model downloaded, chatting and local GGUF scanning work completely offline.

### Battery warning before chat
By default llamdrop warns below `15%` battery (`"warn_battery_below": 15`). Adjust the percentage or set `"allow_thermal_melt": true` in **Config** / `~/.llamdrop/config.json`.

---

## Still Stuck?

- Open a bug report on [GitHub Issues](https://github.com/DeVenLucaz/llamdrop/issues) with your device chipset, `llamdrop specs`, `llamdrop doctor` output, and relevant lines from `~/.llamdrop/logs/llamdrop.log`.
- For security issues, follow [SECURITY.md](https://github.com/DeVenLucaz/llamdrop/blob/main/SECURITY.md) and use private vulnerability reporting instead of public issues.
