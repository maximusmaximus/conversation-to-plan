# Conversation-to-Plan Process

## Goal
Turn an unstructured planning conversation into a prioritized, time-bound execution document with supporting agent tooling.

## Steps

1. **Ingest**
   - Collect the full transcript, notes, or chat export.
   - Note any hard deadline, product name, or constraints.

2. **Extract Core Elements**
   - Product / idea in one sentence.
   - Problems it solves.
   - Key user segments or audiences.
   - Existing plans, platforms, or blockers.
   - Success signals.

3. **Prioritize Workstreams**
   - Rank by importance and leverage (highest first).
   - Typical top items: core readiness, distribution hooks, entry points/landing pages, feedback loops, agent tooling, outreach, monetization proof.

4. **Build the Agenda**
   - Create a day-by-day or phase-by-phase timeline ending on the deadline.
   - Each period has concrete outputs (not vague goals).
   - Group related work (e.g., “Days 6–7: core + PRs”).

5. **Map Key Quotes**
   - Select 1–2 high-signal quotes from the original conversation for each major agenda block.
   - Quotes keep the original intent visible during execution.

6. **Generate Agent Prompts**
   - Create ready-to-copy prompts for Grokbot, Hermes, or other agents to produce the actual assets (landing pages, emails, beta flows, skills, etc.).
   - Make prompts self-contained so they can be dropped into an agent immediately.

7. **Output the Document**
   - Clean Markdown plan.
   - Optional PDF.
   - Separate prompt library and skill files.

8. **Package for Reuse**
   - Save the result.
   - Optionally push to a repo or turn the prompts into a permanent Hermes skill / Grokbot routine.

## Output Checklist
- [ ] High-level summary
- [ ] Priority ranking
- [ ] Timed agenda with concrete outputs
- [ ] Key quotes per section
- [ ] Ready-to-use agent prompts
- [ ] Simple explanation of how to run it again
