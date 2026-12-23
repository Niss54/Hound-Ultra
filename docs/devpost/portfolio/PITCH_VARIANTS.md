# Track-Specific Pitch Variants (Swap in 30 Seconds)

Keep `disclosure.md` honest and unchanged; swap **only** the tagline + opening paragraph of `story.md` to match the hackathon's theme.

---

## 1. AI / ML / Computer Vision Track

- **Tagline (148 chars):**
  `A 23,372-param Wi-Fi 1-D CNN written from scratch in NumPy, running live in-browser alongside 10+ on-device AI models for through-wall sensing.`
- **Opening hook:**
  > No public dataset of people behind collapsed walls exists, so I generated **900 synthetic people in Blender** and trained a **23,372-parameter 1-D CNN from scratch in NumPy** (every gradient hand-derived and checked against finite differences). Trained on clean signals, it mistook **81 %** of realistic empty rooms for a person; training on realistic ESP32 faults cut false alarms to **11.1 %** (**86.9 %** moving-person recall, **0.941 AUC** in simulation). The exact same weights run live in the browser at **0.22 ms/window**, fused via Bayes' rule with radar and thermal, alongside **D-FINE, MobileCLIP-S0, Depth Anything V2, SlimSAM, Whisper, AST, and WebLLM** — all 100 % client-side.

---

## 2. Robotics / Hardware / IoT Track

- **Tagline (143 chars):**
  `A $261.37 mecanum search-and-rescue rover (ESP32-S3, UNO R4, Pi 4) with a 400 ms dead-man stop watchdog and a 24-workspace digital twin console.`
- **Opening hook:**
  > HOUND pairs a low-cost physical rover (**aluminum extrusion, 4× NEMA 17 mecanum wheels, Arduino UNO R4, Raspberry Pi 4, 2× ESP32-S3, HLK-LD2450/LD2410C radars, MLX90640 thermal camera**) with a **400 ms hardware dead-man stop watchdog** and a 24-workspace 3-D digital twin console. Across **99/99 simulated robot and drone practice cases**, cutting the motor cable stops the wheels in **0.64 s (0.13 m)**, dropping the link holds safely, and silent Wi-Fi is flagged as **blind, never empty**. *(Console is not yet connected to the physical rover; drone is a concept design.)*

---

## 3. Social Impact / Disaster Relief / Humanitarian Track

- **Tagline (145 chars):**
  `Helping small rescue teams decide which collapsed room to open first using $261.37 rover parts and Wi-Fi AI — instead of $6,000–$42,979 tools.`
- **Opening hook:**
  > After the Bhote Koshi flood of 26 August 2026 (more than **1,400 dead, 5,000+ missing**), rescuers faced one question at every damaged building: *is anyone inside, and where?* Commercial through-wall radar costs **~$6,000**, and acoustic kits like the Delsar LD3 list at **$42,978.83** (requiring survivors to make sound). HOUND uses **$261.37** of rover parts and a browser-only console so any team with a laptop can run offline, rank rooms by evidence, and avoid entering unsafe buildings blind (**2.0 vs. 4.0 rooms opened** in simulation).

---

## 4. Education / Interactive Science & ML Lab Track

- **Tagline (146 chars):**
  `An interactive 24-workspace browser lab for learning Wi-Fi wave physics, from-scratch CNN training, Bayesian fusion, and fail-safe robotics.`
- **Opening hook:**
  > **HOUND Command** turns real-world engineering into a hands-on browser classroom with zero setup and zero server keys. Students can watch **51 Wi-Fi subcarriers** scatter in the **Radio Twin**, train a **clean vs. noisy-channel 1-D CNN** live in **Model Forge**, quantise it to **int8 (23,716 bytes)**, step through **Bayesian sensor fusion** one likelihood ratio at a time, practice operator decisions in **Training**, and fork deterministic simulations in **Timelines** — all in plain ES modules offline after one visit.
