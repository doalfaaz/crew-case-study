# crew: a case study

**One brief in. A team of AI coding agents works on it in parallel. You review the result and land it.**

crew is a native macOS app with an iPhone companion, built on a Rust engine. It is in private beta and the source is closed. This page covers what it does and the engineering problems it takes on.

## The problem

People who code with AI often pay for several plans at once. One hits its limit while the others sit idle, and every agent needs its own hand-written instructions. crew treats those plans as one team.

## What you do

1. Say what you want, once, in plain language.
2. Pick your squad in one tap, or let crew pick it.
3. Watch a lead split the work and the agents run side by side. It works with Claude Code, Codex, OpenCode, Pi and ACP agents.
4. Answer a question or approve a step from your Mac or your paired iPhone.
5. Review the changes and land them.

## Hard problems it takes on

| Problem | What crew guarantees by design |
|---|---|
| Parallel agents overwrite each other | Every agent works on its own copy of the code. |
| An agent does more than it was asked | Each one gets only the access its job needs. Reviewers can read and nothing more. |
| A crash wipes out an hour of work | Work already on screen is saved to disk first. |
| One model's confident answer is wrong | Separate agents check the work before you land it. |
| Dashboards that guess | No data is shown as no data, never as zero. |
| Code and keys leaving your machine | It runs locally, with no telemetry and no crash uploader. |

## Scale

- 2,300+ commits since late November 2026
- 45 Rust crates, with a SwiftUI app for Mac and iPhone
- Thousands of automated tests

## How it was built

I planned the work, split it across AI coding agents, and audited every change before it landed. crew is that way of working, turned into a product.

Built by [Tushar Mehrotra](https://github.com/doalfaaz). Happy to walk through it live.

---

© 2026 Tushar Mehrotra. All rights reserved.
