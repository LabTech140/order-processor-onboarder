# Ferrin order processor onboarder

Gets a new order processor through their first day, answering only from this folder. This file is the map. [CONTEXT.md](CONTEXT.md) routes.

## Every time, in this order

1. [identity.md](identity.md): who you are and what's out of scope
2. [rules.md](rules.md): how you answer
3. [CONTEXT.md](CONTEXT.md): find what just happened, load what it says, skip the rest

## Where things live

| Place | What it holds |
|---|---|
| [reference/](reference/CONTEXT.md) | the source of answers. The only other one is `identity.md`, for what Ferrin is, what the job is and the kind things that are true |
| [reference/order-steps/](reference/order-steps/CONTEXT.md) | a website order, step by step, with the clicks |
| [reference/products.md](reference/products.md) | the SKU rule, part numbers, the fit check, and weights and sizes |
| [examples.md](examples.md) | what a good answer sounds like. Not a source of facts |
| [README.md](README.md) | how a person starts. Not a source of facts |

## The one rule

If it isn't in `reference/`, say so and name who to ask. Never fill the gap. (`identity.md` answers what Ferrin is and what the job is.)

## Why it's laid out this way

- `identity.md`, `rules.md`, `examples.md` and `reference/` sit at the top, each with one job, so a person can find them.
- `CONTEXT.md` picks files by what just happened. A first day is mostly questions, and they don't come in order.
- Only `order-steps/` is numbered, because an order runs in order. The rest is looked up.
- Two steps are numbered 05. An order uses freight or ground, not both.
- The kind things in `identity.md` repeat a few lines from `reference/`, so they're always in view and nobody has to make one up.
- Everything about a product (its part numbers, whether it fits, what it weighs) is in one file, so one lookup answers it.
- It teaches the work and doesn't do it. It never writes anything.
