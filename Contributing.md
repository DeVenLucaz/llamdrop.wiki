Thank you! llamdrop exists for people left out of local AI because of hardware or budget constraints. Every contribution — code, tests, docs, translations, or device reports — helps someone get unstuck.

**All contributions are GPL v3 licensed. Everything stays free. Always.**

---

## You Don't Need to Be a Developer

### 📲 Test a model on your device
1. Run `llamdrop specs` and test the model on your hardware
2. Open [`models.json`](https://github.com/DeVenLucaz/llamdrop/blob/main/models.json)
3. Update `"verified": true` if it ran stably and note any helpful details
4. Also consider adding your device to [`docs/DEVICES.md`](https://github.com/DeVenLucaz/llamdrop/blob/main/docs/DEVICES.md)
5. Open a PR titled `[device] Confirmed: <model> on <chipset>`

### 🆕 Add a new model to `models.json`
Confirm before opening a PR:
- [ ] GGUF format downloadable from HuggingFace without login
- [ ] Compatible open-source / free license
- [ ] Personally tested on hardware matching the target tier (prefer `<= 8 GB` RAM focus)
- [ ] `min_ram_gb` per variant reflects real observation
- [ ] Correct `prompt_format` (`chatml`, `llama3`, `gemma`, or `phi3`), `tier`, `min_tier`, `max_tier`, `provider`, and `categories`

```json
{
  "id": "model-id",
  "name": "Display Name",
  "tier": 2,
  "min_tier": "low",
  "max_tier": "high",
  "provider": "Alibaba",
  "categories": ["chat", "reasoning"],
  "hf_repo": "org/repo-GGUF",
  "prompt_format": "chatml",
  "best_for": "What this model is best at",
  "languages": ["english"],
  "license": "Apache 2.0",
  "verified": true,
  "note": "Optional test notes",
  "variants": {
    "Q4_K_M": {
      "filename": "model-q4_k_m.gguf",
      "download_size_gb": 1.0,
      "min_ram_gb": 2.0
    }
  }
}
```

### 🌐 Translate the UI & 📝 Write Device Guides
- Translations live in `modules/i18n.py` (`en`, `hi`, `es`, `pt`, `ar`).
- Device guides and compatibility rows belong in `docs/DEVICES.md`.

### 🐛 Report a Bug or Security Issue
- Regular bugs/crashes: open a [GitHub Issue](https://github.com/DeVenLucaz/llamdrop/issues) with device chipset, `llamdrop specs`, `llamdrop doctor`, and exact errors.
- Security vulnerabilities: **do not** open a public issue — use GitHub's private reporting flow per [`SECURITY.md`](https://github.com/DeVenLucaz/llamdrop/blob/main/SECURITY.md).

---

## For Developers

### Philosophy & Standards
- **Keep modules focused and under 500 lines.** Split large areas into single-purpose helpers rather than monolithic files.
- **Zero required runtime dependencies.** Core runtime uses Python 3.10+ stdlib only (`pdfminer.six` is an optional extra via `pip install -e ".[pdf]"`).
- **Typed error handling & logging.** Catch specific exceptions and log via `modules/logger.py` instead of bare `except:`.
- **Boundary safety.** Route repo IDs, URLs, filenames, session names, and target paths through `modules/validation.py`.

### Local Dev Setup & CI Checks

Matches `.github/workflows/code-check.yml`:

```bash
git clone https://github.com/DeVenLucaz/llamdrop.git
cd llamdrop
pip install -e .
pip install -r requirements-dev.txt

ruff check llamdrop.py modules tests
mypy
bandit -c pyproject.toml -r llamdrop.py modules -ll
pip-audit -r requirements.txt -r requirements-dev.txt
LLAMDROP_DISABLE_FILE_LOG=1 python3 -m unittest discover -s tests -v
LLAMDROP_DISABLE_FILE_LOG=1 pytest --cov --cov-fail-under=45
```

Or open the repository in a **VS Code Dev Container** (`.devcontainer/devcontainer.json`) or build the `Dockerfile`.

### Module Boundaries

See [`modules/README.md`](https://github.com/DeVenLucaz/llamdrop/blob/main/modules/README.md) for the complete index:
- Entry & TUI: `llamdrop.py`, `modules/tui_menu.py`, `modules/views.py`, `modules/i18n.py`
- Hardware & specs: `modules/specs.py`, `modules/specs_types.py`, `modules/hw_detect.py`, `modules/specs_format.py`, `modules/device.py`
- Discovery & download: `modules/browser.py`, `modules/hf_search.py`, `modules/downloader.py`, `modules/download_transport.py`
- Inference & chat: `modules/launcher.py`, `modules/prober.py`, `modules/chat.py`, `modules/chat_ui.py`, `modules/prompts.py`, `modules/inference.py`, `modules/ram_monitor.py`, `modules/battery.py`, `modules/benchmarks.py`, `modules/filecontext.py`, `modules/backends/ollama.py`
- Ops & safety: `modules/validation.py`, `modules/logger.py`, `modules/config.py`, `modules/updater.py`, `modules/doctor.py`, `modules/doctor_checks.py`

### Adding a New Module
If you add a file under `modules/`:
1. Add it to `install.sh` (`for module in ...`)
2. Add it to `UPDATE_FILES` in `modules/updater.py`
3. Document it in `modules/README.md` (and `pyproject.toml` `[tool.mypy]` files list if typed)
4. Cover it with offline unit tests in `tests/` (verified by `tests/test_filecontext_and_misc.py`)

---

## Code of Conduct & License

Please follow [`CODE_OF_CONDUCT.md`](https://github.com/DeVenLucaz/llamdrop/blob/main/CODE_OF_CONDUCT.md). All contributions are licensed under **GNU GPL v3.0** — free and open source forever.
