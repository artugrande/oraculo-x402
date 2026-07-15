# Oráculo — x402 pay-per-quip agent

A minimal [x402](https://x402.org) demo on **Celo** for the Agentic Payments & DeFAI Hackathon (Track 2 — Most x402 Payments).

- **Seller**: a one-endpoint API (`GET /quip`) that returns `402 Payment Required`, then serves an AI-generated one-liner once a stablecoin micropayment settles.
- **Buyer (agent)**: a script that auto-pays the 402 through the Celo x402 facilitator and retrieves the quip.

Each successful call is a real x402 settlement on Celo mainnet.

> Built live on stream to demonstrate the register → build → settle → submit flow.
