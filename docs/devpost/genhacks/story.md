**Project:** HOUND Command · **Author:** Niss (solo submission) · **Watch:** [demo video](https://youtu.be/Is7ASfy1tH8) · **Try it:** [hound-ultra.vercel.app](https://hound-ultra.vercel.app) · **Code:** [github.com/Niss54/Hound-Ultra](https://github.com/Niss54/Hound-Ultra) · **Event:** GenHacks · **Recommended track:** Robotics & IoT *(or AI, Agentic Systems, Cybersecurity, and Dev Tools)*

## Someone is alive behind that wall. The Wi-Fi signal already knows it.

When a building collapses or fills with mud, rescuers face one question at every wall: **is anyone alive in there, and where?** Cameras need a gap. Dogs tire. Listening devices need the survivor to make a sound, and an unconscious survivor cannot.

A human body changes Wi-Fi as it passes through a wall, on all 51 subcarriers at once. **HOUND** combines a custom neural network written from scratch, a low-cost rover design, a concept probe drone, and **HOUND Command** — a 24-workspace browser operations console that turns every reading into one answer: **open this room first.**

| **86.9 %** | **2.0 vs 4.0** | **99 / 99** | **0.22 ms** |
|---|---|---|---|
| moving people found behind a wall (in simulation) | rooms opened before everyone is found vs. random order (in simulation) | practice cases met by the robot & drone code | per 10-second Wi-Fi window on a laptop CPU |

*All results are measured in simulation over real terrain of Timure, Nepal. The console is not connected to the physical rover. The drone is a concept design flown only in simulation.*

---

## Impact: Who it is for, and why it matters

After the Bhote Koshi flood of 26 August 2026, Nepal's disaster authority (NDRRMA) counted more than 1,400 dead and more than 5,000 missing by late September. HOUND is designed for district rescue teams and volunteer fire brigades who need to decide which room to open first without entering blind.

| Tool | Through a wall? | Cost / effort | Source |
|---|---|---|---|
| Camera or fibrescope | No — needs a gap | Low | — |
| Search dog | Scent only | 6 months to 2 years to certify | FireRescue1 / FEMA |
| Acoustic listening device (Delsar LD3) | Only if the person makes a sound | $42,978.83 list price | Safeware |
| Through-wall radar (Range-R) | Yes, up to ~15 m | ~$6,000 | Wikipedia / IPVM |
| **HOUND** | **Yes: Wi-Fi, radar, and thermal, plus room ranking** | **Rover parts bought: $261.37** | project parts list |

In 20 simulated searches of a five-room building with two hidden people, HOUND's ranked search opened **2.0 rooms** before everyone was found, compared to **4.0** in random order. Bayesian search averaged **8:49** to find a hidden person vs. **14:04** for a fixed route (**84 %** found within 20 minutes vs. **36 %**).

---

## Technical Execution: How it works

### 1. Custom Wi-Fi neural network (written from scratch)
- A 1-D convolutional neural network (**23,372 parameters**) implemented from scratch in NumPy — every gradient derived by hand and checked against finite differences.
- Reads a 10-second Wi-Fi channel state information (CSI) window across 51 subcarriers and answers two questions: **is someone there**, and **are they moving?**
- Runs live in JavaScript (`app/core/nn.js`) using the exact same weights, matching the Python reference on all 30 bundled test windows.

| Method (955 held-out simulated windows, same 11.1 % false-alarm rate) | Moving person found | AUC (moving vs. empty) |
|---|---|---|
| **HOUND 1-D CNN** | **86.9 %** | **0.941** |
| Logistic regression (306 hand-made features) | 66.4 % | 0.860 |
| Best hand-written rule | 44.9 % | 0.754 |

### 2. Why it works: messy data + multi-sensor fusion
- **Data decision:** 900 simulated people built in Blender (1.20–1.95 m, standing and lying, breathing and walking). Trained on clean signals, the network called **81 %** of realistic empty rooms a person. Adding realistic ESP32 faults (gain jumps, drift, noise, lost packets, timing jitter) and fans cut false alarms to **11.1 %**.
- **Sensor fusion:** A still, breathing-only person changes Wi-Fi by only 0.05–0.4 %, near chip noise (~0.5 %), so Wi-Fi alone finds only **21.4 %** of still people. HOUND fuses Wi-Fi with radar and thermal via **Bayes' rule** (every step shown on screen), keeps leads open down to 15 %, treats "blind" differently from "empty", and requires human approval before any route executes.

### 3. Additional on-device AI & algorithms
All run locally in the browser — nothing leaves the laptop:
- **D-FINE nano** (object/person detection in overhead scenes)
- **MobileCLIP-S0** (text-to-image search over drone tiles)
- **Depth Anything V2 small** (single-photo 3-D depth)
- **SlimSAM** (one-click slab/area segmentation)
- **Whisper tiny** (speech recognition / distress calls)
- **AST (AudioSet)** (527-class sound classification)
- **Copilot** (rules by default, 36/44 held-out requests right; optional WebLLM 4-bit models: Qwen2.5, Llama 3.2, SmolLM2)
- **Quantised int8 CNN** (23,716 bytes), **pruning**, **temperature calibration + conformal prediction**, **spiking CNN**
- **A\* hazard-aware planner**, **deterministic mission replay & forking (`Timelines`)**, **Rapier rigid-body rubble physics (`Structure`)**, **33 self-tests / ~2,000 checks (`System check`)**.

### 4. Reliability & fail-safe results (`robot/sim/cases.py`)
In simulation across 99 test cases (**99/99 met**):
- Motor-board cable cut while driving → watchdog stops wheels in **0.64 s (0.13 m)**; resumes on reconnect.
- Operator link drop → holds **1.3 s** after last command, keeps completed rooms, resumes cleanly.
- Silent Wi-Fi → flagged "no probe heard" (blind ≠ empty; never clears unchecked rooms).
- 30 % corrupt radio packets → ~2,800 broken packets discarded, 0 false confirmations.
- Damaged drone map → rejected and re-requested.
- Drone position loss → descends level at 0.22–0.57 m/s, motors off.
- 200 full console missions (600 hidden people, 400 decoys) → **600/600 found or flagged**, **0 decoys confirmed**.

---

## Creativity, Design & Readability

- **Plain ES modules**, zero framework, zero bundler, offline-capable via service worker (`sw.js`).
- **24 workspaces** grouped across Operate, Sense, Frontier, Understand, and System, with a clean **Demo mode** (story-first) and **Advanced mode** (every number and control).
- **Honest labeling everywhere:** Every workspace displays a clear label (`Live AI`, `Live algorithm`, `Real data`, `Built`, `Your device`, `Simulated`, or `Concept`), and triage scores are explicitly marked as planning aids, not medical assessments.

---

## How to run it

No build step and nothing to install:

```bash
git clone https://github.com/Niss54/Hound-Ultra.git && cd Hound-Ultra && python3 -m http.server 4400
```

Open `http://localhost:4400/` in Chrome or Edge (1440 px+ recommended). Press **Open the console**, then **Watch the demo**. Open `/tests/` to run the browser unit tests, or run `python3 robot/sim/cases.py` for the 99 robot/drone simulation cases.

---

## Disclosures (AI tools, libraries, data & limits)

See [disclosure.md](disclosure.md) for the complete breakdown of:
- AI coding tools used (**Claude Code / Anthropic**, **Codex / OpenAI**) and human browser verification;
- All open-source libraries, fonts, imagery, and terrain/map data credits;
- Exact timeline of what was built during **1 November – 26 December 2026** vs. pre-existing **September 2026** rover hardware;
- Known limitations (simulation-only accuracy, still-person Wi-Fi limit, console not connected to physical rover, drone is a concept design).
