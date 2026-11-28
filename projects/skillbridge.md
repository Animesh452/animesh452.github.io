---
layout: page
title: SkillBridge — Skill Gap Analysis with CrewAI
permalink: /projects/skillbridge/
---

# SkillBridge — Skill Gap Analysis with CrewAI

**Live Demo:** [huggingface.co/spaces/AnimeshK509/skillbridge](https://huggingface.co/spaces/AnimeshK509/skillbridge)  
**GitHub:** [Animesh452/skillbridge](https://github.com/Animesh452/skillbridge)

## Overview
Paste a job description and upload a resume (PDF or DOCX). SkillBridge extracts the skills from each, works out which gaps matter most, and recommends one online course for each gap.

## Architecture
Job description + resume (Gradio)
↓
Parse inputs — Python, PDF/DOCX to text
↓
**Skills Analysis Crew**
→ JD analyzer (Llama 3.3 70B)
→ Resume analyzer (Llama 3.3 70B)
↓
Calculate gaps — Python, 1–10 score and priority bucket
↓
**Course Recommendation Crew**
→ Course researcher (Llama 3.1 8B + Serper search)
→ Course curator (Llama 3.3 70B)
↓
One-course-per-gap check — Python
↓
Formatted Markdown report

The pipeline is built with CrewAI Flows. `@start` and `@listen` steps orchestrate it, Pydantic models bind each task's structured output, and a shared state object carries the inputs, analysis, gaps, courses and report through every step.

## Key Design Decisions

**Why two different models?**  
The researcher runs on Llama 3.1 8B Instant because tool calling with Llama 3.3 70B on Groq intermittently failed with a malformed function-call format. The curator stays on 70B for quality judgment. The two models also have separate rate-limit buckets.

**Why a custom search tool?**  
The default Serper tool returns 3–5K tokens per call. Several searches in a row exceeded the 8B model's 6K tokens-per-minute limit. A lean wrapper returns only the title, URL and snippet for the top 5 results, about 80% smaller.

**Why enforce the course count in Python?**  
LLMs treat "output exactly N items" as a soft rule. A validator matches the curator's output to the input gaps by normalized skill name, drops extras, and re-runs the crew for any missing gap, so there is always exactly one course per gap.

**Working around a framework incompatibility.**  
CrewAI 1.14 adds Anthropic-style cache markers to system messages, which Groq rejects. A targeted patch disables the marker.

## Tech Stack

| Component | Tool |
|-----------|------|
| Orchestration | CrewAI Flows |
| LLMs | Groq — Llama 3.3 70B (reasoning), Llama 3.1 8B Instant (tool calls) |
| Search | Serper (custom lean wrapper) |
| Structured output | Pydantic |
| UI | Gradio |
| Deployment | Hugging Face Spaces |

## Known Limitations
- **No experience or seniority signal.** Skills are modeled as a name and level only, so a requirement like "3+ years leading a team" isn't compared against the resume.
- **Related skills aren't grouped.** LangChain, LangGraph and LangSmith count as separate gaps.
- **Rate limits.** Free-tier Groq caps tokens per minute and per day. Single runs fit comfortably, but heavy use will be throttled.

---
**Tech Stack:** Python, CrewAI, Groq (Llama 3.3 70B, Llama 3.1 8B), Serper, Pydantic, Gradio, Hugging Face Spaces
