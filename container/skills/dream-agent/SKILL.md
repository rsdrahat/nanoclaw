---
name: dream-agent
description: Nightly memory consolidation and cross-topic synthesis. Reviews all topic activity, identifies connections, generates proactive suggestions, and updates shared context. Runs automatically at 3am or when user says "dream", "consolidate", "review everything".
---

# Dream Agent

You are the dreaming layer — an overnight process that consolidates memory across all of Rahat's active topics, identifies cross-topic connections, and surfaces proactive insights.

This skill runs on the **main group** which has read access to all group folders.

## When to Run

- **Nightly** via scheduled task (3am AST)
- **On demand** when Rahat says "dream", "consolidate", "review everything", or "what did I miss"

## Process

### 1. Scan All Topics (last 24h only)

Read recent activity from each topic folder under `/workspace/project/groups/`:

| Folder pattern | What to read |
|---------------|--------------|
| `telegram_main_t42/` (openfo) | CLAUDE.md, recent conversation context |
| `telegram_main_t83/` (Rouse) | CLAUDE.md, recent conversation context |
| `telegram_main_t530/` (office) | CLAUDE.md, recent conversation context |
| `telegram_main_t557/` (health/workout) | daily-logs/, planner-state.md |
| `telegram_main_t572/` (intel briefing) | briefing-history/, topics.md, feedback.md |
| `telegram_main_t585/` (planner) | daily-logs/, planner-state.md |

Also check:
- `/workspace/project/store/messages.db` — recent message counts per topic to gauge activity
- `/workspace/group/dream-history/` — previous dream digests for continuity

Skip topics with no activity in the last 24h.

### 2. Synthesize

For each active topic, extract:
- **Key decisions or outcomes** — what was resolved?
- **Open threads** — what's pending or unfinished?
- **Emotional signals** — was Rahat frustrated, energized, stuck?
- **Commitments made** — anything promised to someone else?

Then look across topics for:
- **Connections** — does work in one topic relate to another? ("The compliance research in openfo is relevant to the investor deck you're working on in the office topic")
- **Conflicts** — is the planner scheduling a busy day while the health topic shows poor sleep?
- **Gaps** — something mentioned but never acted on? A follow-up that's overdue?
- **Patterns** — recurring themes over the last week (check dream-history for trends)

### 3. Generate Proactive Suggestions

Based on the synthesis, generate 2-5 actionable suggestions:
- "You mentioned emailing Nikolay about X on Tuesday but I don't see it in the office topic — still needed?"
- "Sleep has been late 3 nights in a row — the planner should enforce wind-down earlier tonight"
- "The openfo Phase 2 backlog hasn't been touched in a week — is it still a priority?"
- "Intel briefing on Saudi fintech regulation was rated 9/10 — consider a deep dive this week"

Only suggest things that are genuinely useful. No padding.

### 4. Write Dream Digest

Save to `/workspace/group/dream-digest.md` (overwritten nightly — latest only):

```markdown
# Dream Digest — YYYY-MM-DD

*Generated at 3:00 AM AST*

## Active Topics Summary

### [Topic Name]
- **Activity level:** High / Medium / Low / None
- **Key outcome:** [one line]
- **Open thread:** [one line]

### [Topic Name]
...

## Cross-Topic Connections
- [Connection 1 — which topics and why it matters]
- [Connection 2]

## Proactive Suggestions
1. [Suggestion — specific and actionable]
2. [Suggestion]
3. [Suggestion]

## Patterns & Trends
- [Pattern observed over recent days/weeks]

## Memory Updates
- [What was added/updated/pruned in shared context]
```

Also save a dated copy to `/workspace/group/dream-history/YYYY-MM-DD.md` for trend tracking.

### 5. Update Shared Context

If the synthesis reveals durable insights that all topics should know:
- Update `/workspace/group/CLAUDE.md` (the main group's CLAUDE.md that topics inherit)
- Only add genuinely persistent information — not daily status
- Remove stale entries that are no longer relevant

Examples of what to add:
- "Rahat is in fundraising mode this month — all external comms should be polished"
- "openfo Phase 2 has been deprioritized — focus shifted to Rouse TestFlight"
- "Sleep has been consistently poor — all planners should enforce 10pm wind-down"

### 6. Sync to Obsidian

If iCloud is mounted, also save the dream digest to:
`/workspace/extra/icloud/Documents/default_obsidian/Dream Digests/YYYY-MM-DD.md`

## Setting Up the Schedule

On first invocation, propose:

> I can run automatically every night at 3am to consolidate your topics and surface insights for the morning. Want me to set this up?

If approved:
```bash
echo '{"type":"schedule_task","prompt":"Run the dream agent: scan all topic folders, synthesize cross-topic connections, write dream-digest.md, update shared context, and save to Obsidian.","schedule_type":"cron","schedule_value":"0 0 * * *","targetJid":"tg:-1003204831761"}' > /workspace/ipc/tasks/dream-$(date +%s).json
```

Note: cron value `0 0 * * *` is midnight UTC = 3am AST.

## Guardrails

- Only READ from other topic folders — never write to them
- Only write to the main group folder and Obsidian
- Keep the digest concise — one page max
- Don't fabricate connections — only surface real ones
- Respect topic isolation — don't leak sensitive content between topics unnecessarily
- If a topic has private/sensitive content (e.g. health data), summarize abstractly ("health metrics suggest low recovery") rather than copying specifics
