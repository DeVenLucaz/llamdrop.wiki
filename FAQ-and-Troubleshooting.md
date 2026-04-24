# FAQ and Troubleshooting

---

## Installation

### `curl: command not found`

Install curl first:

```bash
# Termux (Android)
pkg install curl -y

# Debian/Ubuntu Linux
sudo apt install curl -y
```

### The install script fails with a permission error

```bash
chmod +x install.sh
./install.sh
```

### `llamdrop: command not found` after install

The installer adds `llamdrop` to your PATH by modifying `~/.bashrc` or `~/.zshrc`. You need to reload your shell:

```bash
source ~/.bashrc
# or restart your Termux/terminal session
```

### The installer downloaded successfully but llamdrop crashes immediately on first run

Most likely cause: Python version too old. Check with `python3 --version`. llamdrop requires Python 3.8+.

Update Python in Termux: `pkg install python`

---

## Downloads

### Download keeps stopping / connection drops

llamdrop resumes automatically. Just run the download again from the model browser and it will pick up where it left off. You don't lose progress.

### "File size mismatch" error after download

The download was incomplete or corrupted. Delete the partial file:

```bash
rm ~/llamdrop/models/<model-filename>.gguf
```

Then download again.

### "Not enough storage" warning

You need free space equal to the model's download size plus a small buffer. Check what's in `~/llamdrop/models/` and delete any models you're not using:

```bash
ls -lh ~/llamdrop/models/
rm ~/llamdrop/models/<model-you-dont-need>.gguf
```

### HuggingFace download is very slow

HuggingFace CDN speeds can vary by region and time of day. The downloader shows speed and ETA. If speed drops to near zero, cancel (`Ctrl+C`) and restart — the download will resume and may get a better CDN connection.

---

## Running Models

### Model loads then crashes immediately

Almost always an out-of-memory issue. Try:

1. Close all other apps before launching
2. Use a smaller model or lower quantization
3. Restart your device to clear RAM, then try again immediately before opening other apps

### Responses are very slow

This is normal for CPU inference on phones. Typical speeds:

| Device tier | Approximate speed |
|---|---|
| 4–6 GB RAM phone | 2–5 tokens/second |
| 8 GB RAM phone | 5–10 tokens/second |
| Raspberry Pi 4 | 3–6 tokens/second |
| Linux laptop (x86) | 10–30+ tokens/second |

If speed is much worse than above, check that no other apps are consuming CPU in the background.

### The model gives very short or repetitive responses

This usually means the context window is too small, or the model was trimmed aggressively. Try:

1. Start a new session (`/clear`)
2. Ask shorter, more specific questions to stay within context limits

### "llama.cpp binary not found" error

The binary wasn't downloaded properly during install. Re-run the installer:

```bash
curl -sL https://raw.githubusercontent.com/ypatole035-ai/llamdrop/main/install.sh | bash
```

---

## Chat

### What does "Context trimmed" mean?

llamdrop automatically removed the oldest messages in the conversation to prevent the model from running out of memory. The model still has the recent conversation. This is expected behavior, especially in long sessions.

### Can I use llamdrop without internet after setup?

Yes. Once llamdrop and a model are installed, you can run fully offline. llamdrop only needs internet for: downloading models, live HuggingFace search, and background catalog update checks (non-blocking).

### How do I save a conversation?

Type `/save` during a chat session. You'll be prompted to name it. Load it later with `/load` from the same chat menu or from the "Resume Session" main menu option.

### The chat interface looks broken / garbled

llamdrop uses terminal color codes and cursor control. Some terminals render these incorrectly. Try:

```bash
# Disable color output
TERM=dumb llamdrop
```

If you're on Termux, make sure you're on a recent version from F-Droid.

---

## General

### Is llamdrop safe? Does it send data anywhere?

llamdrop runs entirely locally. Your conversations go only to the model running on your device. No data is sent to any server. The only network requests llamdrop makes are: downloading the model you select, fetching `models.json` updates, and live HuggingFace search (only when you use that feature).

### What's the difference between llamdrop and running llama.cpp directly?

llamdrop is a wrapper around llama.cpp that handles everything you'd otherwise need to figure out manually: which model to use, which quantization level fits your RAM, what flags to pass to the binary, how to prevent OOM crashes during long chats. If you already know llama.cpp well, llamdrop adds less for you. If you don't, it removes the entire learning curve.

### Will llamdrop work on [device X]?

If it runs Python 3.8+ in a Linux terminal, it should work. Check the [Device Compatibility](Device-Compatibility) page for confirmed reports. If your device isn't listed, try it and add your results.

### The UI is in English but I want Hindi

Go to the main menu, select **Language / भाषा**, and choose Hindi. The setting persists across sessions.

---

## Still Stuck?

Open a [GitHub Issue](https://github.com/ypatole035-ai/llamdrop/issues) with:

- Your device name and chipset
- Total RAM and available RAM (shown in Device Info menu)
- What you were doing when it broke
- The exact error message, if any
