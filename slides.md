---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev

# some information about your slides (markdown enabled)
title: ERC-1202 Voting Standard @ EIP Summit / Devconnect 2025
info: |
  ## ERC-1202 Voting Standard @ EIP Summit / Devconnect 2025
  Zainan Victor Zhou (xinbenlv) et al.
  ERC-1202 Working Group

# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 35min
---

# ERC-1202 Voting Standard 

@ EIP Summit / Devconnect 2025

Zainan Victor Zhou (@xinbenlv) et al.

ERC-1202 Working Group

---

## 1. ERC-1202 Voting Standard @ EIP Summit / Devconnect 2025

- ERC-1202 is a proposed **Ethereum Voting Standard** for onchain and hybrid governance
- Aims to provide **reusable, composable voting primitives** instead of ad-hoc governance contracts
- Designed for **DAOs, protocols, real-world organizations, and offchain-to-onchain workflows**
- Aligns with the broader **EIP ecosystem**: simple core, extensible hooks, and clear security model
- Today: share vision, gather feedback, and recruit early collaborators for the ERC-1202 initiative


---

## 2. What Is a Voting Standard?

- A **Voting Standard** defines *interfaces and behaviors* for creating, managing, and executing votes
- ERC-1202 focuses on **proposal lifecycle**, **ballot types**, and **result interpretation**
- Supports **multiple voting schemes** (e.g. 1-person-1-vote, token-weighted, quadratic, delegated)
- Enables **interoperable tooling**: aggregators, explorers, wallets, analytics, identity providers
- Goal: make governance **plug-and-play**, not bespoke engineering for every new community

---

## 3. Key Use Cases for ERC-1202

- **DAOs & Protocol Governance**  
  Standardized voting for parameter changes, treasury allocations, upgrades, and council elections

- **RWA, Corporates, and Foundations**  
  Tokenized cap tables, shareholder votes, board resolutions, and regulatory reporting hooks

- **Prediction Markets**  
  Standardized voting for prediction markets, prediction markets, and prediction markets

---

## 3. continued: Key Use Cases for ERC-1202 

- **Ecosystem Grants & Public Goods**  
  Transparent scoring, ranked-choice, or quadratic voting for funding decisions across many programs

- **Communities & Events**  
  Lightweight, verifiable polls for roadmaps, feature requests, and event-driven decision-making

- **Composability with Identity & Reputation**  
  Pluggable modules for KYC, Sybil resistance, and offchain attestations without changing core logic

---

## 4. Standardization Roadmap & Timeline

- **Q4 2025 – Draft Refinement**
  - Incorporate feedback from **EIP Summit** and **Devconnect Istanbul 2025** discussions  
  - Finalize scope of core interfaces vs. optional extensions

- **Q1 2026 – Reference Implementations**
  - Publish audited reference contracts and minimal example integrations
  - Align with major governance frameworks, wallets, analytics dashboards

- **Q2 2026 and Beyond – Adoption & Ecosystem Integration**
  - Encourage integration by DAOs, L2s, and infra projects
  - Collect real-world feedback, finalize security and upgrade recommendations

---

## 5. Stakeholders, Advisors & How to Join

- **Core Stakeholders**
  - DAO and protocol teams seeking safer, standardized governance
  - Infrastructure providers: wallets, explorers, analytics, identity / attestations
  - L2 and rollup ecosystems that need shared voting primitives

- **Advisors & Collaborators (Examples)**
  - EIP authors and editors with governance / standards experience  
  - Smart-contract security researchers and audit firms  
  - Legal / policy experts exploring onchain corporate & RWA governance

---

## 6. How to Join the Initiative

- Review and comment on the ERC-1202 draft on the **Ethereum EIPs repository**
- Pilot ERC-1202 in your DAO / product; share feedback and edge cases
- Join working sessions and discussion channels (dev calls, Telegram/Discord/ETH R&D forums)
- Contribute: reference implementations, audits, tooling, or educational content

## Stay in touch

- Official Site: https://erc1202.org
- ERC draft published at https://eips.ethereum.org/EIPS/eip-1202
- Follow us on social media for updates and discussions:
- Find github repo, X(twitter), discord, telegram at https://erc1202.org