# Conversation-to-Plan

Turn raw product or strategy conversations into executable planning documents.

## Simple Explanation

Drop in a transcript or notes from a planning conversation. Get back a structured plan with:

- High-level summary
- Prioritized workstreams (ranked by importance and leverage)
- Day-by-day (or phase) agenda with concrete outputs and a hard deadline
- Key quotes from the original conversation mapped to each section
- Ready-to-use prompts for Grokbot, Hermes, or other agents

One skill for Hermes. One prompt pack for Grokbot. Works for GTM, product launches, feature planning, or any multi-week execution plan.

## How to Use

### With Hermes Agent
1. Install or load the skill from `hermes/`.
2. Say: “Create a plan from this transcript by [date]” and paste the conversation.

### With Grokbot
Use the prompts in `grokbot/prompts.md` to generate each section, then assemble.

### Manually
Follow the steps in `PROCESS.md` and start from `templates/plan-template.md`.

## Contents

- `PROCESS.md` — step-by-step generalized method
- `hermes/` — Hermes agent skill definition
- `grokbot/` — Grokbot prompt tooling and routines
- `templates/` — blank plan template
- `examples/` — worked example (1-bit audio GTM)
- `LICENSE` — MIT

## Example

The original process that created this toolkit was a long planning conversation about a 1-bit audio format. It became a prioritized 15-day GTM plan with quotes, landing-page prompts, beta scaffolding prompts, and outreach sequences. See `examples/1bit-audio-gtm.md`.

---

MIT licensed. Built to make planning conversations immediately executable.
