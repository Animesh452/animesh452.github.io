---
layout: page
title: MatchDay — AI Football Companion
permalink: /projects/matchday/
---

# MatchDay — AI Football Companion

**Live Demo:** [matchday-901040990547.us-central1.run.app](https://matchday-901040990547.us-central1.run.app/)  
**World Cup 2026 results page:** [/results](https://matchday-901040990547.us-central1.run.app/results)  
**Originally built for:** Google Cloud Rapid Agent Hackathon — MongoDB Partner Track  
**Built solo**

## Overview
A conversational AI agent for football fans. Ask about any league, club, player or transfer, relive every result of the FIFA World Cup 2026, follow teams, and get guides to the World Cup host stadiums. It started as a World Cup 2026 assistant and has since grown into a general football companion.

## Architecture
Browser (chat + results page)
↓
FastAPI on Cloud Run
↓
Custom agent loop — Gemini via Vertex AI, 21 tools
├── World Cup snapshot (JSON) → all 104 matches of World Cup 2026
├── Gemini + Google Search grounding → general football, head-to-head
├── Discovery Engine → host stadium guides (RAG)
├── MongoDB MCP server → MongoDB Atlas (follows, reminders, predictions)
└── ESPN API → fixtures

| Capability | Backend |
|------------|---------|
| World Cup 2026 results | Static JSON snapshot built from ESPN |
| General football, head-to-head | Gemini with Google Search grounding |
| Venue guides | Google Cloud Discovery Engine |
| Follows, reminders, predictions | MongoDB Atlas via the MongoDB MCP server |
| Fixtures | ESPN public API |

## Features
- **Any football question** — leagues, clubs, players, transfers and news are answered with grounded Google Search. The agent is told to search before saying it doesn't know, and to verify claims about the current state of football in the same turn.
- **World Cup 2026 recap** — results, a team's run and its knockout path, plus a results page with the full bracket from the round of 32 to the final (extra time and penalties marked) and every group-stage result.
- **Follow teams** — any real club or national team, saved per user in MongoDB through the MCP server. Made-up teams are refused.
- **Host city venue guides** — retrieval-augmented answers about World Cup 2026 stadiums: getting there and what's nearby.
- **Head-to-head records** between any two teams.

Match reminders (with email delivery) and score predictions (3 points for an exact score, 1 for the right winner, with a leaderboard) are implemented but need upcoming fixtures, so for now the agent explains they're coming soon instead of inventing matches.

## Key Design Decisions

**A custom tool-calling loop, no agent framework**  
21 tools are declared for Gemini through the `google-genai` SDK. Model calls retry rate-limit and server errors with exponential backoff and jitter, and a failed turn is rolled back from the conversation history so a half-finished function call can't break later messages.

**All user state goes through the MongoDB MCP server**  
The MCP server runs as a Node.js subprocess started with the FastAPI app. Every read and write of user state goes through it, and every call result is checked for errors, so the agent can tell "nothing found" apart from "the call failed".

**Today's date comes from the server, not the model**  
The system instruction lives in its own file, with today's date and the user ID filled in on every request, so the model never relies on its training data for "today". The app refuses to start if the file or a placeholder is missing, and user IDs are validated because they're inserted into the prompt.

**World Cup data is validated before it's saved**  
The snapshot script pulls every match from ESPN and only writes the file if it finds exactly 104 matches and every computed winner, including penalty shootouts, agrees with ESPN's own winner flag. The bracket order on the results page is derived from match winners and fails loudly if the rounds don't fit together.

**A hardened public frontend**  
Replies are rendered with `marked` and sanitized with DOMPurify, both pinned with Subresource Integrity hashes.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| LLM | Gemini via Vertex AI (`google-genai` SDK) |
| Agent | Custom Python tool-calling loop |
| Backend | FastAPI (Python 3.11) |
| Deployment | Google Cloud Run |
| User state | MongoDB Atlas via MongoDB MCP server |
| Retrieval | Google Cloud Discovery Engine |
| Frontend | HTML, CSS, JavaScript, marked, DOMPurify |
| Email | Brevo SMTP |
| Secrets | GCP Secret Manager |
| Testing | pytest |

## Results
**Retrieval evaluation.** The venue retrieval was evaluated on 28 hand-labeled queries using the same retrieval function the agent calls: 24 answerable, scored on hit rate, recall and MRR, and 4 out-of-scope, scored on abstention.

At the API's default settings, 10 of 28 queries returned no documents at all. Probing showed Discovery Engine's relevance threshold was discarding correct results for short or loosely worded queries. A sweep across threshold levels led to `LOWEST` in production. Out-of-scope questions are left to Gemini, which is told to decline rather than make things up.

| Threshold | hit@2 | recall@2 | MRR |
|-----------|-------|----------|-----|
| API default | 0.583 | 0.569 | 0.583 |
| `LOWEST` (production) | **0.917** | **0.903** | **0.894** |

@2 is the production cutoff, since the agent receives the top 2 documents.

**Testing.** Unit tests cover the retrieval metrics, ESPN snapshot parsing (against a saved ESPN response), World Cup results filtering, team name aliases and the bracket ordering.

**Deployment.** The demo runs on Cloud Run in low-cost mode (minimum 0 instances), so the first request after an idle period has a cold start, and the chat shows a "waking up" message while it waits.

---
**Tech Stack:** Python, FastAPI, Gemini (Vertex AI), MongoDB Atlas, MongoDB MCP, GCP Cloud Run, Discovery Engine, ESPN API, Brevo SMTP
