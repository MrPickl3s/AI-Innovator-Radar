# AI Innovation Radar

A personal AI innovation filtering system for developers who are actively shipping projects.

The AI landscape changes daily. Most of it doesn't matter to your specific work. This system sits between your research pipeline and your actual projects — evaluating every finding, connecting it to what you're building, and telling you what to do about it.

---

## What It Does

You feed it findings (from Perplexity, ChatGPT, articles, newsletters — whatever you use). It evaluates each one against your active projects using a consistent decision framework and produces one of four verdicts. Everything else gets filtered out.

This is not a tool directory. It's a judgment system.

---

## The Four Verdicts

Every finding gets exactly one:

| Verdict | Meaning |
|---|---|
| **Keep building** | Real value, but switching cost > payoff right now |
| **Integrate when convenient** | Low friction — fold in at next natural pause |
| **Pause and adopt** | Materially changes your timeline or capability |
| **Foundational shift** | Changes your entire approach — rare, justify fully |

---

## The Five Modes

Trigger each mode with natural language when you load the skill into your LLM:

| Mode | Trigger | What It Does |
|---|---|---|
| **Drop** | Paste a batch of findings | Evaluates each one against all your projects |
| **Survey** | `survey [project]` | Landscape scan before a new build phase |
| **Briefing** | `briefing on [project]` | Deep intelligence review for one project |
| **Build** | `working on [project] today` | Focus mode — surfaces only what helps right now |
| **Horizon** | `horizon update` | Macro AI trends across your whole portfolio |

---

## How to Set It Up

**1. Fork this repo**

**2. Replace the example project files with your own**

Each project gets two files in its folder:
- `PROJECT_[Name].md` — what you're building, your stack, current blockers, next steps
- `STATUS_[Name].md` — current state + a running journal of what happened each session

Use the templates in `/templates` as your starting point.

**3. Load the skill into your LLM**

Copy the contents of `skill/SKILL.md` into:
- Claude: a Claude Project's custom instructions
- ChatGPT: a custom GPT system prompt
- Gemini: a Gem's instructions
- Any other LLM: the system prompt

**4. Set up your research pipeline**

The Radar works with any input. See `/research-setup` for example configurations. The simplest approach: manually paste articles or findings and use Drop mode to evaluate them.

**5. Run your first session**

Paste a batch of AI findings and type "drop" — the Radar evaluates each one against your projects and tells you what to do.

---

## What's in This Repo

```
skill/SKILL.md              — The core system prompt (load this into your LLM)
templates/                  — Blank project, status, survey, and outcomes templates
examples/                   — Three example projects showing what good setup looks like
research-setup/             — How to configure Perplexity, ChatGPT, or manual scanning
OUTCOMES_TEMPLATE.md        — Master log for tracking what was evaluated and decided
HORIZON_TEMPLATE.md         — Running log for macro trend entries
```

---

## The Core Rule

Never recommend something just because it's new. Only adopt what moves a project forward.

---

## Contributing

If you use this and improve the methodology — better evaluation criteria, better output formats, a smarter way to handle specific modes — open a PR or start a Discussion. The system gets better when people share what actually worked.

---

Built by [@MrPickl3s](https://github.com/MrPickl3s)
