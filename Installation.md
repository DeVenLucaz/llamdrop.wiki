llamdrop installs in a single command. No compilation. No configuration. No account needed.

---

## Requirements

- Python 3.8 or later
- A terminal:
  - **Android:** [Termux](https://f-droid.org/packages/com.termux/) from F-Droid (not Play Store)
  - **Linux:** Any distro with bash
  - **Raspberry Pi:** Raspberry Pi OS or any ARM64 Linux
  - **macOS:** Terminal (Apple Silicon or Intel)
  - **Windows:** PowerShell (run as Administrator) — no WSL required
  - **Chromebook:** Linux mode (Crostini)
- Internet connection for install and first model download

---

## Install

**Android (Termux) / Linux / Raspberry Pi / macOS:**

```bash
curl -sL https://raw.githubusercontent.com/ypatole035-ai/llamdrop/main/install.sh | bash
```

**Windows (PowerShell — run as Administrator):**

```powershell
irm https://raw.githubusercontent.com/ypatole035-ai/llamdrop/main/install.ps1 | iex
```

Then run:

```bash
llamdrop
```

The installer handles everything: Python packages, the correct llama.cpp binary for your platform and GPU, model catalog, working directory, and PATH setup. On Windows the PowerShell installer auto-detects your GPU (CUDA / Vulkan / CPU) and downloads the matching binary.

---

## Termux-Specific Setup

```bash
pkg update -y
pkg install curl -y
termux-setup-storage  # grants storage access for phone-wide GGUF scanning
```

> Install Termux from [F-Droid](https://f-droid.org/packages/com.termux/), not the Play Store — the Play Store version is outdated.

---

## CLI Commands

```bash
llamdrop          # Open interactive menu
llamdrop update   # Update to latest version from GitHub
llamdrop doctor   # Check your install for issues
llamdrop version  # Show current version
llamdrop help     # Show available commands
```

---

## Updating

```bash
llamdrop update
```

Shows what changed, asks for confirmation, pulls all code files. Your downloaded models, sessions, and config are never touched.

---

## Uninstall

```bash
rm -rf ~/.llamdrop
rm -f $PREFIX/bin/llamdrop    # Termux
# or
rm -f ~/.local/bin/llamdrop   # Linux / macOS
```

On Windows, delete the `llamdrop` folder from wherever the installer placed it and remove it from your PATH.
