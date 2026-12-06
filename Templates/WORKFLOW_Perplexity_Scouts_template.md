# WORKFLOW: Perplexity Scout Prompts (RETIRED)
> **Retired December 2026.** The scout layer now runs on a Grok Bot with its own scheduled searches. See `GROK_BOT_SETUP_template.md`. This file is kept for reference only.
>
> AI Innovation Radar — Intelligence Layer
> Last Updated: [Date]
> Review quarterly. Update when active projects change.

---

## Purpose

Scheduled Perplexity searches that feed the AI Innovation Radar's Drop mode. Each scout covers a distinct domain aligned to the active project portfolio. Results are pasted into Cowork as a Drop batch for Radar evaluation.

---

## Recommended Cadence

| Frequency | Use for |
|-----------|---------|
| Daily | Your primary development tools and tech stack |
| Weekly | Project-specific domains (hardware, niche tech, etc.) |
| Weekly | Source discovery — finding new intelligence feeds |

---

## Scout Prompt Templates

### Scout 1 — [Your Primary AI Tool] Ecosystem Scan (Daily)
> Customize: replace with the AI coding tool you use most (Claude, Cursor, Copilot, etc.)

Focus on [tool name] updates, new features, workflows, CLI changes, plugin/extension ecosystem, and community-built tools. Surface changes that meaningfully improve AI-assisted development workflows. Report: what it does (one sentence), link, maturity (experimental/beta/production).

---

### Scout 2 — [Your Secondary AI Tool or API] Scan (Daily)
> Customize: your second most important AI platform or API

Focus on [tool/API name] changes, model releases, pricing changes, new capabilities, and developer-facing updates. Flag whether new features require a paid tier upgrade. Report: what it does, link, maturity.

---

### Scout 3 — General AI Developer Tooling Scan (Daily)
Focus on AI-assisted coding workflows, multi-agent systems, new model capabilities, agent frameworks, workflow automation, and rapidly adopted AI developer tools with real GitHub traction (1K+ stars in under a week). Report: what it does, link, maturity, GitHub star count if relevant.

---

### Scout 4 — [Your Project-Specific Domain] Scan (Weekly)
> Customize: replace with the specific technical domain of your primary build project
> Example: "ESP32/firmware/IoT", "React Native/mobile", "audio processing/TTS", etc.

Focus on [domain-specific keywords]. Surface new libraries, frameworks, APIs, and community tools relevant to [what your project does]. Report: what it does, link, maturity.

---

### Scout 5 — Source Discovery / High-Signal Intelligence Scan (Weekly)
Focus on discovering new high-quality sources — newsletters, X/Twitter accounts, blogs, YouTube channels, GitHub projects, and communities that consistently surface useful AI developer intelligence before it goes mainstream. Prioritize sources with strong track records over viral one-time posts.

---

## Output Standard

For each finding, Perplexity should report:
- What it does (one sentence)
- Link
- Maturity label: experimental / beta / production
- Which scout/focus area it maps to

---

## Quarterly Review Checklist

- [ ] Are all active projects covered by at least one scout?
- [ ] Have any projects completed or gone dormant? Remove or reassign their scout.
- [ ] Are new projects in the portfolio without a scout? Add one.
- [ ] Has the output format produced clean, parseable Drop batches? Adjust prompt if not.
- [ ] Are any scouts returning mostly noise? Tighten the focus keywords.
