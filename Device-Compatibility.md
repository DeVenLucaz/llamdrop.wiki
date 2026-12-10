Community-tested devices and hardware support notes. If you've run llamdrop on your device, open a PR editing [`docs/DEVICES.md`](https://github.com/DeVenLucaz/llamdrop/blob/main/docs/DEVICES.md) to add it.

---

## How to Read This Table

| Column | Meaning |
|---|---|
| Device | Device name |
| Chipset | SoC / CPU inside |
| RAM | Total device RAM |
| Platform | How llamdrop was run |
| Max Stable Model | Largest model confirmed to run without crashing |
| Vulkan | Whether GPU acceleration worked |
| Notes | Device-specific observations |

---

## ✅ Confirmed Working

| Device | Chipset | RAM | Platform | Max Stable Model | Vulkan | Notes |
|---|---|---|---|---|---|---|
| Oppo F19 Pro+ 5G | Dimensity 800U | 8GB | Android / Termux | Qwen2.5-1.5B Q4 | ❓ | Original llamdrop dev device |

---

## 🔄 Reported Working (Not Yet Verified)

| Device | Chipset | RAM | Platform | Reported By |
|---|---|---|---|---|
| Samsung Galaxy S25 | Snapdragon 8 Elite | 12GB | Android / Termux | Community |

---

## Platform Support Status

| Platform | Status | Architecture | Notes |
|---|---|---|---|
| Android via Termux | 🎯 Primary test platform | ARM64 | Built and tested here first; Termux defaults safely to CPU backend |
| Linux laptop / desktop | ✅ Fully supported | x86_64 or ARM64 | Arch/CachyOS, Fedora, Debian/Ubuntu — Vulkan/CUDA/ROCm & Ollama auto-detected |
| Raspberry Pi 4 / 5 | ✅ Fully supported | ARM64 | Uses ARM64 Linux builds |
| Windows (WSL2) | 🔄 Supported in Linux mode | x86_64 / ARM64 | Dedicated `Platform.WSL` detection built in |
| Chromebook (Linux mode) | 🔄 Should work | ARM64 or x86_64 | Crostini Linux container |
| Orange Pi / SBCs | 🔄 Should work | ARM64 | Any ARM64 Linux |
| macOS | ❌ Dropped in v0.10.0 | — | Use Ollama or LM Studio instead |
| Windows (native) | ❌ Dropped in v0.10.0 | — | Use WSL2, Ollama, or LM Studio instead |
| iOS | ❌ Not supported | — | No native terminal environment |

---

## GPU Acceleration & Dynamic Probing

llamdrop detects GPU vendor at launch (`modules/hw_detect.py`) and pairs it with **Dynamic Backend Probing** (`modules/prober.py`):

| GPU / Backend | Environment | Status |
|---|---|---|
| Android Termux (`llama-cpp` pkg) | Android phones | ⚠️ CPU-only default — mobile GPU Vulkan drivers are frequently absent or slower than big-core CPU |
| Desktop Vulkan | Linux laptops/desktops (NVIDIA, AMD, Intel) | ✅ Auto-selected when supported (`999` layers offloaded) |
| NVIDIA CUDA / AMD ROCm / Intel IPEX-LLM | Linux desktops/workstations | ✅ Supported in `specs.py` / `install.sh` backend selection |
| Ollama HTTP API | Linux systems running Ollama | ✅ Auto-detected when Ollama server is active |

- **Empirical Micro-Benchmark:** On first launch with `llama-cli`, `prober.py` compares `CPU` (`-ngl 0`) vs `Vulkan` (`-ngl 999`) with a tiny 15M test model and saves the faster stable winner to `~/.llamdrop/config.json`.
- **IQ Quant Guard:** `IQ2` / `IQ3` / `IQ` quantizations automatically disable GPU offloading (`-ngl 0`) because Vulkan compute paths are incompatible with IQ kernels.
- **Manual Override:** Force `"backend": "cpu"` or `"vulkan"` anytime via the **Config** menu or `~/.llamdrop/config.json`.

---

## Device Tiers and What They Mean

`classify_tier()` in `modules/specs.py` maps total RAM into 5 tiers (tiers above 24GB Desktop/Workstation were removed in `v0.10.0` to stay focused on accessible devices):

| Tier | Device RAM | Typical Devices |
|---|---|---|
| Micro | `< 2 GB` | Entry-level phones, minimal Linux VMs |
| Low | `2 – 4 GB` | Budget Android phones, Raspberry Pi 4 (4GB) |
| Low-Mid | `4 – 6 GB` | Mid-range phones, older laptops |
| Mid | `6 – 12 GB` | Modern phones, Raspberry Pi 5 (8GB), mainstream laptops |
| High | `12 GB+` | Flagship phones, 12–24GB Linux laptops & desktops |

**Safety Limits & Power-User Overrides:**
By default llamdrop checks battery level (`warn_battery_below: 15`), manages live RAM trimming, and filters out unsupported models. Power users can override any safeguard via `~/.llamdrop/config.json` (`backend`, `allow_thermal_melt`, manual `threads`/`context_size`/`batch_size`) or press `[U]` in the browser to unhide models exceeding physical RAM.

---

## Devices We Need Testers For

- **Android phones — Budget (4–6GB RAM):** Helio G series, Snapdragon 6xx
- **Android phones — Mid-range (8GB RAM):** Dimensity 8xx, Snapdragon 7xx
- **Android phones — Flagships (12GB+ RAM):** Snapdragon 8 Gen / Elite, Dimensity 9xxx
- **Single Board Computers:** Raspberry Pi 4 (4GB/8GB), Raspberry Pi 5, Orange Pi 5, Rock Pi
- **Linux Laptops & WSL2:** Older Intel/AMD laptops (4–8GB RAM), ARM64 laptops, Windows 11 WSL2

---

## Add Your Device

1. Run llamdrop successfully on your device
2. Run `llamdrop doctor` and `llamdrop specs` to verify your profile
3. Note the largest model that runs cleanly without OOM and its `t/s` benchmark speed
4. Open a Pull Request editing `docs/DEVICES.md` in the main repository:

```text
| Device Name | Chipset | XGB | Android/Termux or Linux | Model + Quant | ✅/❌/❓ | Notes |
```
