---
layout: page
title: Recon - Automated Job Search Pipeline
permalink: /projects/recon/
---

# Recon - Automated Job Search Pipeline

## Overview
Recon replaces the manual grind of searching job boards, checking whether you qualify, tailoring a resume for each role and writing cold emails with one daily pipeline. It scrapes new listings, screens each one with a local LLM, and, for the jobs you approve, drafts a tailored resume PDF and outreach messages. Sending is always manual: the pipeline automates preparation, not trust.

## Architecture
**8 AM — Scrape + Screen**
→ Sync approvals from Google Sheet to SQLite
→ Scrape LinkedIn and Indeed (Apify), poll Greenhouse and Lever APIs
→ Deduplicate against SQLite
→ Local LLM screens each job: yes / no / maybe + a one-line reason
→ Store results in SQLite and the Google Sheet

**Between runs — you review the sheet** and mark the jobs you want as `approved`.

**12 PM — Sync + Draft**
→ Read approvals from the sheet
→ Tailor the LaTeX resume with the LLM and compile to PDF
→ Draft a LinkedIn DM and a cold email
→ Mark the job `drafted` in SQLite and the sheet

Status flow: `pending → screened → approved → drafted`, with mismatches marked `skipped`.

## Features
- **Multi-source scraping** — LinkedIn and Indeed via Apify, plus direct polling of Greenhouse and Lever job board APIs for a configurable company watchlist.
- **Deduplication** — a SQLite table of seen jobs stops the same listing from being processed twice across runs or sources.
- **LLM fit screening** — the model reads the full job description and returns yes, no or maybe with a reason, filtering out senior, PhD-required and experience-mismatched roles.
- **Resume tailoring** — a LaTeX master resume with marked sections; the LLM rewrites only the summary, skills and project selection, then the resume compiles to PDF.
- **Outreach drafting** — a short LinkedIn DM and a longer cold email, personalized to the company and role.
- **Human approval in Google Sheets** — nothing is drafted until you approve it in the sheet.
- **Provider-agnostic LLM layer** — switching between Ollama, OpenAI, Anthropic and Gemini is a one-line config change.
- **Typed CLI and logging** — Typer commands for each stage, and a timestamped log per run.

## Key Design Decisions

**Why screen with an LLM instead of keyword filters?**  
Job titles don't say much. "Applied AI Engineer" can be entry-level or need five years of experience. The real signal is in the description ("3+ years", "new grads welcome"), so the model reads the whole thing and makes a call that keyword filters would miss in both directions.

**Why call Greenhouse and Lever directly?**  
Both expose free, unauthenticated JSON APIs for public job boards. For companies on those platforms, direct polling is faster, free and more reliable than scraping.

**Why require approval before drafting?**  
Drafting every "yes" and "maybe" would produce 15–20 tailored resumes a day, which is harder to review than the manual process. Approving first means compute is only spent on jobs you'll actually apply to.

**Why LaTeX for resumes?**  
LaTeX gives precise control over layout. Comment anchors mark the only sections the LLM may change, so education and contact details are never touched.

**Why LiteLLM?**  
One `generate()` function wraps every provider. The pipeline was tested with Llama 3.1 8B and moved to Qwen 2.5 14B for better instruction following, and it can move to a cloud model without code changes.

**Why Google Sheets as the UI?**  
It's free, works on any device, needs no frontend code and already supports filtering, which is all the "scan a list, decide, move on" workflow needs.

## Tech Stack

| Component | Tool |
|-----------|------|
| Language | Python 3.11 |
| Scraping | Apify (LinkedIn, Indeed), Greenhouse and Lever APIs |
| Database | SQLite |
| Review UI | Google Sheets (gspread) |
| LLM interface | LiteLLM |
| LLM | Ollama + Qwen 2.5 14B (local) |
| Resumes | LaTeX + MiKTeX (pdflatex) |
| Config and CLI | pydantic-settings, Typer |
| Scheduling | Windows Task Scheduler |

## Results
- Runs as two scheduled daily jobs: morning scrape and screen, midday drafting for approved roles.
- Runs on free tiers: Apify's free credit and local inference with Ollama.
- Sending stays fully manual by design. Every outbound message goes through a human.

---
**Tech Stack:** Python, LiteLLM, Ollama (Qwen 2.5), SQLite, Google Sheets API, Apify, LaTeX, Typer, Task Scheduler
