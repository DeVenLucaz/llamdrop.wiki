# llamdrop 🦙

> **Run AI on any device. No PC. No subscription. No struggle.**

llamdrop is a free, open-source terminal tool that lets anyone run a local AI model on their existing hardware — an Android phone, an old laptop, a Raspberry Pi, a budget PC, or an embedded Linux board — without needing a powerful machine, a cloud subscription, or technical expertise.

It scans your hardware automatically — reading your chip (translating Android SoC codes like `MT6853V` into `Dimensity 800U`), total and effective RAM (including swap/zram), CPU core layout, instruction set flags (`AVX2` / `AVX512` / `NEON`), GPU vendor, and free storage — then selects the appropriate backend (`llama-cpp` CPU on Termux, CUDA / ROCm / Vulkan / IPEX-LLM or CPU on Linux, or local Ollama), tunes thread count, context window, batch size, `mmap`, and flash attention, and chooses a quantization that fits your live RAM. You don't need to know what any of that means.

**llamdrop is GPL v3 licensed. It cannot be sold. Ever.**

---

## Quick Links

| | |
|---|---|
| 📦 [Installation](Installation) | Install in two commands (release-pinned) |
| 🚀 [Getting Started](Getting-Started) | First-run walkthrough, menus, and chat commands |
| 🤖 [Model Catalog](Model-Catalog) | 26 curated models across 5 tiers with RAM requirements |
| 🔧 [How It Works](How-It-Works) | Modular architecture, security validation, and algorithms |
| 📱 [Device Compatibility](Device-Compatibility) | Confirmed working devices and GPU notes |
| 🗺️ [Roadmap](Roadmap) | Shipped releases through v0.10.5 and v1.0 plans |
| 🤝 [Contributing](Contributing) | How to help — no coding required |
| ❓ [FAQ & Troubleshooting](FAQ-and-Troubleshooting) | Common issues, diagnostics, and fixes |

---

## Who This Is For

- **Android phone users** — runs in Termux, no PC needed
- **Old laptop owners** — give older Intel/AMD/ARM machines a local AI workflow
- **Raspberry Pi and SBC users** — Pi 4, Pi 5, Orange Pi, and more
- **Linux users** — desktop, laptop, or WSL2, with automatic GPU / Ollama detection
- **Students and learners** in regions where $20/month is not a small amount
- **Anyone who has tried running local AI and given up** due to crashes, incompatibility, or confusion

---

## Current Version

**v0.10.5** — Security hardening, centralized boundary validation, CI security/coverage gates, expanded offline tests (58 tests), and container/DevContainer onboarding. See [Roadmap](Roadmap) and [CHANGELOG.md](https://github.com/DeVenLucaz/llamdrop/blob/main/CHANGELOG.md) for full details.

Platform support: Android (Termux) · Linux · Raspberry Pi · Windows (WSL2) · Chromebook (Linux mode) · Any ARM64 or x86_64 Linux environment.

---

## The Story

> This project started because one vibe-coder spent hours trying to run local AI on an Oppo F19 Pro+ with no PC and no budget. Dozens of crashes. Models that were incompatible. RAM errors with no explanation. When it finally worked — a tiny 1.5B model running in Termux — the thought was: nobody should have to go through all of that just to get started.
>
> llamdrop is the tool that should have existed already.

Built by [@DeVenLucaz](https://github.com/DeVenLucaz) and contributors.
