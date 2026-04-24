# Device Compatibility

Community-tested devices. If you've run llamdrop on your device, open a PR to add it here. Every entry directly helps someone with the same hardware know it will work before they try.

---

## How to Read This Table

| Column | Meaning |
|---|---|
| Device | The actual device name |
| Chipset | The processor inside |
| RAM | Total device RAM |
| Platform | How llamdrop was run |
| Max Stable Model | Largest model confirmed to run without crashing |
| Vulkan GPU | Whether GPU acceleration worked (N/A until v0.4) |
| Notes | Anything specific to know about this device |

---

## ✅ Confirmed Working

| Device | Chipset | RAM | Platform | Max Stable Model | Vulkan | Notes |
|---|---|---|---|---|---|---|
| Oppo F19 Pro+ 5G | Dimensity 800U | 8 GB | Android / Termux | Qwen2.5-1.5B Q4_K_M | ❓ | Original llamdrop test device |

---

## 🔄 Reported Working (Not Yet Verified)

| Device | Chipset | RAM | Platform | Reported By |
|---|---|---|---|---|
| Samsung Galaxy S25 | Snapdragon 8 Elite | 12 GB | Android / Termux | Community |

---

## Platform Support Status

| Platform | Status | Architecture | Notes |
|---|---|---|---|
| Android via Termux | 🎯 Primary test platform | ARM64 | Built and tested here first |
| Linux laptop / desktop | ✅ Fully supported | x86_64 or ARM64 | Any distro |
| Raspberry Pi 4 / 5 | ✅ Fully supported | ARM64 | |
| Windows PC via WSL2 | ✅ Should work | x86_64 | Via Windows Subsystem for Linux |
| Chromebook (Linux mode) | 🔄 Should work | ARM64 or x86_64 | |
| Orange Pi / other SBCs | 🔄 Should work | ARM64 | Any ARM64 Linux environment |
| iOS | ❌ Not supported | — | No proper terminal environment |

---

## Device Categories We Need Testers For

We need community reports for all of these. If you have one of these devices, run llamdrop and open a PR.

**Android phones — Budget (4–6 GB RAM)**
- Helio G series devices (Redmi Note, Narzo, Poco M series)
- Snapdragon 6xx devices (Galaxy A series, Moto G series)

**Android phones — Mid-range (8 GB RAM)**
- Dimensity 8xx devices
- Snapdragon 7xx devices

**Android phones — Flagship (12 GB+ RAM)**
- Snapdragon 8 Gen series
- Dimensity 9xxx series

**Linux laptops and desktops**
- Old Intel laptops (4–8 GB RAM, pre-2015)
- AMD budget laptops
- ARM laptops (Pinebook Pro, etc.)

**Single Board Computers**
- Raspberry Pi 4 (4 GB and 8 GB versions)
- Raspberry Pi 5
- Orange Pi 5
- Rock Pi

**Other**
- Chromebook (Linux mode)
- Old Mac (Intel, pre-2019)
- Windows PC via WSL2

---

## Add Your Device

1. Run llamdrop successfully on your device
2. Note the largest model that runs without crashing
3. Open a Pull Request editing `docs/DEVICES.md`

Use this template:

```
| Device Name | Chipset | X GB | Android/Termux or Linux | Model Name + Quant | ✅/❌/❓ | Any notes |
```

Questions about what to put? See [Contributing](Contributing).

---

*This list is 100% community-maintained. The more devices here, the more people llamdrop can confidently help.*
