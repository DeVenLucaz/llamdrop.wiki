# Roadmap

llamdrop develops in phases. Each phase has a focused goal.

---

## v0.3 — Current Release ✅

**Goal: A fully working tool with smart model discovery**

- [x] One-command install, no compilation
- [x] Prebuilt `llama.cpp` binary download for Android (no source build required)
- [x] Auto device detection — RAM, CPU, OS, storage
- [x] Verified model catalog (`models.json`) with tier system
- [x] Live HuggingFace model search with RAM estimation
- [x] Resilient downloader — resume on connection drop, retry on failure
- [x] Smart quantization selection (Q4 vs Q2 based on available RAM)
- [x] Auto-tuned llama.cpp launcher
- [x] Basic chat loop
- [x] Multi-language UI (English + Hindi)
- [x] Background catalog update checker

---

## v0.4 — Next

**Goal: Stability, polish, and power-user features**

- [ ] "My Downloaded Models" — scan and list locally saved model files
- [ ] Session save and resume (persist conversations across launches)
- [ ] Live RAM monitor bar during chat
- [ ] Vulkan GPU acceleration flag for supported Mali/Adreno devices
- [ ] Better plain-language error messages (no raw stack traces)
- [ ] Storage check before download with a clear warning

---

## v0.5 — Community Growth

**Goal: Make llamdrop discoverable and community-driven**

- [ ] Web-based model catalog viewer (GitHub Pages — browse without Termux)
- [ ] Community device profile submission system
- [ ] Multi-language UI expansion: Spanish, Arabic, Portuguese, Swahili
- [ ] Automated model testing pipeline before catalog additions
- [ ] GitHub Discussions community space

---

## Future Ideas (Not Committed)

These are directions being considered, not confirmed plans:

- **Offline install package** — for users with limited or metered internet
- **llamdrop server mode** — run the model on your phone, access it from a browser on the same WiFi network
- **Multimodal model support** — image + text models, once small enough to run on constrained hardware
- **Model update notifications** — alert when a newer version of a downloaded model is in the catalog

---

## Known Risks and Mitigations

| Risk | Status | Mitigation |
|---|---|---|
| GPU acceleration on Mali chips | Deferred to v0.4 | Mali Vulkan support in llama.cpp is unstable on ARM. v0.3 defaults to CPU-only (safe). Vulkan will be opt-in with a clear warning. |
| `models.json` going stale | Active | URLs are version-pinned. Downloader checks for 404s before starting. Background updater pulls catalog changes automatically. |
| Storage space on budget phones | v0.4 | Storage check before download will warn clearly. Not blocking in v0.3. |
| llama.cpp build failures | Resolved in v0.3 | Switched to prebuilt binaries. No compilation required. |
| Android OOM killer | Partial mitigation | Context trimming significantly reduces OOM kills but cannot eliminate them entirely. Very long sessions on 4GB phones may still hit limits. |
| Windows Phone / iOS | Documented | Not supported. Linux terminal environment required. |

---

## Contributing to the Roadmap

If you have a feature request, open a GitHub Issue with the label `enhancement`. Describe the problem you're trying to solve, not just the feature — that helps prioritize things that matter to real users on real hardware.
