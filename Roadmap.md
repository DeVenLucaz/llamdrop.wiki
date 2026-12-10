llamdrop develops in focused releases. Each version ships working, tested improvements.

---

## v0.3 to v0.9.x — Done ✅

- **v0.3:** One-command installer, prebuilt `llama.cpp` binaries, hardware detection, catalog + HF search, resumable downloads, smart quant selection, session persistence.
- **v0.4 – v0.7:** Device-wide GGUF scanner, Vulkan detection, live RAM trimming, `llamdrop update`, `llamdrop doctor`, `config.json`, battery monitor, Ollama backend, conditional `mmap`.
- **v0.8.x – v0.9.x:** `DeviceProfile` rollout, multi-language UI (EN/HI/ES/PT/AR), file context injection (`.txt`/`.md`/`.pdf`/`.csv`/`.json`), interactive Config editor, doctor `--cleanup`, initial formal unit test suite.

---

## v0.10.0 – v0.10.2 — Done ✅ (LTS Core Pivot & CLI/Installer Fixes)

- **Dropped Windows/macOS & Desktop 24GB+ tier:** Hyper-focused on Android (Termux), Linux, Raspberry Pi, and SBCs.
- **Dynamic Backend Prober:** 10-second first-boot micro-benchmark choosing the fastest stable CPU vs Vulkan backend.
- **Independent Engine Updates:** Update `llama.cpp` separately from llamdrop scripts (`[Update Engine]`).
- **Auto-Healing Doctor:** `[F]` hotkey to repair broken binaries, dirs, `models.json`, configs, and Termux storage.
- **Catalog Overhaul & TUI Filters:** Curated 26-model catalog with `[C]` category, `[P]` provider, and `[U]` unhide toggles + direct HuggingFace URL support.
- **CLI & Installer Fixes:** Added `llamdrop specs` (`info`/`hardware`), fixed Linux x86_64 Vulkan tarball resolution, added CPU fallback, Fish/Arch/CachyOS detection, and browser `DeviceProfile` compatibility.

---

## v0.10.3 – v0.10.4 — Done ✅ (Modularity & Release-Pinned Distribution)

- **Modular Refactor (`< 500 LOC` per file):** Split monolithic UI, specs, chat, downloader, and doctor modules while preserving public APIs.
- **Packaging & Logging:** Added `pyproject.toml`, `requirements-dev.txt`, rotating file logger (`modules/logger.py`), and typed exception handling across modules.
- **Release-Pinned Installer & Self-Updater:** Pinned `install.sh`, `llamdrop update`, background catalog updates, and doctor repairs to `/releases/latest`, plus attached `install.sh` automatically on every GitHub Release.

---

## v0.10.5 — Current ✅ (Security, CI Hardening & Onboarding)

- **Centralized Boundary Validation (`modules/validation.py`):** Strict checks for HF repo IDs, HTTPS/HF URLs, filenames, sessions, and safe path containment (`resolve_safe_path()`).
- **CI Security & Quality Gates:** Added `bandit`, `pip-audit`, `cache: pip`, 10-module `mypy`, `ruff`, Dependabot weekly updates, and `--cov-fail-under=45` (`47.20%` CI coverage).
- **Expanded Offline Tests & Containers:** Grew unit test suite to **58 offline tests**, and added `.env.example`, `Dockerfile`, `.dockerignore`, and `.devcontainer/devcontainer.json`.

---

## v1.0 — Planned

- [ ] Web-based model catalog on GitHub Pages — browse models before installing
- [ ] Community device profile submissions
- [ ] `/doc` command — chunked document chat without a vector DB
- [ ] `llamdrop` server mode — run model on phone, access from browser over local WiFi
- [ ] Multi-file context attachment & streaming tokens via Ollama backend
