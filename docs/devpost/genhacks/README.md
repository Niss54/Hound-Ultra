# GenHacks Submission Pack

- **Event:** GenHacks (`genhacks-open.devpost.com`)
- **Window:** 1 November 2026 (5:00 pm ET) – **26 December 2026 (5:00 pm ET)**
- **Format:** Solo submission (**Niss**)
- **Licence:** MIT (`Copyright (c) 2026 Niss`, see root `LICENSE`)

## Recommended Track

Pick **one** primary track on Devpost:

1. **Robotics & IoT** *(recommended if the physical rover is part of your submission)* — highlights the built ESP32-S3 / Arduino UNO R4 / Raspberry Pi 4 rover, 400 ms dead-man stop watchdog, and through-wall sensing stack.
2. **AI, Agentic Systems, Cybersecurity, and Dev Tools** *(strongest alternative if submitting as software-first)* — highlights the custom 23,372-parameter NumPy 1-D CNN running live in the browser plus 10+ in-browser models (D-FINE, MobileCLIP-S0, SlimSAM, Depth Anything V2, Whisper, AST, WebLLM).

Other available tracks: `Healthcare & Environmental`, `Open`. (Organizers may re-categorize if another track fits better.)

## Judging Criteria Mapping (5 criteria)

| GenHacks Criterion | Where HOUND proves it |
|---|---|
| **Impact** | Post-flood/collapse through-wall search need (Bhote Koshi flood, Aug 2026); $261.37 rover parts vs. $6,000 Range-R / $42,978.83 Delsar LD3; simulated 2.0 vs 4.0 rooms opened to find everyone |
| **Technical Execution** | 23,372-param 1-D CNN written from scratch in NumPy (hand-derived gradients) matching JS inference across all 30 bundled test windows; deterministic mission simulator; Bayesian fusion; A* hazard-aware planner; 99/99 robot/drone simulation cases; 33 self-tests (~2,000 checks) |
| **Creativity / Innovation** | Wi-Fi CSI through-wall sensing with messy-channel training (false alarms cut from 81 % → 11.1 %); drone-as-far-side-probe concept; 24-workspace digital twin + Model Forge + Timelines + Radio Twin |
| **Presentation** | Solo voice-over script in `docs/VIDEO.md` + live browser Demo mode (`Open the console` → `Watch the demo`) |
| **Readability / Design** | Single design system (`app/ui/tokens.css`, `base.css`), Demo vs. Advanced modes, clear reality labels on every workspace (`Live AI`, `Live algorithm`, `Real data`, `Built`, `Your device`, `Simulated`, `Concept`) |

## Pre-Submission Checklist & Warnings

- [ ] **Timeline rule check (IMPORTANT):** GenHacks rules state projects must be started **after 1 November 2026** and pre-existing projects/code can be disqualified. Be honest in `disclosure.md` — the Wi-Fi simulator/network (**15 Nov 2026**) and HOUND Command / robot & drone code (**23–28 Nov 2026**) fall inside 1 Nov – 26 Dec 2026, **but the physical rover hardware, CAD, and first drive firmware existed in September 2026**. Confirm with organizers before submitting whether referencing pre-existing hardware is permitted, or submit strictly the new Nov–Dec software work.
- [ ] **Video length check:** GenHacks recommends a demo video **up to 3 minutes** (judges may not watch past 3:00). The full script in `docs/VIDEO.md` matches the **3:59** cut — consider trimming ~60 s for the GenHacks upload, or keep the core demo (problem → live console → Wi-Fi AI → fusion → results) inside the first 3:00.
- [x] **Public source code URL:** `https://github.com/Niss54/Hound-Ultra` (configured as `origin`; push before submitting).
- [ ] **Live demo URL (optional but recommended):** Deploy and paste your live URL into Devpost.
- [ ] **Demo video URL:** Upload your solo-narrated demo video to YouTube or Vimeo (public/unlisted with embedding enabled) and attach it on Devpost.
- [ ] **AI & library disclosure:** Paste `disclosure.md` (or the AI/Tools section of `story.md`) into the Devpost project description, since GenHacks rules explicitly require crediting all open-source libraries, APIs, templates, and AI tools.
- [ ] **Solo participant:** Ensure only **Niss** is listed on the Devpost submission team.
- [ ] **Deadline:** Submit before **26 December 2026, 5:00 pm ET** (no late submissions accepted).

## Files in this pack

- `story.md` — Ready-to-paste Devpost project description (solo voice, GenHacks-aligned).
- `disclosure.md` — Standalone AI tools, open-source libraries, simulated-vs-real, and timeline disclosure.
