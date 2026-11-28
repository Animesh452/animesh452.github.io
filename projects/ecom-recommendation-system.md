---
layout: page
title: E-commerce Recommendation System
permalink: /projects/ecom-recommendation-system/
---

# E-commerce Recommendation System

**GitHub:** [Animesh452/ecommerce-recommendation-system](https://github.com/Animesh452/ecommerce-recommendation-system)

## Overview
An end-to-end ML engineering project: a recommendation engine that combines collaborative filtering, content-based filtering and an adaptive hybrid, served through a FastAPI service with an A/B testing framework and a monitoring layer. It covers data generation, ETL, model training, API serving, experimentation and cloud deployment. It was deployed to AWS ECS Fargate for testing and then torn down, so there is no live demo.

## Architecture
Synthetic data generator
↓
S3 data lake → AWS Glue ETL
↓
Model training (local) → CF model + CB data artifacts
↓
FastAPI service
├── A/B testing service
└── Monitoring service
↓
Docker image → Amazon ECR → ECS Fargate → CloudWatch Logs

A client calls a recommendation endpoint. The API either serves the requested model directly or, for A/B requests, routes the user to a model by hashing their user ID. Every response is logged to the experiment and performance trackers, which feed the monitoring and alerting endpoints.

## How It Works

**Data.** A synthetic dataset modeled on a fictional electronics retailer: 10,000 users, about 1,040 products and 185,141 interactions, with built-in patterns such as brand loyalty and category preferences so the models have something to learn.

**Collaborative filtering.** The user-item matrix is factorized with Truncated SVD (50 latent factors). Offline RMSE 1.984 and MAE 1.562 on a 1–5 rating scale.

**Content-based filtering.** Product vectors are built from TF-IDF on product text plus encoded category, brand and price. User profiles are aggregated from interaction history and ranked by cosine similarity, which handles cold start and gives explainable recommendations.

**Hybrid.** Blends CF and CB scores with weights that depend on how much history a user has:

| User interactions | CF weight | CB weight |
|-------------------|-----------|-----------|
| < 5 | 0.4 | 0.6 |
| 5–9 | 0.6 | 0.4 |
| ≥ 10 | 0.7 | 0.3 |

**A/B testing.** Users are assigned to a model deterministically by hashing their user ID against a configurable traffic split, so each user sees the same model throughout an experiment. Clicks and purchases are logged separately against the request. Results include CTR, conversion and latency per model, with a chi-square test on CTR and one-way ANOVA on response times. A winner is only declared once every model meets a minimum sample size.

**Monitoring.** A sliding window over the last 1,000 requests tracks latency, errors and throughput, with warning and critical alert thresholds, retraining triggers, cost estimates and a single health score.

## Key Design Decisions

**Exporting plain data instead of pickled classes.**  
Pickling the content-based model class failed when loading it from other scripts, because pickle stores classes by module path. The model is exported as plain data structures instead, so the API can load it without importing training code.

**Refusing to call a winner too early.**  
In the demo experiment the hybrid's conversion rate looked higher, but the difference wasn't significant. The framework correctly returned `insufficient_sample_size` instead of picking a winner.

**Scripted deploy and teardown.**  
One script builds the image, pushes it to ECR and runs it on Fargate. A second script removes every AWS resource, so a test deployment doesn't keep billing.

## Tech Stack

| Layer | Tools |
|-------|-------|
| ML | scikit-learn (Truncated SVD, TF-IDF, cosine similarity), pandas, NumPy |
| Statistics | SciPy (chi-square, one-way ANOVA) |
| API | FastAPI, Uvicorn, Pydantic |
| Containers | Docker (multi-stage build), Docker Compose |
| AWS | S3, Glue, ECR, ECS Fargate, IAM, CloudWatch Logs |

## Results
**Latency** (measured server-side in local Docker): about 9 ms for collaborative filtering, 13 ms for content-based and 31 ms for the hybrid, which computes both and merges them.

**A/B demo experiment.** The demo simulates 20 requests across 5 users to exercise the framework end to end, not to reach a business conclusion. The latency difference was significant (ANOVA, p < 0.001). The conversion difference was not (p ≈ 0.49), and the framework returned `insufficient_sample_size`.

**Known limitations.** The project prioritized building the full pipeline, and it says where it takes shortcuts:
- The API serves simplified CF and CB paths, and some response scores are placeholders rather than outputs of the trained models.
- Hybrid scores are blended without normalizing CF ratings and CB similarities to one scale, and the weights are hand-set heuristics.
- Experiments are held in memory, and the monitoring accuracy score and retraining progress are simulated.
- The data is synthetic.

---
**Tech Stack:** Python, scikit-learn, pandas, SciPy, FastAPI, Docker, AWS (S3, Glue, ECR, ECS Fargate, CloudWatch)
