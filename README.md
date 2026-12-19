# LemDots — by LemDev

**Your machine. Your files. Your call.**

LemDots is a local AI desk, built in Rust. It runs on a machine in your own office, wired to AI models that live on that same machine. Local only — nothing leaves your network, no cloud account, no subscription meter running while you work.

Published by **LemDev** — [LemDev.com](https://lemdev.com) · Contact: **desk@lemdev.com**

---

## What it is

- **One desk, a crew of one-job helpers.** Each helper holds a single job — fetching, sorting, drafting, checking — and every job ends **DONE** or **FAILED**, with the work saved where you can see it.
- **Engine doors, not lock-in.** LemDots talks to local model servers through swappable doors (LM Studio and other OpenAI-style local endpoints). The desk is code; the model is a door you can change.
- **A checking gate.** Work is graded before it reaches you, so a helper can't quietly make things up. Facts must trace back to their source.
- **One file per platform.** No Python installs, no version roulette for the people who use it. Updates are a replacement file; your data lives in its own folder and is never touched by an update.

## Scout — the web-research door (proven Dec 19, 2026)

Scout is LemDots' built-in research door: it fetches public web pages and documents through a local sidecar, saves clean Markdown with a hashed manifest, dedupes the haul, extracts facts into a fixed schema with a source quote on every fact, and runs the checker gate over the result.

Measured on a Mac Mini M5 Pro, cloud off, every request served locally (0 cloud credits):

- **Cloud-off guard, tested three ways:** a config set to "auto" — **REFUSED**. An environment set to "auto" — **REFUSED**. Off + off — the only case allowed to run.
- **Fetch:** 10 public pages, every one served locally, 98–1,108 ms each. Crawl: **10 pages in 0.51 s, 0 errors**. Map: **74 links**.
- **Documents:** a 41,735-byte research PDF converted to Markdown through the door, locally.
- **Dedupe:** a byte-identical duplicate hiding under two different domains was caught without being planted — plus all three planted duplicates (exact copy, tracking-parameter URL, same-words-different-dress).
- **Checker gate — the ship test:** a planted fake fact ("987654321 units sold") was **caught on both grounds**; a planted true fact passed. Best of all, the gate caught the real thing: the model invented 4 facts about an empty page, and **all 4 were rejected**. Final count: **37 of 42 facts passed**, and every remaining reject was genuine.
- **Live state words:** runs narrate themselves in plain states — *Request Sent → Page is loading… → All content is present → Clean & complete data* — 43 recorded events, 0 off-vocabulary.

## Honest status

LemDots is at **Stage 1 + Scout**: the shell, the engine doors, the Talk screen, and the Scout research door are built and bench-proven (core test suite green, linter clean, proven on two machines). What is **not** done yet, said plainly:

- A live on-screen GUI click-through of the newest Scout tab has not been performed yet — the UI is bench-built and code-inspected, not yet clicked through on a customer's chair.
- The near-duplicate "sounds-alike" band of the dedupe hook is unit-tested but not yet proven on live data (the stronger layers caught every live plant first).
- The page-watch flow is partial — state reporting is built; change-only re-checking is not claimed.

That honesty is the product. Every number above comes from a run record, not a brochure.

## Prices

| Piece | Price |
|---|---|
| **LemDots Core** (the full desk, incl. Scout) | **$49 one-time** |
| LemDots Mini Pack (light, single-machine) | $29 one-time |
| Code Packs — themed sets (Build · Review-Fix · Ship-Market · Proof) | $20 per set |
| Done-for-you setup (we install LemDots + your first pack on your machine) | $199 |
| Care plan (verified updates, roster care, health checks) — always optional, never required | $29/mo |

No subscription is ever required to use what you bought. Updates ship as replacement files.

## This repo is the free taste

This repository is the store window: what LemDots is, how it proved itself, and how the pieces fit. This repo is the free taste only. The full LemDots Core package ($49.00 one-time) sells on Gumroad, and the link will be added here when the listing is live.

Questions, setup, or the care plan: **desk@lemdev.com** · More from the publisher: [LemDev.com](https://lemdev.com)

© LemDev. See [LICENSE](LICENSE).
