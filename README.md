# Judicial Case Tracker & Plain-Language Alert System

An end-to-end prototype that tracks court case status changes and notifies litigants via SMS/WhatsApp with AI-generated, plain-language summaries — instead of requiring manual court visits or parsing legal jargon.

## Problem

India's district courts hold tens of millions of pending cases. Litigants and lawyers currently have to manually check court portals or visit in person to learn about hearing dates, status changes, or new orders. Legal documents are also written in dense jargon that's hard for non-lawyers to understand.

## What this does

1. **Tracks case data** (status, hearing dates, case stage) for a set of cases.
2. **Detects changes** between snapshots — e.g., a hearing date moved, a case was disposed, an order was uploaded.
3. **Summarizes changes in plain language** using an LLM (GPT), so litigants get a 2-3 sentence factual update instead of raw legal fields.
4. **Sends real notifications** via Twilio (SMS/WhatsApp) when a change is detected.

## Current status: Prototype

This repo currently contains a working **Colab notebook prototype** that proves the full pipeline (detect → summarize → notify) end-to-end using a representative sample dataset modeled on real eCourts/NJDG fields.

**Why a sample dataset:** India's official case-status portals (eCourts) disallow automated scraping via robots.txt, and the NJDG Open API is currently restricted to government/institutional access. This project is built to plug into a legitimate data source once available (official eCourts API registration, or NJDG aggregate stats), without changing the core architecture — the change-detection, summarization, and notification logic is fully source-agnostic.

## Tech stack

- **Data**: Pandas (prototype) → planned: Cloud SQL (PostgreSQL)
- **Summarization**: OpenAI GPT API
- **Notifications**: Twilio (SMS/WhatsApp)
- **Planned deployment**: Google Cloud Platform — Cloud Run, Cloud Scheduler, Cloud SQL, Secret Manager

## Planned architecture (next phase)

```
Data source → Cloud Run Job (fetch) → Cloud SQL (snapshot storage)
                                            ↓
                              Cloud Function (change detector)
                                            ↓
                    Cloud Function (GPT summarizer) → Twilio (notify)
                                            ↓
                              Cloud Run (FastAPI) → Web dashboard
```

## Files

- `notebooks/judicial_tracker_prototype.ipynb` — full working prototype
- `data/agra_case_data_sample.csv` — sample dataset (500 synthetic cases modeled on real eCourts fields, Agra district)

## Responsible use notes

- This system **does not provide legal advice**. All AI-generated summaries are factual restatements of status changes, explicitly prompted to avoid legal interpretation, and are labeled as automated.
- Designed to respect official portal access policies — built to use legitimate APIs/data sources rather than scraping restricted endpoints.

## Roadmap

- [ ] Integrate with official eCourts API or NJDG aggregate data
- [ ] Move pipeline to GCP (Cloud Run + Cloud SQL + Cloud Scheduler)
- [ ] Build web dashboard for case search and subscription
- [ ] Add delivery tracking and retry logic for notifications
- [ ] User testing with real litigants/advocates
