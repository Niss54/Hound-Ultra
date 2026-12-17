# GenHacks Disclosure

This file documents AI usage, third-party tools/data, timeline of work, and what is real vs. simulated for **HOUND Command** (solo submission by **Niss**, licensed under the MIT License in root `LICENSE`).

## 1. Timeline & Pre-Existing Work (Honest Record)

GenHacks window: **1 November 2026 (5:00 pm ET) – 26 December 2026 (5:00 pm ET)**.

- **Built inside 1 November – 26 December 2026:**
  - **15 November 2026:** Wi-Fi channel simulator, 900 synthetic people generated in Blender, and the 23,372-parameter NumPy 1-D CNN training and evaluation results.
  - **23–28 November 2026:** HOUND Command (all 24 workspaces, landing page, Demo and Advanced modes), `robot/` and `drone/` simulation/firmware stacks, 99-case practice building (`robot/sim/cases.py`), baseline comparisons (`tools/ml/baselines.py`), and film assets.
- **Pre-existing before 1 November 2026:**
  - Physical rover hardware prototype, its CAD model (`assets/models/rover_cad.glb`), its photographs, and its initial drive firmware (**September 2026**).
  - An earlier one-page operator console concept (separate repository, not reused here).

*Organizer check recommended:* Because the physical rover hardware/CAD predates 1 November 2026, confirm with GenHacks organizers whether referencing pre-existing hardware is allowed under the event rules, or scope the submission solely to the Nov–Dec 2026 software.

## 2. AI Tools Used During Development

- **Claude Code (Anthropic):** Wrote most of the console, simulation, and documentation code under written briefs (`orchestration/`) constrained by factual claim rules (`docs/FACTS.md`) and automated metric checks (`tools/export_eval.py`).
- **Codex (OpenAI):** Generated illustration and material textures in `assets/img/gen/`.
- **Human direction & verification (Niss):** Set the product goal, story, design bar, and honesty constraints; tested features in a real browser and fixed real bugs (for example, catching a service worker issue that blocked Transformers.js model downloads during word search, then verifying the fix in the same browser).

## 3. AI Models Inside the Product

All models run locally on the user's machine (or Raspberry Pi):

- **HOUND Wi-Fi 1-D CNN** (custom, 23,372 parameters, NumPy / JS port) plus int8, pruned, calibrated/conformal, and spiking variants.
- **D-FINE nano**, **MobileCLIP-S0**, **Depth Anything V2 small**, **SlimSAM**, **Whisper tiny**, **AST (AudioSet)** via Transformers.js.
- **Copilot:** rule-based router by default, plus optional 4-bit **Qwen2.5 (1.5B / 0.5B)**, **Llama 3.2 (1B)**, and **SmolLM2 (360M)** via WebLLM.

## 4. Open-Source Libraries, Assets & Data Credits

- **Libraries:** three.js (MIT), d3 (ISC), MapLibre GL, Rapier (Apache 2.0), Transformers.js (Apache 2.0), WebLLM.
- **Type:** Instrument Serif, Instrument Sans, Geist Mono (SIL OFL, self-hosted in `assets/brand/fonts/`).
- **Imagery & data:** Aerial test photographs by dronepicr (CC BY 2.0, via Wikimedia Commons); materials/furniture in film shot by Poly Haven (CC0); terrain by Mapzen on AWS; satellite imagery © Esri, Maxar; map data © OpenStreetMap contributors (ODbL); plate boundaries from Bird (2003) PB2002 via `fraxen/tectonicplates`.
- **Trademarks:** NEMA 17, Raspberry Pi, and Arduino belong to their respective owners.

## 5. What Is Real vs. Simulated

| Status | Components |
|---|---|
| **Real and built** | Physical rover prototype, drive base CAD, 400 ms dead-man stop firmware (pre-existing Sept 2026); custom 1-D CNN and test results (simulated input data) |
| **Real data** | Terrain, satellite imagery, and map of Timure, Nepal; USGS earthquake feed |
| **Live algorithm on simulated input** | In-browser CNN inference, Bayesian fusion, A\* hazard-aware route planner, coverage & residual risk, Monte Carlo missions, saliency, in-browser training (`Model forge`), self-tests |
| **Simulated** | Building collapse, people, decoys, hazards, rover/drone motion, radar/thermal/drone readings |
| **Concept (not built)** | Drone hardware, second/third rovers, relay beacons, gas sensing, muon/GPR scans, most of `Horizon` |

## 6. Known Limits

- No real-world human trial yet — every reported ML accuracy figure is from simulated Wi-Fi windows.
- Still, breathing-only people are found only **21.4 %** of the time on Wi-Fi alone.
- Wi-Fi amplitude cannot localize left vs. right; position comes from radar.
- The console is **not connected** to the physical rover.
- Nothing in the console is a medical assessment; triage priority is a planning aid only.
