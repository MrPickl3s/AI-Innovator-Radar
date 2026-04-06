# PROJECT: PromptCast
> Last Updated: April 2026
> Status: Live — post-launch iteration

---

## What It Is

PromptCast is a web app that generates structured show notes, chapter markers, and social clips from podcast audio files. Users upload an MP3 or paste a transcript, select their output format, and get publication-ready content in under 60 seconds. Built for independent podcasters who produce consistently but hate the post-production writing grind.

---

## Why I'm Building It

Independent podcasters ship 1–4 episodes per week but the show notes, timestamps, and social content take 1–2 hours per episode manually. AI can do a better job faster. The market is fragmented — most tools are either too generic (ChatGPT prompting) or too expensive (enterprise podcast platforms). There's a clear gap for a focused, affordable tool that does one thing well.

---

## Current Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite |
| Backend | Node.js / Express |
| Database | Neon Postgres |
| AI/ML | Anthropic API (Haiku for summaries, Sonnet for premium) |
| Audio | OpenAI Whisper (transcription) |
| Hosting | Vercel (frontend) + Railway (backend) |

---

## GitHub Repo

```
https://github.com/jellis-builds/promptcast.git
```

---

## Key Decisions Made

- Haiku for standard tier (cost-effective at scale), Sonnet for premium tier
- Whisper over Deepgram — better accuracy on indie podcast audio quality
- No audio storage — process and discard, privacy by design
- Free tier: 3 episodes/month. Pro: $9/month unlimited.

---

## Open Questions

- Should the Pro tier include a WordPress/Substack publish integration?
- Is there a B2B angle (podcast networks, agencies)?
- How does Whisper v3 compare to current Whisper on accuracy/cost?

---

## Moat / Differentiation

Focused on output quality for indie podcasters specifically — not a generic summarizer. Output templates are tuned to podcast conventions (chapter markers, guest intros, call-to-action placement). Competitors are either too broad or too expensive.

---

## Known Competitors

| Name | What they do | Threat level | Notes |
|------|-------------|--------------|-------|
| Descript | Full podcast editor + AI | Medium | Much more expensive, overkill for notes-only |
| Castmagic | AI show notes + repurposing | High | Direct competitor — watch pricing and features |
| ChatGPT | Manual prompting | Low | No workflow, requires user effort |

---

## Phase Plan

### Phase 1 — Core product (DONE)
Upload → transcribe → generate show notes. Live and functional.

### Phase 2 — Quality + integrations
Whisper v3 evaluation, WordPress/Substack publish integration, social clip generator.

### Phase 3 — B2B / agency tier
Multi-seat, white-label output, volume pricing.
