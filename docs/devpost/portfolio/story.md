# HOUND Command — Master Portfolio Submission

> Reusable, event-neutral Devpost description designed for **"Import from portfolio"**. Zero hardcoded hackathon names, tracks, or deadlines.

**Name:** HOUND Command
**Author:** Niss
**Live:** https://hound-ultra.vercel.app
**Video:** https://youtu.be/Is7ASfy1tH8
**Code:** https://github.com/Niss54/Hound-Ultra
**Licence:** MIT (`Copyright (c) 2026 Niss`)
**Tagline:** A low-cost rover, a custom Wi-Fi neural network, and a 24-workspace browser console that tell a rescue team which room to open first.

---

## Someone is alive behind that wall. The Wi-Fi signal already knows it.

When a building collapses or fills with mud, rescuers face one question at every wall: **is anyone alive in there, and where?** Cameras need a gap. Dogs tire. Acoustic listening devices need the survivor to make a sound — and an unconscious survivor cannot.

A human body changes Wi-Fi as it passes through a wall, on all 51 subcarriers at once. **HOUND** brings together:
- a **custom 1-D convolutional neural network** written from scratch in NumPy (23,372 parameters, hand-derived gradients), running live in the browser;
- a **low-cost rover design** (ESP32-S3, Arduino UNO R4, Raspberry Pi 4, 24 GHz radar, thermal camera, 400 ms dead-man stop watchdog);
- a **concept probe drone** simulated to carry the Wi-Fi transmitter to the far side of a wall;
- **HOUND Command**, a **24-workspace browser operations console** that turns every reading into one answer: **open this room first.**

| **86.9 %** | **2.0 vs 4.0** | **99 / 99** | **0.22 ms** |
|---|---|---|---|
| moving people found behind a wall (in simulation) | rooms opened before everyone is found vs. random order (in simulation) | practice cases met by the robot & drone simulation stack | per 10-second Wi-Fi window on a laptop CPU |

*All results are measured in simulation over real terrain of Timure, Nepal. The console is not connected to the physical rover. The drone is a concept design flown only in simulation.*

---

## Inspiration & Problem

After the Bhote Koshi flood of 26 August 2026, Nepal's disaster authority (NDRRMA) counted more than 1,400 dead and more than 5,000 missing by late September. HOUND is built for district rescue teams and volunteer fire brigades who need to decide where to dig first without entering unsafe structures blind.

| Tool | Through a wall? | Cost / effort | Source |
|---|---|---|---|
| Camera or fibrescope | No — needs a gap | Low | — |
| Search dog | Scent only | 6 months to 2 years to certify | FireRescue1 / FEMA |
| Acoustic listening device (Delsar LD3) | Only if the person makes a sound | $42,978.83 list price | Safeware |
| Through-wall radar (Range-R) | Yes, up to ~15 m | ~$6,000 | Wikipedia / IPVM |
| **HOUND** | **Yes: Wi-Fi, radar, and thermal, plus room ranking** | **Rover parts bought: $261.37** | project parts list |

In 20 simulated searches of a five-room building with two hidden people, HOUND's ranked search opened **2.0 rooms** before everyone was found vs. **4.0** in a random order. Bayesian search averaged **8:49** vs. **14:04** for a fixed route (**84 %** found within 20 minutes vs. **36 %**).

---

## How it works

### 1. Custom Wi-Fi neural network (from scratch)
- 1-D CNN (**23,372 parameters**) implemented from scratch in NumPy, every gradient derived by hand and checked against finite differences.
- Reads 10 seconds of Wi-Fi channel state information (CSI) on 51 subcarriers and classifies **person vs. empty** and **still vs. moving**.
- Runs live in JavaScript (`app/core/nn.js`) with the exact same weights, matching the Python output on all 30 bundled test windows.

| Method (955 held-out simulated windows, 11.1 % false-alarm rate) | Moving person found | AUC (moving vs. empty) |
|---|---|---|
| **HOUND 1-D CNN** | **86.9 %** | **0.941** |
| Logistic regression (306 hand-made features) | 66.4 % | 0.860 |
| Best hand-written rule | 44.9 % | 0.754 |

### 2. Data quality & multi-sensor fusion
- **Messy-channel training:** 900 synthetic people generated in Blender (1.20–1.95 m, standing and lying, breathing and walking). Trained on clean signals, the network flagged **81 %** of realistic empty rooms as people. Adding real ESP32 faults (gain jumps, drift, noise, lost packets, timing jitter) and fans cut false alarms to **11.1 %**.
- **Bayesian sensor fusion:** Still, breathing-only people change Wi-Fi by only 0.05–0.4 % (near ~0.5 % chip noise), giving **21.4 %** Wi-Fi-only recall. HOUND fuses Wi-Fi with radar and thermal via Bayes' rule (every step displayed), keeps leads open down to 15 %, treats "blind" differently from "empty", and requires human approval before any route executes.

### 3. On-device AI & 24 workspaces
Plain ES modules — zero framework, zero bundler, offline-capable via service worker (`sw.js`). All AI runs locally in the browser:
- **D-FINE nano** (overhead person/object detection)
- **MobileCLIP-S0** (text-to-image search over drone tiles)
- **Depth Anything V2 small** (single-photo 3-D depth)
- **SlimSAM** (one-click segmentation)
- **Whisper tiny** (distress speech transcription & language ID)
- **AST (AudioSet)** (527-class sound classification)
- **Copilot** (rule-based router, 36/44 held-out requests right; optional WebLLM 4-bit Qwen2.5, Llama 3.2, SmolLM2)
- **Model forge:** int8 quantisation (23,716 bytes), pruning, temperature calibration + conformal prediction, spiking CNN
- **Workspaces:** Demo mode (story-first) and Advanced mode (24 workspaces across Operate, Sense, Frontier, Understand, System), each wearing a clear reality tag (`Live AI`, `Live algorithm`, `Real data`, `Built`, `Your device`, `Simulated`, `Concept`).

### 4. Reliability & fail-safe testing (`robot/sim/cases.py`)
Across 99 simulated robot/drone cases (**99/99 met**):
- Motor-board cable cut while driving → watchdog stops wheels in **0.64 s (0.13 m)**, resumes on reconnect.
- Operator link drop → holds **1.3 s**, preserves finished rooms, resumes cleanly.
- Silent Wi-Fi → flagged "no probe heard" (blind ≠ empty; never clears unchecked rooms).
- 30 % corrupt radio packets → ~2,800 broken packets discarded, 0 false confirmations.
- Damaged drone map → rejected and re-requested.
- Drone position loss → level descent at 0.22–0.57 m/s, motors off.
- 200 full console missions (600 hidden people, 400 decoys) → **600/600 found or flagged**, **0 decoys confirmed**.

---

## Built with

JavaScript (ES modules), HTML/CSS, three.js, WebGL, d3, MapLibre GL, Web Workers, Rapier, Transformers.js, WebLLM, Python, NumPy, C++, Arduino UNO R4, ESP32-S3, Raspberry Pi 4, Blender.

---

## Run locally

No build step, no API keys, and nothing to install:

```bash
git clone https://github.com/Niss54/Hound-Ultra.git && cd Hound-Ultra && python3 -m http.server 4400
```

Open `http://localhost:4400/` in Chrome or Edge (1440 px+ recommended). Press **Open the console** → **Watch the demo**. Run `/tests/` for browser self-tests or `python3 robot/sim/cases.py` for the 99 simulation cases.

---

## Transparency, AI disclosure & limits

See [disclosure.md](disclosure.md) for the complete AI tool disclosure, open-source/data credits, build timeline, real-vs-simulated matrix, and known limitations.
