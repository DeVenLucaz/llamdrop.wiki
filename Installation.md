llamdrop installs in a single command. No compilation. No configuration. No account needed.

---

## Requirements

- **Python 3.10 or later** (core runtime uses Python stdlib only; `pdfminer.six` is optional for PDF text extraction)
- A terminal:
  - **Android:** [Termux](https://f-droid.org/packages/com.termux/) from F-Droid (not Play Store)
  - **Linux:** Any distro with bash (Debian/Ubuntu, Arch/CachyOS, Fedora, etc.)
  - **Raspberry Pi:** Raspberry Pi OS or any ARM64 Linux
  - **Windows (WSL2) / Chromebook:** Linux mode (WSL2 / Crostini)
- Internet connection for initial install and model downloads

---

## Install (Release-Pinned)

**Android (Termux) / Linux / Raspberry Pi:**

```bash
curl -fsSL https://github.com/DeVenLucaz/llamdrop/releases/latest/download/install.sh | bash
```

Then run:

```bash
llamdrop
```

> **Stable by default:** Both `install.sh` and `llamdrop update` pull only from the latest published [GitHub Release](https://github.com/DeVenLucaz/llamdrop/releases/latest), never work-in-progress commits on `main`. To install a specific release tag, set `LLAMDROP_RELEASE_TAG=v0.10.5` before running the script.

The installer detects your OS, CPU flags, and GPU, installs `llama-cli` (verifying `.sha256` checksums on downloaded release tarballs when published), copies the pinned release Python scripts, downloads `models.json`, creates `~/.llamdrop/`, and sets up `PATH` (bash, zsh, and fish).

---

## Termux-Specific Setup

```bash
pkg update -y
pkg install curl python -y
termux-setup-storage  # grants storage access for phone-wide GGUF scanning & /export
```

> Install Termux from [F-Droid](https://f-droid.org/packages/com.termux/), not the Play Store — the Play Store build is unmaintained.

---

## CLI Commands

```bash
llamdrop                   # Open interactive TUI
llamdrop specs             # Print detected hardware profile and tier (aliases: info, hardware)
llamdrop doctor            # Check your install for issues (alias: check; press F to auto-fix)
llamdrop doctor --cleanup  # Scan and remove orphaned partial model downloads
llamdrop update            # Update to the latest published GitHub Release
llamdrop version           # Show current version (--version / -v)
llamdrop help              # Show available CLI commands (--help / -h)
```

---

## Updating

```bash
llamdrop update
```

Checks the latest published GitHub Release, downloads the release scripts cleanly, and preserves your downloaded models, chat sessions, `config.json`, and `bin/`. You can also independently update the inference engine binary from the main menu using **Update Engine**.

---

## Local Development & Container Setup

To run from a cloned repository or develop locally:

```bash
git clone https://github.com/DeVenLucaz/llamdrop.git
cd llamdrop
pip install -e .                 # Optional: pip install -e ".[pdf]" for PDF file context
LLAMDROP_DISABLE_FILE_LOG=1 python3 -m unittest discover -s tests -v
```

- **Docker:** `docker build -t llamdrop . && docker run --rm llamdrop` (runs `llamdrop.py specs`)
- **VS Code Dev Container:** Configured in `.devcontainer/devcontainer.json` with Python 3.11, `ruff`, `mypy`, and dev dependencies
- **Environment variables:** See [`.env.example`](https://github.com/DeVenLucaz/llamdrop/blob/main/.env.example) (`LLAMDROP_LOG_LEVEL`, `LLAMDROP_LOG_FILE`, `LLAMDROP_DISABLE_FILE_LOG`, `LLAMDROP_RELEASE_TAG`)

---

## Uninstall

```bash
rm -rf ~/.llamdrop
rm -f "$PREFIX/bin/llamdrop"   # Termux
# or
rm -f ~/.local/bin/llamdrop    # Linux
```
