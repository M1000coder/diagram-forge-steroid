# 🗺️ Diagram Forge Steroid

**Turn systems into diagrams people actually read.**

Built for teams explaining architecture and workflows: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Diagram board** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Diagram Forge Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Nodes per view: Total nodes = 48, Views = 4 → **12.00 nodes**
- Edges per node: Edges = 72, Nodes = 48 → **1.50 edges**
- Diagram width: Columns = 6, Column px = 190 → **1,140.00 px**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/diagram-forge-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Diagram board board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Nodes per view** (nodes)
- **Edges per node** (edges)
- **Diagram width** (px)
- **Diagram height** (px)
- **Label words total** (words)
- **Crossing reduction** (%)
- **Slide fit scale** (%)
- **Legend items** (items)
- **Flow steps timed** (minutes)
- **Export file estimate** (KB)
- **Readability score** (/100)
- **Review rounds** (rounds)

## Honest limits

- A clear diagram documents intent; verify it against the real system.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
