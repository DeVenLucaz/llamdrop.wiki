---

## Installation

### `curl: command not found`
```bash
pkg install curl -y    # Termux
sudo apt install curl  # Linux
```

### `llamdrop: command not found` after install
Reload your shell:
```bash
source ~/.bashrc
```
Or restart Termux.

### Installer fails or crashes immediately
Check Python version — llamdrop needs 3.8+:
```bash
python3 --version
pkg install python  # update if needed
```

### `llamdrop doctor` shows issues
Run `llamdrop doctor` — it tells you exactly what's wrong and how to fix it. Follow the `→` fix suggestion for each failed check.

---

## Downloads

### Download keeps stopping
llamdrop auto-resumes. Just start the download again — it picks up where it left off using HTTP range requests. No progress is lost.

### "File size mismatch" after download
Download was incomplete. Delete the partial file and retry:
```bash
rm ~/.llamdrop/models/<model-filename>.gguf
```

### "Not enough storage" warning
Check what's in `~/.llamdrop/models/`:
```bash
ls -lh ~/.llamdrop/models/
```
Delete models you're not using to free space.

---

## Chat

### Broken Output / Banner with Uncensored Models
llamdrop uses the tokenizers bundled directly with models when downloaded so we don't have to manually update templates. However, if you use an **uncensored or custom community model**, many of them lack proper `tokenizer_config.json` metadata. When this happens, the prompt formatting breaks and you may see the `llama.cpp` banner bleed into chat. **This is an upstream issue with the model, not a bug in llamdrop.** Stick to the verified catalog if you want guaranteed stability.

### Model loads but crashes immediately
Almost always out-of-memory. Try:
1. Close all other apps before launching
2. Use a smaller model or lower quantization
3. Restart device to clear RAM, launch immediately

### Responses are very slow
Normal for CPU inference. Typical speeds:

| Device | Speed |
|---|---|
| 4–6GB RAM phone | 5–15 t/s |
| 8GB RAM phone | 15–30 t/s |
| Raspberry Pi 4 | 3–8 t/s |
| Linux laptop | 20–60+ t/s |

Check `llamdrop doctor` to confirm llama.cpp binary is running correctly.

### "Context trimmed" message
llamdrop automatically removed oldest messages to prevent OOM crash. The model still has recent conversation. This is expected in long sessions.

### Prompt tokens showing in output (`<|im_start|>system` etc.)
This can happen with certain llama.cpp builds. The response is still correct — the tokens before the model's reply are just prompt echo that didn't get filtered. Run `llamdrop update` to get the latest chat.py with improved filtering.

### `/export` command — file not found after export
The export goes to your Downloads folder. Check:
```bash
ls ~/storage/shared/Download/llamdrop-chat-*.md
```

---

## Update

### `llamdrop update` shows "Already up to date" but I want to force re-pull
Pull a specific file manually:
```bash
curl -sL https://raw.githubusercontent.com/DeVenLucaz/llamdrop/main/modules/chat.py \
  -o ~/.llamdrop/modules/chat.py
```

### Update downloaded files but new modules are missing
This happens when updating from an older version that didn't know about new modules. Pull the updater first, then update again:
```bash
curl -sL https://raw.githubusercontent.com/DeVenLucaz/llamdrop/main/modules/updater.py \
  -o ~/.llamdrop/modules/updater.py
llamdrop update
```

---

## Config

### Where is the config file?
```
~/.llamdrop/config.json
```
Edit with any text editor (nano, vim, Acode).

### I broke the config file (invalid JSON)
Reset it:
```bash
rm ~/.llamdrop/config.json
llamdrop  # will recreate with defaults
```

### My config changes aren't taking effect
Config is read at launch. Restart llamdrop after editing.

---

## General

### Does llamdrop send any data anywhere?
No. Everything runs locally on your device. The only network requests are: downloading models, fetching models.json updates, and live HuggingFace search (only when you use it).

### Can I use llamdrop offline?
Yes — once installed with a model downloaded. llamdrop needs internet only for downloads, updates, and HuggingFace search.

### The UI looks broken or garbled
Make sure Termux is up to date (install from F-Droid). If the banner looks wrong, that's cosmetic only — the rest of the UI works fine.

### Battery warning before chat
If battery is below 15% (configurable in config.json), llamdrop warns you before starting a chat session. You can continue anyway by typing `y`. Change the threshold:
```json
"warn_battery_below": 10
```

---

## Still Stuck?

Open a [GitHub Issue](https://github.com/DeVenLucaz/llamdrop/issues) with:
- Device name and chipset
- Output of `llamdrop doctor`
- Exact error message
- What you were doing when it broke
