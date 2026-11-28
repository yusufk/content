<!--
title: Democratizing AI Ownership: What If Ordinary People Hosted the Models?
date: 2026-11-28
-->

# Democratizing AI Ownership: What If Ordinary People Hosted the Models?

Right now, almost all frontier AI sits inside a handful of massive corporate datacenters. Even when open-weights models are released to the public, running a 70B–400B parameter model still requires tens or hundreds of thousands of dollars in enterprise GPUs—so in practice, everyone ends up renting AI back through the same centralized APIs.

Meanwhile, millions of gaming PCs, workstations, and Apple Silicon Macs sit idle for 16–20 hours a day.

**`dapp-ai`** is my research paper and working prototype exploring a simple question: **what if ordinary people could co-host pieces of a giant AI model on hardware they already own, and earn tokens for doing useful work?**

---

## The Core Idea in Plain English

Think of it as combining three proven internet breakthroughs:

1. **Break the AI into small slices ("shards"):** A Large Language Model is just a stack of sequential layers (say, 80 layers). Instead of one supercomputer holding all 80 layers, 8 ordinary people hold 10 layers each (~5 GB per machine). When you ask a question, your prompt flows through Node 1 → Node 2 → … → Node 8 like an assembly line, and an answer comes out the other side.
2. **Pin the slices on IPFS:** Every slice of the model gets a cryptographic fingerprint (an IPFS Content Identifier). Nobody can secretly tamper with the weights without changing the fingerprint.
3. **Reward hosts with Ethereum tokens for *Useful Work*:** Instead of Bitcoin miners burning electricity on arbitrary hashing puzzles, participants earn tokens (`SHARD`) by actually serving AI tokens. Developers pay through a normal, drop-in OpenAI-compatible API, and smart contracts automatically settle micropayments to the home computers that did the work.

---

## The Hard Problems We Had to Solve

Splitting an AI across home internet connections sounds easy until you hit real physics and game theory:

- **What if someone cheats to get free tokens?** A lazy host might skip half their layers or return garbage to save electricity. In `dapp-ai`, random verifiers spot-check hops using **Residual-Delta Proof-of-Inference**—measuring the *actual change* a node computed ($\Delta = Y - X$) so big pretrained residual streams can't hide skipped layers. Cheaters get their staked collateral slashed on-chain, and honest verifiers earn a whistleblower bounty.
- **What if someone turns off their PC mid-sentence?** The coordinator keeps a tiny rolling buffer of boundary activations so if Node 2 drops at word 30, a backup Node 2b rebuilds its memory in milliseconds and finishes the sentence seamlessly.
- **What about blockchain gas fees?** You can't pay an Ethereum transaction fee for every generated word. We use **Probabilistic Micropayments** (cryptographic lottery tickets backed by a single user escrow vault): 99.9% of tickets stay off-chain, and only winning tickets settle on Layer-2.
- **Can home GPUs actually beat cloud pricing?** On a single request at a time, no—residential electricity loses to H100 datacenters. With **continuous multi-session batching** (serving 16–24 users at once), home electricity drops to ~\$0.16 per million tokens, beating cloud APIs because the homeowner already paid for their GPU.

---

## What Is Already Built & Working

This isn't just a slide deck—the repository includes a runnable end-to-end prototype:

- **Real Pretrained GPT-2 across 3 independent nodes** with real IPFS CIDv1 shards and **3.99× INT8 wire compression** (~13 tok/s on CPU).
- **Live crash failover** (17.9 ms KV-cache recovery) and **Proof-of-Inference fraud slashing**.
- **Ethereum L2 Solidity Smart Contracts** (`ShardToken`, `ModelRegistry`, `StakingCourt`, `TicketBroker`).
- **A live Web Chat UI, PeerLLM-style Network Explorer, and drop-in OpenAI `/v1/chat/completions` API** wired to a local Hardhat blockchain.

## Dive Deeper

- **Project Page:** [yusuf.kaka.co.za/dapp-ai/](https://yusuf.kaka.co.za/dapp-ai/)
- **Full Technical Whitepaper (v0.2):** [Read the Whitepaper](/#/articles/dapp-ai-whitepaper)
- **Source Code & Quick Start:** [github.com/yusufk/dapp-ai](https://github.com/yusufk/dapp-ai)
