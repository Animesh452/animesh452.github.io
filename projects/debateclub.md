---
layout: page
title: DebateClub — Multi-Agent Debate with LLM Judges
permalink: /projects/debateclub/
---

# DebateClub — Multi-Agent Debate with LLM Judges

**Live Demo:** [huggingface.co/spaces/AnimeshK509/debateclub](https://huggingface.co/spaces/AnimeshK509/debateclub)  
**Source:** [Files on Hugging Face Spaces](https://huggingface.co/spaces/AnimeshK509/debateclub/tree/main)  
**Note:** The free Hugging Face Space sleeps when idle, so the first visit can take about 30 seconds to start.

## Overview
Give DebateClub a resolution and a number of rounds. Two AutoGen agents, Affirmative and Opposition, take turns building and rebutting arguments. After each round a judging step scores both sides and produces a validated JSON verdict with per-side scores and reasoning. When all rounds are done, a Final Judge writes an overall verdict that names the strongest argument and any momentum shifts across rounds.

## Architecture
Topic + rounds (Gradio)
↓
Set up agents
↓
For each round:
→ Affirmative vs Opposition (AutoGen chat)
→ Scorer agent — natural-language analysis of both sides
→ Verdict agent — JSON verdict validated with Pydantic
→ Python adds the round's scores to the tally
↓
Final Judge agent — overall winner and summary
↓
Gradio streaming output — transcript, round scores, tally, final verdict

## How It Works
1. **Debate** — the two debater agents argue opposite sides of the resolution for one round.
2. **Score** — a Scorer agent analyzes both sides in plain language, citing specific arguments.
3. **Verdict** — a Verdict agent turns that analysis into structured JSON (`RoundVerdict`), checked against a Pydantic model.
4. **Tally** — Python accumulates the scores across rounds.
5. **Final verdict** — after the last round, the Final Judge synthesizes the overall result from the round verdicts.
6. **Streaming UI** — results stream into the Gradio interface as each round finishes.

## Key Design Decisions

**Why split judging into a Scorer and a Verdict agent?**  
A single agent asked to both reason carefully and emit strict JSON tends to do one of them worse. The Scorer produces grounded, argument-specific reasoning, and the Verdict agent uses that as context for its structured output.

**Why does Python do the arithmetic?**  
Scores are tallied deterministically in Python, and the Final Judge is only asked to synthesize, not recompute. A cross-field validation check rejects any verdict where the model changed the totals.

**How are malformed verdicts handled?**  
If the Verdict agent returns broken JSON or fails Pydantic validation, the error is fed back into the prompt for one retry before the run raises an error.

**Why the OpenAI-compatible endpoint for Gemini?**  
AutoGen 0.2 speaks the OpenAI API, so Gemini 2.5 Flash is called through Vertex AI's OpenAI-compatible endpoint. Authentication uses `google.auth.default()`, so the same code path works with local credentials in development and a narrowly scoped service account on Hugging Face Spaces.

## Tech Stack

| Component | Tool |
|-----------|------|
| Agent orchestration | AutoGen 0.2 |
| LLM | Gemini 2.5 Flash via Vertex AI |
| Validation | Pydantic v2 |
| UI | Gradio (streaming via Python generators) |
| Deployment | Hugging Face Spaces |

## Results and Known Limitations
Tested hands-on across multiple debate runs.

- **Position bias in the judge.** Across multiple runs, the side presented second (Opposition) won most rounds. This is a known failure mode of using an LLM as a judge. Possible fixes, not yet implemented: swapping the order and averaging, or several judges with different orderings.
- **Topic phrasing matters.** Resolutions like "X is better than Y" are easier to oppose than to defend. Topics framed as trade-offs give more balanced debates.

---
**Tech Stack:** Python, AutoGen, Gemini 2.5 Flash (Vertex AI), Pydantic, Gradio, Hugging Face Spaces
