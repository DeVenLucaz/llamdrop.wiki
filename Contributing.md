# Contributing

Thank you. llamdrop exists for people who get left out of the AI conversation because of hardware or money. Every contribution — no matter how small — helps someone who was in that position.

**All contributions are licensed under GPL v3. Everything stays free. Always.**

---

## You Don't Need to Be a Developer

### 📲 Test a model on your device

This is the most valuable thing you can do. Real hardware test results are what the entire model catalog is built on.

If you successfully ran a model:

1. Open `models.json` in the repo
2. Find the model entry
3. Add your device's chipset to `confirmed_devices`
4. Change `"verified": false` to `"verified": true` if it ran stably
5. Open a Pull Request titled: `[device] Confirmed: <model> on <chipset>`

### 🆕 Add a new model to the catalog

Before submitting, make sure:

- [ ] The model is GGUF format, downloadable from HuggingFace without login
- [ ] `"license_allows_free_use": true` — check the model's license page
- [ ] You tested it personally on a device with ≤8 GB RAM
- [ ] `min_ram_gb` values come from real observation, not estimated from file size
- [ ] `"verified": true` only if you tested it yourself

### 🌐 Translate the UI

llamdrop's users speak many languages. If you can translate the UI strings to Hindi, Spanish, Arabic, Portuguese, Swahili, or any other language, open an Issue and we'll set it up. The translation system is in `modules/i18n.py` — all strings are in one place.

### 📝 Write a device guide

Got llamdrop working on a specific device with some quirks? Write a short guide. Add it to `docs/devices/YOUR_DEVICE.md` and open a PR. Other users with the same hardware will find it.

### 🐛 Report a bug

Open a GitHub Issue and include:

- Device name and chipset (e.g. Oppo F19 Pro+, Dimensity 800U)
- Total RAM and how much was free when it crashed
- Exact error message
- Which model you were running and what quantization
- OS (Android/Termux, Linux, Raspberry Pi OS, WSL, etc.)

### ⭐ Star the repo

It helps people find llamdrop when they search for the same problem you had. That's how the people who need it most will discover it.

---

## For Developers

### Philosophy

- **Keep it simple.** This codebase should be readable by someone learning Python.
- **No unnecessary dependencies.** Standard library + `rich` for UI only. Don't add packages.
- **Every function does one thing.** Add a comment explaining *why*, not just *what*.
- **Error messages must be in plain language.** No raw stack traces shown to users.
- **Python 3.8+ compatibility required.** Termux on older Android versions may have 3.8.

### Code Style

- Snake_case for functions and variables
- Type hints encouraged but not required
- Keep functions under 40 lines where possible
- No external APIs called without user consent or visibility

### Pull Request Process

1. Fork the repo
2. Create a branch: `git checkout -b your-change`
3. Make your change
4. Test it in Termux or a Linux terminal
5. Open a PR with a clear description of what changed and why

### Module Boundaries

Each module has one job. Don't reach across modules — use the interfaces they expose. If you need something from `device.py` in `chat.py`, call the function, don't copy the logic.

| Module | Its job | Do not add |
|---|---|---|
| `device.py` | Hardware detection only | UI, download logic |
| `browser.py` | UI for model selection | Download triggering |
| `downloader.py` | Download and verify model files | Launch logic |
| `launcher.py` | Build and run the llama.cpp command | Chat loop |
| `chat.py` | Chat loop, context trim, RAM warnings | Model selection |
| `hf_search.py` | HuggingFace API queries | Catalog reads |
| `ram_monitor.py` | RAM reading and monitoring | Any UI |
| `i18n.py` | Translation strings | Any logic |

---

## Code of Conduct

Be kind. This project is for people learning under constraints. Treat everyone — especially beginners — with patience and respect. No gatekeeping. No elitism.

If someone asks a question that seems basic to you, answer it. That person might be running llamdrop on their only device.

---

## License

By contributing, you agree your contribution is licensed under GPL v3. This means your work — like the whole project — will always be free and open source. It cannot be used in a paid or closed-source product.
