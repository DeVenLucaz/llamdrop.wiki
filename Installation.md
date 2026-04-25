llamdrop installs in a single command. No compilation. No configuration. No account needed.

---

## Requirements

- Python 3.8 or later
- A Linux terminal:
  - **Android:** [Termux](https://f-droid.org/packages/com.termux/) from F-Droid (not Play Store)
  - **Linux:** Any distro with bash
  - **Raspberry Pi:** Raspberry Pi OS or any ARM64 Linux
  - **Windows:** WSL2
  - **Chromebook:** Linux mode (Crostini)
- Internet connection for install and first model download

---

## Install

```bash
curl -sL https://raw.githubusercontent.com/ypatole035-ai/llamdrop/main/install.sh | bash
```

Then run:

```bash
llamdrop
```

The installer handles everything: Python packages, prebuilt llama.cpp binary, model catalog, working directory, PATH setup.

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
rm -f ~/.local/bin/llamdrop   # Linux
```
