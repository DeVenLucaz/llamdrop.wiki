Community-tested devices. If you've run llamdrop on your device, open a PR to add it here.

---

## How to Read This Table

| Column | Meaning |
|---|---|
| Device | The actual device name |
| Chipset | The processor inside |
| RAM | Total device RAM |
| Platform | How llamdrop was run |
| Max Stable Model | Largest model confirmed to run without crashing |
| Vulkan | Whether GPU acceleration worked |
| Notes | Anything specific to this device |

---

## ✅ Confirmed Working

| Device | Chipset | RAM | Platform | Max Stable Model | Vulkan | Notes |
|---|---|---|---|---|---|---|
| Oppo F19 Pro+ 5G | MediaTek Dimensity 720 | 8GB | Android / Termux | Qwen2.5-1.5B Q4_K_M | ✅ Mali (ARM) | Original llamdrop dev device. Mali GPU detected. 71 t/s on SmolLM2 135M. |

---

## 🔄 Reported Working (Not Yet Verified)

| Device | Chipset | RAM | Platform | Reported By |
|---|---|---|---|---|
| Samsung Galaxy S25 | Snapdragon 8 Elite | 12GB | Android / Termux | Community |

---

## Platform Support Status

| Platform | Status | Architecture | Notes |
|---|---|---|---|
| Android via Termux | 🎯 Primary test platform | ARM64 | Built and tested here first |
| Linux laptop / desktop | ✅ Fully supported | x86_64 or ARM64 | Any distro |
| Raspberry Pi 4 / 5 | ✅ Fully supported | ARM64 | |
| Windows PC via WSL2 | ✅ Should work | x86_64 | Via Windows Subsystem for Linux |
| Chromebook (Linux mode) | 🔄 Should work | ARM64 or x86_64 | |
| Orange Pi / other SBCs | 🔄 Should work | ARM64 | Any ARM64 Linux |
| iOS | ❌ Not supported | — | No proper terminal environment |

---

## Vulkan GPU Acceleration

llamdrop auto-detects GPU support at launch. Supported GPUs:

| GPU Type | Devices | Status |
|---|---|---|
| Adreno (Qualcomm) | Snapdragon phones | ✅ Detected via `/dev/kgsl-3d0` |
| Mali (ARM) | MediaTek, some Samsung | ✅ Detected via `/dev/mali0` |
| Desktop Vulkan | Linux laptops/desktops | ✅ Detected via vulkaninfo / ICD loader |

GPU layers are offloaded conservatively based on available RAM:
- 4GB+ free → 20 layers
- 2.5GB+ free → 10 layers
- 2GB+ free → 5 layers
- Under 2GB → CPU only

---

## Devices We Need Testers For

**Android phones — Budget (4–6GB RAM)**
- Helio G series (Redmi Note, Narzo, Poco M series)
- Snapdragon 6xx (Galaxy A series, Moto G series)

**Android phones — Mid-range (8GB RAM)**
- Dimensity 8xx devices
- Snapdragon 7xx devices

**Android phones — Flagship (12GB+ RAM)**
- Snapdragon 8 Gen series
- Dimensity 9xxx series

**Single Board Computers**
- Raspberry Pi 4 (4GB and 8GB)
- Raspberry Pi 5
- Orange Pi 5
- Rock Pi

**Other**
- Chromebook (Linux mode)
- Old Intel Mac (pre-2019)
- Windows PC via WSL2

---

## Add Your Device

1. Run llamdrop successfully on your device
2. Run `llamdrop doctor` and note all the green checks
3. Note the largest model that runs without crashing and its t/s speed
4. Open a Pull Request editing `docs/DEVICES.md`

Template:
```
| Device Name | Chipset | X GB | Android/Termux or Linux | Model + Quant | ✅/❌/❓ | Notes |
```

*This list is 100% community-maintained. The more devices here, the more people llamdrop can confidently help.*
