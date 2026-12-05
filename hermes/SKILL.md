---
name: conversation-to-plan
description: Turn a raw product or strategy conversation transcript into a structured planning document with summary, prioritized workstreams, timed agenda, key quotes, and ready-to-use agent prompts.
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [Planning, GTM, Strategy, Transcript, Agent, Execution]
---

# Conversation to Plan

Converts unstructured planning conversations into executable documents.

## When to Use
When the user provides a transcript, notes, or conversation about a product, feature, strategy, or launch and wants a prioritized timeline, action plan, or GTM document by a specific date.

## Procedure
1. Ingest the full transcript or notes provided by the user.
2. Extract: core idea/product, problems it solves, key user segments, constraints, and existing plans.
3. Rank workstreams by importance and leverage (highest first).
4. Build a time-bound agenda (day-by-day or phased) with concrete outputs for each period, ending by the requested deadline.
5. Map 1-2 high-signal quotes from the original conversation to each major agenda block.
6. Generate ready-to-copy prompts for Grokbot, Hermes, or other agents to execute the plan items.
7. Output a clean Markdown plan (and optionally note PDF generation).
8. Offer to save the result or push to a repo.

## Quick Reference
- Input: transcript + optional deadline + product name
- Output: structured plan + prompt pack + simple explanation
