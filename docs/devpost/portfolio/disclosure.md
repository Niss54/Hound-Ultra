# Project Disclosure (Evergreen / Reusable)

**Project:** HOUND Command · **Author:** Niss · **Licence:** MIT (`Copyright (c) 2026 Niss`)

## 1. Build Timeline

- **September 2026:** Physical rover hardware prototype, drive-base CAD (`assets/models/rover_cad.glb`), photographs, and initial drive firmware.
- **15 November 2026:** Wi-Fi channel simulator, 900 synthetic people generated in Blender, and the 23,372-parameter NumPy 1-D CNN training and evaluation results.
- **23–28 November 2026:** HOUND Command (24 workspaces, landing page, Demo and Advanced modes), `robot/` and `drone/` simulation/firmware stacks, 99-case practice building (`robot/sim/cases.py`), baseline comparisons (`tools/ml/baselines.py`), and film assets.
- **Earlier prototype:** A separate one-page operator console concept existed prior to 23 November; none of its code is used in this repository.

## 2. AI Tools Used During Development

- **Claude Code (Anthropic):** Wrote most of the console, simulation, and documentation code under written briefs (`orchestration/`) constrained by factual claim rules (`docs/FACTS.md`) and automated metric checks (`tools/export_eval.py`).
- **Codex (OpenAI):** Generated illustration and material textures in `assets/img/gen/`.
- **Human direction & verification (Niss):** Defined the goal, story, design bar, and honesty constraints; tested features in a real browser, diagnosed issues (such as a service worker intercepting Transformers.js model downloads), and verified fixes.

## 3. AI Models Inside the Product

All run locally in the browser or on a Raspberry Pi (no external API keys required):

- **HOUND Wi-Fi 1-D CNN** (custom, 23,372 parameters, NumPy / JS) plus int8, pruned, calibrated/conformal, and spiking variants.
- **D-FINE nano**, **MobileCLIP-S0**, **Depth Anything V2 small**, **SlimSAM**, **Whisper tiny**, **AST (AudioSet)** via Transformers.js.
- **Copilot:** rule-based router by default, plus optional 4-bit **Qwen2.5 (1.5B / 0.5B)**, **Llama 3.2 (1B)**, and **SmolLM2 (360M)** via WebLLM.

## 4. Third-Party Libraries, Assets & Data

- **Libraries:** three.js (MIT), d3 (ISC), MapLibre GL, Rapier (Apache 2.0), Transformers.js (Apache 2.0), WebLLM.
- **Fonts:** Instrument Serif, Instrument Sans, Geist Mono (SIL OFL, `assets/brand/fonts/`).
- **Imagery & data:** Aerial test photographs by dronepicr (CC BY 2.0, Wikimedia Commons); film shot materials/furniture by Poly Haven (CC0); terrain by Mapzen on AWS; satellite imagery © Esri, Maxar; map data © OpenStreetMap contributors (ODbL); plate boundaries from Bird (2003) PB2002 via `fraxen/tectonicplates`.
- **Trademarks:** NEMA 17, Raspberry Pi, and Arduino belong to their respective owners.

## 5. What Is Real vs. Simulated

| Status | Components |
|---|---|
| **Real and built** | Physical rover prototype, drive-base CAD, 400 ms dead-man stop firmware (Sept 2026); custom 1-D CNN and test results (evaluated on simulated data) |
| **Real data** | Terrain, satellite imagery, and map of Timure, Nepal; USGS earthquake feed |
| **Live algorithm (simulated input)** | Browser CNN inference, Bayesian fusion, A\* planner, coverage & residual risk, Monte Carlo missions, saliency, in-browser training (`Model forge`), self-tests |
| **Simulated** | Building collapse, people, decoys, hazards, rover/drone motion, radar/thermal/drone readings |
| **Concept (not built)** | Drone hardware, extra rovers, relay beacons, gas sensing, muon/GPR scans, most of `Horizon` |

## 6. Known Limitations

- No real-world human trial yet — every ML accuracy figure is from simulated Wi-Fi windows.
- Still, breathing-only people are found only **21.4 %** of the time on Wi-Fi alone.
- Wi-Fi amplitude cannot distinguish left vs. right; position comes from radar.
- The console is **not connected** to the physical rover.
- Triage priority scores are planning aids only, never medical assessments.
