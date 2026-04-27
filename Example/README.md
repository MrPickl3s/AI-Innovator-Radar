# Example — AI Innovation Radar in the Wild

This folder contains a working example of the AI Innovation Radar running against a real project portfolio. It's here so you can see how the pieces connect before you customize your own.

## What you're looking at

The example follows a fictional builder named Jordan — a solo developer running a portfolio of four projects: a deployed AI web app (PromptCast), an ESP32 IoT hardware project (GardenNode), an early-stage API concept (RouteIQ), and the Radar itself. The projects are invented but the intelligence patterns are real — this is exactly how the system runs in practice.

## What to look at first

1. **CLAUDE.md** — how the ambient context is structured and what it contains
2. **SKILL.md** — the full operating system; read the five modes and the Disruption-to-Value test
3. **OUTCOMES.md** — a real Drop session log; notice how noise is filtered and verdicts are reasoned
4. **PRIORITY_QUEUE.md** — the ranked action list as it looks after ~2 weeks of active use
5. **Any STATUS_[Project].md** — how the hybrid current-state + journal format works in practice

## Key things to notice

- The Radar never recommends something just because it's new. Every verdict has a "why" tied to a specific project blocker or opportunity.
- Noise filtering is explicit — filtered items are listed with a brief reason, not silently dropped.
- The PRIORITY_QUEUE ranks by impact-to-effort ratio, not chronology. A 15-minute test beats a 60-minute research task if it unblocks something.
- The STATUS files have two layers: a "Relevant Innovations" section (maintained by the Radar automatically) and a Progress Journal (written when you actually work on the project). Both live in the same file.

## Using this as a reference

Fork the template files, not the example files. The example is read-only reference material — it reflects one person's specific projects and decisions. Your CLAUDE.md, project files, and scout prompts will look different based on what you're building.
