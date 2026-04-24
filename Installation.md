# Installation

llamdrop installs in a single command. No compilation. No configuration. No account needed.

---

## Requirements

- Python 3.8 or later
- A Linux terminal environment:
  - **Android:** [Termux](https://f-droid.org/packages/com.termux/) (install from F-Droid, not the Play Store)
  - **Linux:** Any distro with bash
  - **Raspberry Pi:** Raspberry Pi OS or any ARM64 Linux
  - **Windows:** Windows Subsystem for Linux (WSL2)
  - **Chromebook:** Linux mode (Crostini)
- Internet connection for the initial install and model download

---

## Install

### Android (Termux) / Linux / Raspberry Pi

```bash
curl -sL https://raw.githubusercontent.com/ypatole035-ai/llamdrop/main/install.sh | bash
```

Then run:

```bash
llamdrop
```

That's it. The installer handles everything:

- Installs Python and required packages if not present
- Downloads a prebuilt `llama.cpp` binary for your architecture (no compilation needed)
- Downloads the latest `models.json` model catalog
- Creates the `~/llamdrop/` working directory
- Adds `llamdrop` to your PATH

---

## Termux-Specific Setup (Android)

If you haven't used Termux before, do these steps first:

```bash
# Update package list
pkg update -y

# Install curl if not present
pkg install curl -y
```

Then run the install command above.

> **Important:** Install Termux from [F-Droid](https://f-droid.org/packages/com.termux/), not the Google Play Store. The Play Store version is outdated and may not work.

---

## Manual Install (If curl fails)

1. Clone or download the repository:

```bash
git clone https://github.com/ypatole035-ai/llamdrop.git
cd llamdrop
```

2. Install the Python dependency:

```bash
pip install rich
```

3. Run directly:

```bash
python3 llamdrop.py
```

---

## After Install

Once installed, run `llamdrop` from any terminal session. On your first run, it will:

1. Scan your hardware (takes about 2 seconds)
2. Show you what your device can run
3. Open the model browser automatically

See [Getting Started](Getting-Started) for the full first-run walkthrough.

---

## Updating llamdrop

llamdrop checks for catalog updates automatically in the background when you launch it. If a new version of llamdrop itself is available, you'll see a notice at the top of the home screen.

To update manually:

```bash
curl -sL https://raw.githubusercontent.com/ypatole035-ai/llamdrop/main/install.sh | bash
```

Running the install command again will update to the latest version without removing your downloaded models.

---

## Uninstall

```bash
rm -rf ~/llamdrop
# Remove the PATH entry from your shell config (~/.bashrc or ~/.zshrc)
```

Your downloaded model files are stored in `~/llamdrop/models/`. Remove that folder to free up storage.
