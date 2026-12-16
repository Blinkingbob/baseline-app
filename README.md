# Baseline — coaching schedule & earnings tracker

A single-file HTML app a tennis pro uses to track lessons, rates, and earnings across multiple clubs. Built entirely with Claude. **All data in this copy is sample/demo data.**

## How it works
- `SEED` holds the base lesson rows; `ADDS` is an append-only migration log (each entry can `remove` old row ids and add new `rows`). The app replays SEED + ADDS on load, so history is never edited in place — corrections are reissued under a new id.
- Each row carries its own billing model (`flat`, `per`-person, or `none`) and pay model (`pct` split, `flat`, `hourly`, per-head), so different clubs' rate structures coexist.
- Open `index.html` in any browser — no build, no server, no dependencies.

## The feature we want to discuss
The coach works at two clubs with separate booking systems (Playbypoint at club A, Whoosh at club B). Goal: when a lesson gets booked at one club, automatically block that time slot at the other club so he can't be double-booked. Today this is done by manually cross-checking both systems.

Questions:
1. Both systems are third-party SaaS without public APIs for pros — what's the realistic integration path (calendar export, email-parsing, headless browser, something else)?
2. Where should the sync logic live, given the app is a single static HTML file today?
