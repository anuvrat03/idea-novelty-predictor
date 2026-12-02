# Idea & Novelty Readiness Scorer

A lightweight, single-file web tool to evaluate app ideas, score practical readiness across five key criteria, and generate a structured audit prompt for deeper novelty and prior-art screening in **Google AI Studio**.

## What This Tool Does

1. **Structured Idea Capture:** Breaks an idea into three clear parts:
   - **Idea Name**
   - **Core Problem, Workflow & Proposed Mechanism**
   - **Existing Tools vs. Candidate Novel Claim**
2. **5-Point Readiness Scoring (Out of 25):**
   - Real Problem & Frequency (1–5)
   - User Workflow Fit (1–5)
   - Build Feasibility (1–5)
   - Candidate Novelty / Distinctiveness (1–5)
   - Hard-to-Copy Combination (1–5)
3. **Instant Verdict & AI Audit Prompt:** Calculates a percentage score, gives a practical next-step recommendation, and generates a formatted prompt ready to paste into Google AI Studio for claim decomposition and prior-art search terms.

## How to Use

1. Open `index.html` in any browser (or via GitHub Pages).
2. Enter your idea details in plain language and adjust the five sliders.
3. Tap **Calculate Score & Audit Prompt** to review your readiness score and next-step verdict.
4. Tap **Copy AI Studio Prompt** and paste it into [Google AI Studio](https://aistudio.google.com/) to critique weak points, separate standard features from candidate novel claims, and generate search terms for Google Patents and GitHub.

## Score Guide

- **20–25 (80%+):** Strong candidate — build a focused prototype and verify prior art.
- **15–19 (60–79%):** Promising direction — refine the weakest dimension before full build.
- **Below 15 (<60%):** Needs refinement — test the core problem and workflow fit before writing code.

## Setup on GitHub Pages

1. Keep `index.html` in the root of your repository.
2. Go to **Settings → Pages**.
3. Under **Source**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Your app will be live at `https://<your-username>.github.io/<repository-name>/`.

## Disclaimer

This tool is an early-stage product and prior-art screening aid, not legal or patent advice. Consult a qualified IP/patent professional before making formal patent or novelty claims.
