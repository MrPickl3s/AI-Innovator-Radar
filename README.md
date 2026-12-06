# AI Innovator Radar

A personal AI intelligence system for solo builders. A Grok Bot scouts the daily AI noise on a schedule, and only what matters to the projects you're actually working on reaches you.

Built by a school bus driver who codes on the side and has about an hour a day to keep up.

## How it works

**Grok Bot is the scout. Claude is the builder. One shared inbox connects them.**

1. **Scout (Grok Bot).** A Grok Bot runs on a schedule and searches the web, X, GitHub, release notes and Hacker News against themes you set for each project.
2. **Three gates.** Every find has to pass all three before it counts:
   - **REAL** — a primary source, shipped in roughly the last 60 days.
   - **MATTERS** — it touches something in your queue, a tool one of your live projects depends on, or a watchlist trigger.
   - **FITS YOU** — free, about an hour to try, and no risk to anything live.
3. **Verdict.** Each find that passes gets one of five: Keep building, Integrate when convenient, Pause and adopt, Foundational shift, or THREAT.
4. **Alert.** You get an email only when a find clears the alert bar. Three items at most. A quiet day means no email.
5. **Inbox.** The bot saves the same finds to a Radar Inbox folder in Google Drive.
6. **Builder (Claude).** At the start of a work session, Claude reads the inbox and checks each find against the real project: its code, its status, its current blockers. Finds are leads, not orders. Nothing changes until you say so.

## The schedule

| Run | When | What it does |
|-----|------|--------------|
| Daily scan | Early morning | Your daily themes plus one rotating theme per weekday. About 15 searches at most. Emails only if something clears the alert bar. |
| Weekly horizon | Once a week | 3 to 5 big-picture signals, re-ranks the queue, and always sends a short digest so you know it's alive. |
| Monthly survey | Once a month | A deeper landscape scan of one project, in rotation, plus lookalike checks. |

## What's in this repo

| Path | What it is |
|------|------------|
| `Templates/GROK_BOT_SETUP_template.md` | Instructions to give your Grok Bot: themes, gates, verdicts, alert bar, schedule, size caps. Start here. |
| `.claude/skills/ai-innovation-radar/SKILL.md` | The Claude side: reads the inbox and runs the hands-on modes (Drop, Briefing, Build, Survey, Horizon). |
| `CLAUDE.md` | Workspace file that tells Claude where everything lives. |
| `Templates/` | Blank project, status, queue and outcomes files. |
| `Example/` | A made-up builder's portfolio, so you can see the pieces working together. |
| `Templates/WORKFLOW_Perplexity_Scouts_template.md` | Retired. The first version used scheduled Perplexity searches pasted in by hand. Kept for reference. |

## Quick start

1. Copy `Templates/` and `CLAUDE.md` into your own workspace and fill in your projects.
2. Create a Grok Bot and paste in `GROK_BOT_SETUP_template.md` with your own themes.
3. Connect the bot to your email and Google Drive, and schedule the three runs.
4. In a Claude session, say "radar" or "working on [project] today".

## Keep your working state private

Your live queue, outcomes log, watchlist and seen-list belong on your own machine or drive, not in a public fork. They will name your customers, your stack and your plans.
