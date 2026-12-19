# UPI & Card Decline Explainer + Idempotent Retry Lab (Juspay Concept)

> **Prototype note:** I was going through Juspay's payment orchestration flows and realized that mapping raw UPI and card decline codes to plain retry advice with duplicate webhook guards would cut merchant debugging time right inside the dashboard. So I built a quick prototype on sample data to show how that works. Would love your feedback!

An unofficial concept prototype by **Khushboo Malik** for **Juspay**.

## What it does
- Maps raw NPCI/UPI and issuer decline codes (`U30`, `ZM`, `U16`, `05`, `51`) to plain-language merchant reasons, smart retry windows, and hard-stop rules.
- Compares **Naive Retry** vs **Idempotent Orchestrator** when gateway callbacks arrive duplicated or out of order, keyed on `(order_id, attempt_seq, txn_id)`.
- Shows exact ledger settlement parity with masked payment tokens.

## Live Demo
https://khushboo-malik.github.io/juspay-upi-decline-retry-lab/
