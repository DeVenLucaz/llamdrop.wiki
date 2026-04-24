# llamdrop 🦙

> **Run AI on any device. No PC. No subscription. No struggle.**

llamdrop is a free, open-source terminal tool that lets anyone run a local AI model on their existing hardware — an Android phone, an old laptop, a Raspberry Pi, a budget PC — without needing a powerful machine, a cloud subscription, or technical expertise.

It reads your hardware automatically, finds AI models that will actually run on your specs, downloads the right quantization for your RAM, and launches it. You don't need to know what "quantization" means.

**llamdrop is GPL v3 licensed. It cannot be sold. Ever.**

---

## Quick Links

| | |
|---|---|
| 📦 [Installation](Installation) | Get llamdrop running in two commands |
| 🚀 [Getting Started](Getting-Started) | First run walkthrough |
| 🤖 [Model Catalog](Model-Catalog) | All supported models, tiers, and RAM requirements |
| 🔧 [How It Works](How-It-Works) | Architecture, modules, and design decisions |
| 📱 [Device Compatibility](Device-Compatibility) | Confirmed working devices |
| 🗺️ [Roadmap](Roadmap) | What's built, what's next |
| 🤝 [Contributing](Contributing) | How to help — no coding required |
| ❓ [FAQ & Troubleshooting](FAQ-and-Troubleshooting) | Common issues and fixes |

---

## Who This Is For

llamdrop is built for people who get left behind by every other AI tool:

- **Android phone users** — runs in Termux, no PC needed
- **Old laptop owners** — that 2012 machine collecting dust can run AI
- **Raspberry Pi and SBC users** — Pi 4, Pi 5, Orange Pi, and more
- **Students and learners** in regions where $20/month is not a small amount
- **Anyone who has tried running local AI and given up** due to crashes, incompatibility, or confusion

If you've ever seen a RAM spike kill your model, downloaded a 4GB file that turned out to be incompatible, or stared at a llama.cpp flag reference with no idea where to start — llamdrop was made for you.

---

## Current Version

**v0.3.0** — Active development. See [Roadmap](Roadmap) for status.

Platform support: Android (Termux) · Linux · Raspberry Pi · WSL · Chromebook (Linux mode) · Any ARM64 or x86_64 Linux environment.

---

## The Story

This project started because one developer spent hours trying to run local AI on an Oppo F19 Pro+ with no PC and no budget. Dozens of crashes. Models that were incompatible. RAM errors with no explanation. When it finally worked — a tiny 1.5B model running in Termux — the thought was: nobody should have to go through all of that just to get started.

llamdrop is the tool that should have existed already.

Built by [@ypatole035-ai](https://github.com/ypatole035-ai) and contributors.
