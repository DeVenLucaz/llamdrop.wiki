This page walks through exactly what happens from your first `llamdrop` command to your first AI conversation.

---

## Step 1 — First Launch

Type `llamdrop` and press Enter. llamdrop scans your hardware automatically:

- RAM total and available
- CPU cores and chip name (translated to friendly name, e.g. MT6853V → Dimensity 720)
- Storage free space
- OS and architecture
- Vulkan GPU availability (Adreno, Mali, or desktop GPU)

This takes about 2 seconds. No input needed.

---

## Step 2 — Main Menu

Navigate with arrow keys, select with Enter.

| Option | What it does |
|---|---|
| 🚀 Start chatting | Launch a downloaded model |
| ⬇️ Browse & download | Verified model catalog — filtered to your RAM |
| 🔎 Search HuggingFace | Search any GGUF model live |
| 📂 My downloaded models | View models you have + scan phone for existing GGUFs |
| 💾 Resume saved session | Continue a previous conversation |
| 🔧 Device info | Your hardware profile + Vulkan status |
| 🩺 Doctor | Health check — diagnose any install issues |
| ⚙️ Config | View your settings and their source |
| 🆙 Update llamdrop | Pull latest version from GitHub |
| 🌐 Language | Change display language |
| ❓ Help | Quick reference |

---

## Step 3 — Browse and Pick a Model

Select **Browse & download**. You'll see a list filtered to models that fit your current RAM. Each entry shows:

- Model name, parameter count, quantization level
- Download size and RAM required
- Fit status: Great fit / Good fit / Tight on RAM
- ⚡ t/s benchmark score (shown after your first chat with that model)

**Recommended starting point for most phones:** `Qwen2.5-1.5B Q4_K_M` — good quality, stable, fits in 3GB+ available RAM.

---

## Step 4 — Download

Press Enter on a model. llamdrop:

1. Re-checks your live RAM right now and picks the best quantization for what actually fits
2. Shows download size and reason for the choice
3. Downloads with a progress bar — auto-resumes if connection drops
4. Verifies file size after download to catch incomplete downloads

---

## Step 5 — Chat

After download, press Enter to launch. You'll see the chat header with model name, RAM free, and context size.

```
You: hello

🦙  Hello! How can I help you today?

🟢 RAM: 2.4GB free
You: 
```

### Chat commands

| Command | Action |
|---|---|
| `/save` | Save conversation to resume later |
| `/export` | Export chat as markdown to Downloads folder |
| `/trim` | Manually trim old context to free RAM |
| `/clear` | Clear conversation history |
| `/ram` | Show current RAM |
| `/quit` | Exit chat |

### Automatic features

- **Context trimming** — auto-trims oldest messages when RAM gets low (no crash)
- **RAM monitor** — background thread watches RAM during inference, triggers trim if critical
- **Battery tracking** — shows % drop per response on Android
- **Session auto-save** — saves every 5 exchanges automatically

---

## Step 6 — Resume Sessions

Go to **Resume saved session**. Select a session number to resume, or type `D2` to delete session 2. The model loads with full conversation history as context.

---

## Next Steps

- [Model Catalog](Model-Catalog) — full list of models with RAM requirements
- [FAQ & Troubleshooting](FAQ-and-Troubleshooting) — if something didn't work
- [Device Compatibility](Device-Compatibility) — confirmed working devices
