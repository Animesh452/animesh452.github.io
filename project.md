---
layout: page
title: Projects
permalink: /projects/
---

# My Projects

## Agentic AI

### MatchDay — AI Football Companion

**Tech Stack:** Python, FastAPI, Gemini (Vertex AI), MongoDB Atlas, MongoDB MCP, GCP Cloud Run, Discovery Engine

Conversational agent for football fans, originally built for the **Google Cloud Rapid Agent Hackathon** (MongoDB partner track). Answers any football question with grounded Google Search, recaps all 104 matches of World Cup 2026 with a full results bracket, follows teams through the MongoDB MCP server, and guides fans to host stadiums with Discovery Engine RAG. Custom tool-calling loop with 21 tools, retries with backoff, and validated data. Venue retrieval was evaluated on 28 hand-labeled queries, raising hit@2 from 0.583 to 0.917.

**Live Demo:** [matchday-901040990547.us-central1.run.app](https://matchday-901040990547.us-central1.run.app/)

[Learn More →](/projects/matchday/)

---

### SkillBridge — Skill Gap Analysis with CrewAI

**Tech Stack:** Python, CrewAI Flows, Groq (Llama 3.3 70B, Llama 3.1 8B), Serper, Pydantic, Gradio

Paste a job description and upload a resume. Two CrewAI teams of agents extract skills from each side, Python scores and prioritizes the gaps, and a research-and-curate step recommends one online course per gap. Mixes models for reliable tool calling and enforces the one-course-per-gap rule in Python.

**Live Demo:** [huggingface.co/spaces/AnimeshK509/skillbridge](https://huggingface.co/spaces/AnimeshK509/skillbridge)

[Learn More →](/projects/skillbridge/) | [GitHub →](https://github.com/Animesh452/skillbridge)

---

### DebateClub — Multi-Agent Debate with LLM Judges

**Tech Stack:** Python, AutoGen, Gemini 2.5 Flash (Vertex AI), Pydantic, Gradio

Two AutoGen agents argue opposite sides of a resolution over several rounds. A two-stage judge (a Scorer, then a Verdict agent with Pydantic-validated JSON) scores each round, Python keeps the tally, and a Final Judge writes the overall verdict. Documents its own LLM-as-judge position bias.

**Live Demo:** [huggingface.co/spaces/AnimeshK509/debateclub](https://huggingface.co/spaces/AnimeshK509/debateclub)

[Learn More →](/projects/debateclub/)

---

## ML/NLP

### Support Ticket Router + Responder

**Tech Stack:** Python, DistilBERT, Llama 3.2 3B, QLoRA, bitsandbytes, Weights & Biases, SLURM

End-to-end ML system for customer support triage. Fine-tuned DistilBERT (99.9% accuracy) for classification + Llama 3.2 3B with QLoRA for response generation. Trained on ASU Sol Supercomputer (A100) via SLURM. Only 0.6% of parameters trained — 37MB adapter vs 6GB full model.

**Live Demo:** [huggingface.co/spaces/AnimeshK509/ticket-router](https://huggingface.co/spaces/AnimeshK509/ticket-router)

[Learn More →](/projects/ticket-router/)

---

### STaB-RAG: Weighted Multi-Signal Retrieval for Tables

**Focus:** RAG ranking for semi-structured data

Team project on a weighted reranking pipeline that combines dense embeddings, BM25 lexical matching and structural similarity for table-based QA, evaluated on NQ-Tables with BEIR benchmarks. My part was corpus chunking and evaluation.

[Learn More →](/projects/stab-rag/)

---

### Medical Premium Prediction System

**Tech Stack:** Python, Random Forest, XGBoost, SHAP

Built an interpretable ML pipeline for insurance premium prediction with strong generalization and SHAP-based analysis.

[Learn More →](/projects/medical-premium/)

---

### Driver Monitoring System using Computer Vision

**Tech Stack:** OpenCV, TensorFlow, VGG16

Peer-reviewed research (ACCAI 2024) on real-time detection of driver drowsiness and unsafe behavior using facial landmarks and CNNs.

[Learn More →](/projects/driver-monitoring-system/)

---

### Speech Recognition Model Optimization

**Tech Stack:** CNN, LSTM, Transformer

Compared deep learning architectures for speech command recognition with attention mechanisms and accuracy benchmarking.

[Learn More →](/projects/speech-recognition/)

---

### Emotion Detection System

**Tech Stack:** Deep Learning, Computer Vision

Explored facial emotion recognition techniques using CNN-based models and feature extraction methods.

[Learn More →](/projects/emotion-detection/)

---

### E-commerce Recommendation System

**Tech Stack:** Python, scikit-learn, FastAPI, Docker, AWS ECS Fargate

End-to-end recommender combining collaborative filtering (Truncated SVD), content-based filtering (TF-IDF) and an adaptive hybrid, served through FastAPI with an A/B testing framework, significance tests and a monitoring layer. Containerized and deployed to AWS ECS Fargate for testing.

[Learn More →](/projects/ecom-recommendation-system/)

---

## Systems / Applied AI

### GoodFirstFindr

**Tech Stack:** Python, FastAPI, Groq, Llama 3.3 70B, Neon PostgreSQL, Render

GitHub good-first-issue finder with a four-dimension scoring pipeline (skill match, repo health, competition, freshness) and LLM reranking via Groq. Persistent skill profiles and saved issues in Neon PostgreSQL. Vibe-coded with OpenAI Codex.

**Live Demo:** [goodfirstfindr.onrender.com](https://goodfirstfindr.onrender.com)

[Learn More →](/projects/goodfirstfindr/)

---

### Recon — Automated Job Search Pipeline

**Tech Stack:** Python, LiteLLM, Ollama (Qwen 2.5 14B), SQLite, Google Sheets API, Apify, LaTeX

Daily pipeline that scrapes LinkedIn, Indeed, Greenhouse and Lever, screens each job with a local LLM (yes / no / maybe plus a reason), and drafts a tailored LaTeX resume and outreach messages only for jobs approved in a Google Sheet. Sending always stays manual.

[Learn More →](/projects/recon/)

---

### Data Processing Pipeline (DPS)

**Tech Stack:** Kafka, Kubernetes, Neo4j

Built a distributed data processing pipeline with graph-based analytics and scalable ingestion.

[Learn More →](/projects/data-pipeline-dps/)

---

### Mobile Edge Computing with DDQN

**Focus:** Conceptual design for energy-efficient task scheduling

Proposed a reinforcement-learning-based framework for optimizing task scheduling in mobile edge environments.

[Learn More →](/projects/mobile-edge-ddqn/)

---

## Applications

### Oneironauts 🌙

**Tech Stack:** Python, Llama 3.2 3B, Modal, Whisper, Gradio

Built for the **HuggingFace Build Small Hackathon** (Track 2) — won two achievements: Offbrand and Fieldnotes. A dream fragment becomes a branching narrative with voice input via Whisper, scene generation via Llama 3.2 3B on a Modal A10G endpoint, and 4-level deep choice trees.

**Live App:** [huggingface.co/spaces/build-small-hackathon/oneironauts](https://huggingface.co/spaces/build-small-hackathon/oneironauts)

[Learn More →](/projects/oneironauts/)

---

### TrustMed-AI

**Tech Stack:** RAG, Neo4j, Knowledge Graphs

Developed a healthcare-focused conversational system integrating structured medical knowledge with retrieval-augmented generation.

[Learn More →](/projects/trustmed-ai/)

---

### Tic-Tac-Toe with AI (Android)

**Tech Stack:** Android, Minimax, Bluetooth

Implemented an AI-powered Tic-Tac-Toe game with multiplayer support and optimized decision-making.

[Learn More →](/projects/tic-tac-toe/)

---

### Scribee

**Tech Stack:** NLP, Text Processing

An exploratory project focused on transcription, summarization, and text intelligence workflows.

[Learn More →](/projects/scribee/)