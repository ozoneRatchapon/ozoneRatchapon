<div align="center">

# Ozone — Rust product builder 🦀

I build products in Rust end to end, for live events and communities, and I rewrite slow or costly systems in Rust.<br>
Bangkok, Thailand · Solana Thailand community organizer · TH / EN

**[Hire me on Fastwork](https://fastwork.com/user/dwbbwv)**

</div>

## What you can hire me for

| Service | What you get | Proof |
|---|---|---|
| **Event & community systems** | Registration, deposits, check-in, and timers that work at a real event | [BeThere](https://github.com/solana-thailand/BeThere): 90 of 94 people who paid a deposit showed up (RTM #1–#6) |
| **Rewrite It In Rust (RIIR)** | A smaller, faster, cheaper backend for your existing system | [ontime-rs](https://github.com/ozoneRatchapon/ontime-rs): a ~20,000-line TypeScript backend ported to a ~4,100-line Rust core that runs on Cloudflare's free tier (0 baht) |
| **Rust products, end to end** | Backend, web frontend (WASM), deploy, and CI | [BeThere](https://bethere.solana-thailand.workers.dev/) · [ktv-rs](https://ktv-rs.solana-thailand.workers.dev/) |

## Case studies

### BeThere: free events with a refundable deposit
- **Problem:** free meetups had many no-shows, so food and seats went to waste.
- **Built:** you pay a deposit to hold a seat and get it all back when you check in. Payments in THB, plus a USDC escrow on Solana devnet and attendance badges on mainnet. Rust end to end on Cloudflare Workers.
- **Result:** across 6 real events (RTM #1–#6), **90 of 94** people who paid a deposit came.
- [Live](https://bethere.solana-thailand.workers.dev/) · [Code](https://github.com/solana-thailand/BeThere)

### ontime-rs: Rewrite It In Rust
- **Problem:** the backend of [Ontime](https://github.com/cpvalente/ontime), an open-source event timer, is about 20,000 lines of Node and needs a server running all the time.
- **Built:** a Rust core of about 4,100 lines. The same code runs as a Cloudflare Worker with a Durable Object, a native `axum` server, and browser WASM.
- **Result:** hosting costs **0 baht** on the free tier, and the browser and server compute the same timer value with no drift.
- [Code](https://github.com/ozoneRatchapon/ontime-rs) · credit: Ontime by Carlos Valente and contributors (GPLv3)

### ktv-rs: a web karaoke player in Rust
- 100% Rust with Dioxus 0.7 (WASM), Thai music feeds, intro skipping, and Auto-DJ.
- [Live](https://ktv-rs.solana-thailand.workers.dev/) · [Code](https://github.com/ozoneRatchapon/ktv-rs)

## Teaching & community
- Rust and Solana workshops (Solana Foundation workshops, Rust workshop)
- [Solana Thailand Genesis](https://github.com/solana-thailand/genesis): a University Tour for new builders
- [solana-learn](https://github.com/ozoneRatchapon/solana-learn): a Thai-language Solana resource catalogue, with links checked by CI
- Turbine Builder Cohort 2025 ([Q2_25_Builder](https://github.com/ozoneRatchapon/Q2_25_Builder_ozoneRatchapon))

## Stack
Rust · Cloudflare Workers / D1 / R2 / Durable Objects · Dioxus (WASM) · axum · Solana / Anchor · TypeScript
