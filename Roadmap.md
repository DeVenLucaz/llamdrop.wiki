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

## v0.7 — Done ✅

- Chip-aware thread count — 30+ phone chips mapped to actual big core count
- Fixed context thresholds — 2048–8192 tokens based on device class
- Device class detection — ultra_low / low / mid / high / desktop
- First-launch welcome screen — detected specs + model recommendations (runs once)
- Ollama backend — auto-detected on Linux/desktop and macOS, HTTP API routing
- IQ quant support — IQ3_M / IQ2_M variants, Vulkan auto-disabled for IQ quants
- Conditional mmap — 15–30% RAM saving on models stored in internal storage
- 25 models in catalog

---

## v0.8.x — Done ✅

A series of stability, device intelligence, and bug fix releases.

### v0.8.0 — Full hardware profiling
- `DeviceProfile` dataclass — single source of truth for all device decisions
- 7-tier device classification (Micro / Low / Low-Mid / Mid / High / Desktop / Workstation)
- 80+ Android SoC chip translation table
- GPU-aware install — CUDA / ROCm / Vulkan / CPU binary auto-selected at install time
- Native Windows PowerShell installer (`install.ps1`)
- macOS Homebrew + Ollama install path
- New device info screen — full hardware breakdown and backend reasoning

### v0.8.1 — Bug fix pass
- Fixed corrupted resume downloads (server sending full file again from start)
- Fixed storage check being too generous
- Fixed auto-save skipping after context trim
- Fixed Gemma models cutting off their own responses
- Fixed t/s benchmark capture broken on newer llama.cpp output format
- Fixed GPU false positives on Adreno phones (driver present, hardware not usable)
- Fixed self-update writing to wrong folder if installed outside default location
- Fixed config not hot-reloading on external edits
- Fixed HuggingFace search module loading too late (silent crash)
- Fixed menu items triggering wrong action after items added/removed (now icon-tracked)
- Fixed RAM estimate too optimistic (raised to 1.4× for KV cache accuracy)
- Fixed battery icon showing same icon regardless of charge level
- Fixed missing translations not reported (now warns which phrases are missing)
- Added SHA-256 checksum verification of installer binary

### v0.8.5 — DeviceProfile rollout
- Full `DeviceProfile` dataclass — complete device context object used everywhere
- IQ quant Vulkan guard — IQ2/IQ3/IQ4 force `gpu-layers=0`
- Config mtime-aware hot-reload
- Battery icons by level (🪫 / 🔴 / 🟡 / 🔋)
- Arabic UI language added
- Multiple critical bug fixes (blocking stdout, auto-save counter, Vulkan false positives)

### v0.8.6 — Cancelled downloads and device-aware browser
- Cancelled downloads now delete partial file immediately — never show as valid models
- Files under 50MB ignored in My Models (always incomplete)
- Green tick in browser checks file size before showing
- Catalog expanded from 25 to 38 models across device tiers
- Every model now has `min_device_level` / `max_device_level`
- Browser header shows your current device level

### v0.8.7 — Performance and correctness
- Hardware detection runs once at startup instead of three times
- RAM reads consolidated to shared `read_available_ram_gb()` in `specs.py`
- Incremental prompt buffer — no full rebuild every turn
- Smarter context trimming — first exchange preserved, middle trimmed
- Prompts passed via stdin instead of temp file on Android (no disk write per response)
- Noise filter moved to stderr only — model stdout never silently corrupted
- Category switching in browser is instant (cached, not re-computed on every keypress)

### v0.8.8 — Background scanner
- My Models GGUF scan now runs in background — UI stays responsive with live counter
- Auto-save constant named: `_AUTOSAVE_EVERY_TURNS = 10` (5 exchanges), help text updated

### v0.8.9 — Chat output pipeline
- llama.cpp banner no longer bleeds into chat (prompt via `-p` flag, not stdin)
- Responses no longer print twice (collection stops at timing stats line)
- Timing stats, `Exiting...`, and ChatML format tags stripped from output

---

## v0.9.0 — Done ✅ (stability release)

- All fixes from v0.8.6 through v0.8.9 consolidated
- Device-aware model browser — shows only models that fit your hardware tier and RAM
- Catalog expanded from 38 to 41 models
- Chat output pipeline fully clean — no banner bleed, no duplicate responses, no leaked meta lines
- Background GGUF scanner — My Models screen no longer freezes
- RAM reads consolidated, startup hardware detection runs once
- Smarter context trimming — first exchange always preserved
- Incremental prompt buffer — faster in long conversations

---

## v0.9.1 — Done ✅ (current — bug fixes)

- Fixed crash on launch after update (TypeError in device info reader on startup)
- Windows CI — automated installer validation on every push to main
- PowerShell installer validated for existence, size, and syntax automatically
- All Python source files syntax-checked on real Windows runner
- Fixed Unicode characters in `install.ps1` that caused PowerShell tokenizer failures
- Fixed Windows Python encoding — `PYTHONUTF8=1` and explicit `encoding='utf-8'` on all file reads

---

## v1.0 — Planned

- [ ] Web-based model catalog on GitHub Pages — browse models before installing
- [ ] Community device profile submissions
- [ ] `/doc` command — attach a document to chat with chunking (no vector DB needed)
- [ ] llamdrop server mode — run model on phone, access from browser on same WiFi
- [ ] Streaming tokens via Ollama backend
