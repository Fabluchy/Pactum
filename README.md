# Pactum

### Make a promise. Make a pact. Move forward with confidence.

**A Stellar-powered platform for agreements, payments, and the commitments behind them.**

[![Stellar](https://img.shields.io/badge/Built%20on-Stellar-7D00FF?style=for-the-badge&logo=stellar&logoColor=white)](https://stellar.org/)
[![Soroban](https://img.shields.io/badge/Smart%20contracts-Soroban-151515?style=for-the-badge)](https://developers.stellar.org/docs/build/smart-contracts/overview)
[![Network](https://img.shields.io/badge/Network-Testnet-00A5A8?style=for-the-badge)](https://stellar.expert/explorer/testnet)
[![License: MIT](https://img.shields.io/badge/License-MIT-40A46F?style=for-the-badge)](./LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/LynxXProtocol/Pactum/ci.yml?branch=main&style=for-the-badge&label=CI)](https://github.com/LynxXProtocol/Pactum/actions/workflows/ci.yml)

[Explore the idea](#the-idea) · [Try the demo](#try-the-demo) · [Get started](#getting-started) · [Contribute](#contributing)

---

## The idea

Everyday agreements are easier to keep when everyone understands the promise, the next step, and what happens if plans change. Pactum is evolving from a commitment registry into **Payment Pacts**: a simple way for people to agree on terms, follow progress, and handle payments with more clarity.

Think of a freelancer and a client agreeing on a deliverable. They can see the agreed terms and status, review the work, and understand how payment or a dispute should be handled. Pactum's existing commitment registry provides a record of agreements and their outcomes; Stellar and Soroban provide the foundation for wallet-connected, programmable workflows.

> **Project status:** Pactum is under active development. The demo is simulated and non-financial. Payment, escrow-provider, account-recovery, and other components are at different stages of integration; do not assume every flow is production-ready or that funds are protected by an unimplemented feature.

## What we're building

| Capability                   | What it means for people                                                         | Current direction                                                                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Payment pacts**            | Put the parties, terms, and next steps in one place.                             | Buyer and seller journeys are being developed alongside shared payment-domain and settlement modules.                                      |
| **Wallet-connected actions** | Connect a compatible Stellar wallet and review what you're authorizing.          | Wallet capability adapters and account-authority components are in the repository; support varies by wallet and flow.                      |
| **Payments and escrow**      | Make an agreed payment flow easier to understand, including funding and release. | Settlement, funding, and escrow-binding components are being integrated. A provider decision and end-to-end verification remain important. |
| **Delivery and disputes**    | Review work, raise a concern, and understand possible outcomes.                  | Delivery, dispute, and refund components and interfaces are under development.                                                             |
| **Commitment history**       | See recorded commitments and their outcomes.                                     | The Soroban registry and indexer form the existing commitment-history foundation.                                                          |
| **Privacy research**         | Explore ways to verify a claim without exposing every detail.                    | The repository contains a zero-knowledge reputation proof project; it is not a claim that every pact is private.                           |

Features and interfaces can change as the product develops. See the [open issues](https://github.com/LynxXProtocol/Pactum/issues) and [Payment Pacts documentation](./docs/payment-pacts/README.md) for current work.

## How a payment pact is intended to work

```text
  Agree on terms       Follow the work       Review the outcome
  ──────────────       ───────────────       ──────────────────
  Buyer + seller  →    Delivery + status  →  Approval or concern
          │                                         │
          └──── Wallet-connected settlement ────────┘
                    where supported
```

1. **Agree:** the parties understand who is involved, what is expected, and the relevant terms.
2. **Follow:** the pact tracks the work and its state so both sides know what happens next.
3. **Resolve:** the buyer can review a delivery; supported payment, refund, or dispute paths depend on the integrated contracts and provider.
4. **Remember:** the commitment registry and indexer provide the foundation for a verifiable history of recorded outcomes.

This is the intended product journey, not a guarantee that every step is available end to end today.

