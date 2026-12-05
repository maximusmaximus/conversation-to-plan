# Grokbot Prompt Pack for Conversation-to-Plan

Use these prompts sequentially or independently.

## 1. High-Level Summary + Priorities
```
You are helping turn a planning conversation into an executable plan. From the transcript below, write a concise high-level summary (2-4 paragraphs) and a ranked list of workstreams by importance and leverage. Transcript: [PASTE TRANSCRIPT]
```

## 2. Timed Agenda
```
Given the summary and priorities above, create a day-by-day agenda ending on [DEADLINE]. Each day or block must have concrete outputs. Group related work. Transcript context: [SUMMARY]
```

## 3. Key Quotes Mapping
```
From the original transcript, select 1-2 high-signal quotes that best support each agenda block. Place them under the relevant day. Keep quotes short and exact.
```

## 4. Generate Asset Prompts
```
Create ready-to-copy prompts for an agent (Grokbot or Hermes) to produce the main deliverables in this plan (landing pages, beta flows, emails, skills, etc.). Make each prompt self-contained.
```

## 5. Daily Monitoring Routine (after plan exists)
```
Set up a daily routine that checks progress against the plan: new repos/stars, beta sign-ups, outreach replies, open issues. Summarize the top 5 signals each morning.
```
