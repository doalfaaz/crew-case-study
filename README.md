# crew: a case study

crew is a native macOS app, with an iPhone companion, that runs a team of AI coding agents in parallel across the AI accounts you already pay for. The source is private while it's in beta. This page explains what it does and how it's built.

## The problem

People who code with AI often pay for several plans at once: Claude, Codex, OpenCode and more. One plan hits its usage wall while the others sit idle, and every agent needs its own hand-written instructions. crew treats those plans as one team.

## How it works

1. You describe the work once, in plain language.
2. You pick a squad in one tap, by coding tool or by model, or let Auto choose. Ask for four mates and four start.
3. A lead agent splits the work and writes a brief for each "mate". Strong models take the crucial pieces, fast or free ones take bounded slices, and pieces that share a file run in separate waves.
4. Each mate works in its own git worktree, on whichever account has the most room left.
5. Read-only auditor mates check the work and scoped fixer mates repair it.
6. You review each diff, and crew lands the merged result.

## Architecture

```text
SwiftUI app (macOS) / iPhone companion (TLS, paired devices)
        |  Unix socket, length-prefixed frames, JSON Schema protocol
        v
hydrad: Rust daemon (45 crates)
  scheduler, roles, capacity and quota tracking, landing
        |                         |
        v                         v
crew-shim (one per agent)     SQLite event journal (WAL)
  Claude Code, Codex,         + SHA-256 content-addressed blobs
  OpenCode, Pi, ACP agents
```

## Design decisions

- **One writer, an append-only journal.** Every event goes to a SQLite journal in batched transactions, so the app can rebuild its state after a crash or restart.
- **Output survives crashes.** Each agent's output is synced to disk before it's acknowledged, so a crash or power cut loses nothing the app already showed.
- **Least privilege.** Every change needs a capability token scoped to a role, a run and a task. Auditors can only read.
- **Isolation.** Each run gets its own sandboxed home and its own git worktree, so agents can't step on each other.
- **Local only.** No telemetry and no crash uploader. The iPhone link is off by default, stays on your local network and pairs with single-use device tokens. A paired phone can approve or deny a request.
- **What you see is what runs.** The crew shown on screen is the crew that is sent.
- **Honest numbers.** A local, append-only ledger scores each route on your own work. A route with no graded evidence shows "no data", never zero, and a model is only marked free when its price is checked.

## Scale

- 2,300+ commits since late November 2026
- Rust and Swift in roughly equal measure
- Thousands of automated tests, with release gates that fail the build on version drift

## How it was built

I planned the work, split it across AI coding agents, and audited every change before it landed. crew is that workflow turned into a product.

Built by [Tushar Mehrotra](https://github.com/doalfaaz).
