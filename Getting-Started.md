# Getting Started

This page walks through exactly what happens from your first `llamdrop` command to your first AI conversation.

---

## Step 1 — First Launch

Type `llamdrop` and press Enter. You'll see the llamdrop banner, followed by an automatic hardware scan:

```
  Scanning your device...

  RAM      :  8.0 GB total / 3.2 GB available
  CPU      :  8 cores — Dimensity 800U
  Storage  :  12.4 GB free
  OS       :  Android / Termux (ARM64)

  Your device can comfortably run models up to 1.5B parameters.
```

This takes about 2 seconds and requires no input from you. The profile is saved locally and reused on every subsequent launch.

---

## Step 2 — Main Menu

After the scan you'll see the main menu:

| Option | What it does |
|---|---|
| 🚀 Chat | Start a conversation with an already-downloaded model |
| ⬇️ Browse Models | Open the verified model catalog browser |
| 🔎 Search HuggingFace | Search any GGUF model live from HuggingFace |
| 📂 My Models | View and manage your downloaded models |
| 💾 Resume Session | Continue a saved conversation |
| 🔧 Device Info | View your hardware profile |
| 🌐 Language | Change the display language |
| ❓ Help | Quick reference |
| ✕ Quit | Exit |

Navigate with arrow keys, select with Enter.

---

## Step 3 — Browse and Pick a Model

Select **Browse Models**. You'll see a scrollable list filtered to models that will actually run on your hardware. Each entry shows:

- Model name and parameter count
- Download size and RAM required
- What it's good for (chat, coding, reasoning, multilingual)
- Quantization level that llamdrop auto-selected for your RAM
- Status: ✅ confirmed working · ⚠️ marginal · ❌ too large for your device

Models that are too large for your current RAM are hidden by default. Press `A` to show all models anyway.

**Recommended starting point for most phones:** `Qwen2.5-1.5B-Instruct Q4_K_M` — good quality, stable, and works on 3GB+ available RAM.

---

## Step 4 — Download

Press Enter on a model to start the download. llamdrop will confirm its choice:

```
  Downloading: Qwen2.5-1.5B-Instruct Q4_K_M
  Size: 1.0 GB
  Reason: You have 3.2 GB free — Q4_K_M gives the best quality your RAM allows.

  [████████████░░░░░░░░] 62% — 3.2 MB/s — ~1m 18s remaining
```

If your connection drops, llamdrop automatically resumes from where it left off the next time you start a download for the same model.

After download, llamdrop verifies the file size to catch incomplete downloads before they cause a confusing crash later.

---

## Step 5 — Chat

After download completes, press Enter to launch. The model loads and you'll see:

```
  ✓ Model loaded — Qwen2.5-1.5B-Instruct
  RAM: 1.1 GB used / 2.1 GB free

  Type your message and press Enter. Type /help for commands.

  You: 
```

Type your message and press Enter. Responses stream in as they're generated.

### Chat commands

| Command | Action |
|---|---|
| `/save` | Save this conversation to resume later |
| `/load` | Load a saved conversation |
| `/clear` | Clear the conversation history |
| `/ram` | Show current RAM usage |
| `/quit` or `/exit` | End the chat session |

### Automatic context trimming

When the conversation gets long enough to risk an out-of-memory crash, llamdrop automatically trims the oldest messages and tells you it did so. This is the most common crash cause in other tools — llamdrop handles it for you.

### RAM warnings

If available RAM drops to a dangerous level mid-conversation, llamdrop shows a warning and offers to trim the context immediately:

```
  ⚠️  RAM WARNING: Only 400 MB free. Risk of crash.
  Trim oldest messages to free memory? [Y/n]
```

---

## Step 6 — Return Visits

On every run after the first, llamdrop skips straight to the main menu. Your device profile is already saved. Downloaded models are remembered. The whole process from opening Termux to typing your first message takes under 10 seconds.

---

## Next Steps

- [Model Catalog](Model-Catalog) — full list of supported models with RAM requirements
- [FAQ & Troubleshooting](FAQ-and-Troubleshooting) — if something didn't work
- [Device Compatibility](Device-Compatibility) — confirmed working devices
