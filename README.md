# Emperor M.K

I spend most of my time building agent infrastructure: mainly **Ceraa**, my self-hosted AI agent harness, along with the pieces underneath it like **ocellus** and **faze**.

Building AI products has taught me that getting something to work once is the easy part. Getting it to work consistently (handling failures, keeping context from blowing up, and helping agents recover when things go wrong) is where the real engineering actually starts. Most of what I enjoy lives in those details: squeezing binaries under tight size caps without dropping features, cutting memory in half under load, and migrating live state without forcing users to re-pair or start over.

## Languages

![Language mix across 36 repositories](langs.svg)

## Projects

- [rime](https://github.com/EmperorMK/rime) - Built my own systems programming language end to end: a zero-dependency C++20 compiler with a direct native x86-64 backend, a C99 fallback that doubles as a parity oracle, and 44/44 integration programs verified native-clean. Benchmarks land within ~1.5x of gcc-compiled C.

- [ocellus](https://github.com/EmperorMK/ocellus) - I got tired of agents burning tokens and choking on file uploads with existing browser tools, so I rewrote my Go Chromium CLI into pure Rust (zero external crates) for fast, deterministic control over CDP.
- [faze](https://github.com/EmperorMK/Faze) - I needed a crash-safe embedded storage engine under Ceraa without dragging extra runtime overhead around. I rewrote the Go version into 100% Rust in under 24 hours, cutting iteration memory roughly in half and speeding up key iteration by ~35% on a 5M-key workload.
- [kern](https://github.com/EmperorMK/kern) - Wanted my own lightweight, self-hosted git forge running on Cloudflare instead of relying on heavy setups or someone else's platform for everything.
- [anomis](https://github.com/EmperorMK/anomis) - I pulled Ceraa's 12 security and recon tools out into a standalone CLI so the main agent binary stays lean and decoupled. Ceraa can shell out to it as an opt-in addon, or anyone can run it straight from a terminal.
- [p2psync](https://github.com/EmperorMK/p2psync) - Built a headless peer-to-peer file sync engine in Go because I just wanted machines to sync folders directly over encrypted connections, with no cloud, no dashboard, and no middleman.

### Other things I've built

- [memrie](https://github.com/EmperorMK/memrie) - Rewrote `memrie-cli` in Rust so any agent harness gets tiered memory in one static binary with zero `node_modules`.
- [Velo](https://github.com/EmperorMK/Velo) - Wanted a persistent 24/7 AI agent runner I could spin up with one command on a cheap VPS or laptop without vendor lock-in.
- [ShipFast](https://github.com/EmperorMK/ShipFast) - Built to stop rewriting the same SaaS plumbing (auth, database schemas, Stripe, API routes) and go straight from a prompt to a deployable codebase.
- [qie-remit](https://github.com/EmperorMK/qie-remit) - Made a Telegram invoicing bot on QIE Blockchain after thinking about how rough PayPal fees and random account freezes are for freelancers trying to get paid across borders.
- [weft](https://github.com/EmperorMK/weft) - Put together an async Rust execution engine (Tokio, Axum, SQLite queue) to keep concurrent agent tasks steady under real load.
- [raft](https://github.com/EmperorMK/raft) - Implemented Raft consensus from scratch in Python with a failure-injection simulator just to prove to myself I understood leader election and log repair down to the state machine.
- [reflex](https://github.com/EmperorMK/reflex) - Built a code-health tool that finds the weakest part of a repo and runs remediation playbooks automatically instead of letting tech debt quietly pile up.

If you want to follow what I'm breaking or shipping next, find me on [X](https://x.com/EmperorMK_01).
