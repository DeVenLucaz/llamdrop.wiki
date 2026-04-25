llamdrop develops in focused phases. Each version ships working features, not promises.

---

## v0.3 — Done ✅

- One-command install, no compilation
- Prebuilt llama.cpp binary for Android
- Auto device detection — RAM, CPU, OS, storage
- Verified model catalog with tier system
- Live HuggingFace search
- Resilient downloader with resume and retry
- Smart quantization selection
- Session save and resume
- Multi-language UI (English, Hindi, Spanish, Portuguese)
- Background catalog update checker

---

## v0.4 — Done ✅

- Phone-wide GGUF scanner — finds existing models in Downloads, Documents, anywhere
- Smart quantization re-check at download time (live RAM, not browser-time RAM)
- Vulkan GPU acceleration — auto-detects Adreno, Mali, desktop Vulkan
- Live RAM monitor during inference with auto context trimming
- Animated thinking indicator
- Session delete (type D2 to delete session 2)
- 18 models in catalog across 3 tiers

---

## v0.5 — Done ✅

- `llamdrop update` — self-update from GitHub without reinstalling
- `llamdrop doctor` — full install health check
- Model benchmarking — ⚡ t/s score recorded and shown in browser
- `llamdrop version` / `llamdrop help` CLI commands
- Update and Doctor in main menu
- CHANGELOG.md

---

## v0.6 — Done ✅

- Prompt format auto-detect — chatml, llama3, gemma, phi3 per model
- Config file — `~/.llamdrop/config.json` for overriding any setting
- ⚙️ Config in main menu
- Chat export — `/export` saves conversation as markdown to Downloads
- Battery monitoring — % drop per inference, low battery warning
- Battery line in main menu header

---

## v0.6.1 — Done ✅ (bug fixes)

- Fixed battery import errors on devices without sysfs battery path
- Fixed config.json creation on first install in some environments
- Fixed prompt format fallback for models missing the field
- Fixed `/export` path detection across different Android configurations
- Fixed updater.py to include all new v0.6 modules

---

## v0.7 — Next

- Web-based model catalog on GitHub Pages — browse models before installing
- Community device profile submissions to models.json
- Automated model testing pipeline before catalog additions
- Arabic UI language support
- llamdrop server mode — run model on phone, access via browser on same WiFi
- Confirmed devices list per model in models.json

---

## Future Ideas (Not Committed)

- Offline install package for limited internet users
- Multimodal model support (image + text)
- Model update notifications
- Chat history search
