# ChurnWhisper

A churn-signal tool for subscription businesses: it scores accounts for churn risk using a local LLM (Ollama) with a heuristic fallback, ingests signals from email, and wires Stripe checkout, webhooks, and a weekly digest.

## What's inside

- `index.html` — the single-file front end.
- `score/` — the scoring edge function (Ollama wrapper with heuristic fallback).
- `ingest/` — email webhook → score → database insert pipeline.
- `stripe/` — checkout, webhook handling, and weekly-digest cron.
- `imap-poll.js` — IMAP polling script.
- `deploy.sh` — deployment script.

## Tech

TypeScript edge functions, single-file HTML front end, Ollama, Stripe, Supabase (database insert).

## Status

Working prototype. The front end is a single self-contained HTML file; the back end is the three edge functions described above.
