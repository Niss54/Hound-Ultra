# Multi-Hackathon Quick Adapt Checklist ("Import from Portfolio")

Use `story.md` and `disclosure.md` as your master Devpost portfolio entry so you can reuse HOUND Command cleanly across hackathons that **allow pre-existing projects**.

## Before submitting to any new hackathon (2-minute check)

1. **Check the rules first:** Does this hackathon explicitly allow **pre-existing / ongoing projects**?
   - **Yes (open / portfolio allowed):** Import directly from Devpost portfolio and clearly state what is pre-existing + what new work (if any) you added during that event.
   - **No ("must start after kickoff"):** Do NOT submit unmodified pre-existing work — ask organizers or build a genuinely new submission.
2. **Pick the best track / category:**
   - Hardware / Robotics / IoT track *(emphasize the rover, ESP32-S3 CSI, 400 ms watchdog, sensor fusion)*
   - AI / ML / Computer Vision track *(emphasize the from-scratch 23,372-param CNN, messy-channel training decision, Model Forge, 10+ in-browser models)*
   - Disaster Relief / Social Impact / Open track *(emphasize Timure flood need, $261.37 vs $6,000–$42,979 cost, 2.0 vs 4.0 rooms opened)*
3. **Fill in the 3 live links on Devpost** *(kept blank in repo so nothing stale leaks)*:
   - **Try it URL:** `https://hound-ultra.vercel.app`
   - **Source code URL:** `https://github.com/Niss54/Hound-Ultra`
   - **Video URL:** your public/unlisted YouTube or Vimeo demo link (check event max duration — many cap at **2–3 min**!)
4. **Update the solo/team line:** Currently set to solo (**Niss**). Add teammates on Devpost if anyone joins for a specific event.
5. **No API keys / `.env` needed on Vercel:** The web console is 100 % static HTML/CSS/ES modules. Every AI model runs client-side.

## Deploy to Vercel (one-time)

No framework preset, no build command, no output directory override, **no environment variables**.

- **Option A (recommended — GitHub import):**
  1. Push this repo to GitHub.
  2. Go to Vercel → **Add New Project** → import the repo.
  3. Keep defaults (**Framework Preset: Other**, Build Command: empty, Output Directory: empty, Env Vars: none).
  4. Click **Deploy**.
- **Option B (Vercel CLI):**
  ```powershell
  npm i -g vercel
  vercel login
  vercel --prod
  ```
  *(Or `python3 tools/release.py snapshot` then `python3 tools/release.py deploy` once `vercel` CLI is installed.)*

`.vercelignore` already excludes `orchestration/`, `docs/`, `tools/`, `robot/`, `drone/`, and `*.md` from the deployed site. `vercel.json` sets cache and security headers.
