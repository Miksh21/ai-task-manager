# n8n Data Tables — Schema

The workflow writes to three n8n data tables for audit + cost tracking. They store every signal touched, every task created/updated, and every calendar block booked.

---

## Why three tables?

- `signal_log` — one row per signal the workflow sees (before AI). Includes noise / skip reasons, AI model used, cost estimate. Use it to answer *"how much did the workflow cost me this month?"* and *"what % of inbound is noise?"*.
- `task_log` — one row per Jira CRUD the workflow performs. Use it for *"how many tasks did AI surface vs dedupe?"* and *"what's the confidence distribution?"*.
- `calendar_log` — one row per calendar block. Use it for *"what got auto-scheduled"* and debugging conflicts.

All three columns are stored as **string** because n8n data tables coerce aggressively — numbers written as strings round-trip cleanly, numbers written as numbers sometimes don't.

---

## Table 1 — `signal_log`

| Column | Type | Example |
|---|---|---|
| `timestamp` | string (ISO 8601) | `2026-04-17T09:15:22.411Z` |
| `source_channel` | string | `Email`, `Teams`, `Voicenote`, `Jira` |
| `sender` | string | `alice@example.com` |
| `subject` | string | `Re: forecast update` |
| `tier_processed` | string | `Tier1`, `Tier2-AI`, `Relevance` |
| `decision` | string | `NOISE`, `SKIP`, `PROCESSED` |
| `noise_reason` | string | `auto_reply`, `out_of_office`, `newsletter`, `not_company_relevant`, … |
| `ai_model_used` | string | `none`, `gpt-4o-mini` |
| `processing_time_ms` | string | `0`, `1200` |
| `estimated_cost_usd` | string | `0`, `0.002` |
| `has_attachment` | string | `true`, `false` |
| `jira_key` | string | `OPS-1234` (blank if not applicable) |

---

## Table 2 — `task_log`

| Column | Type | Example |
|---|---|---|
| `timestamp` | string (ISO 8601) | `2026-04-17T09:15:22.411Z` |
| `jira_key` | string | `OPS-1234` |
| `action` | string | `created`, `updated` |
| `summary` | string | `Update quarterly forecast` |
| `effort_tier` | string | `1`–`5` |
| `eta_hours` | string | `0.5`, `2`, `4` |
| `urgency` | string | `Normal`, `High`, `Urgent` |
| `category` | string | `Processes`, `Reporting`, `Discipline`, `Non-RevOps` |
| `ai_confidence` | string | `High`, `Medium`, `Low` |
| `matched_existing` | string | `true`, `false` |
| `source_channel` | string | `Email`, `Teams`, `Jira`, `Voicenote`, `Confluence` |
| `requester` | string | `bob@example.com` |
| `ai_model_used` | string | `gpt-4o-mini` |

---

## Table 3 — `calendar_log`

| Column | Type | Example |
|---|---|---|
| `timestamp` | string (ISO 8601) | `2026-04-17T09:15:22.411Z` |
| `jira_key` | string | `OPS-1234` |
| `event_id` | string | (MS Graph event id) |
| `action` | string | `created`, `rescheduled`, `deleted` |
| `original_slot` | string | `2026-04-18T09:00:00.000Z - 2026-04-18T10:00:00.000Z` |
| `new_slot` | string | (blank on `created`, populated on `rescheduled`) |
| `conflict_source` | string | (blank if no conflict) |
| `block_number` | string | `1` (for block 1 of N on multi-block tasks) |
| `effort_tier` | string | `1`–`5` |

---

## Creating the tables in n8n

**Important**: as of n8n 1.68+, data tables are managed via the **Data Tables** UI, not the public REST API. The `POST /api/v1/data-tables` endpoint exists but requires specific internal permissions. Creating via UI is faster and reliable.

Steps:

1. In n8n → left sidebar → **Data Tables** → **+ New table**
2. Name it exactly: `signal_log` (or `task_log`, `calendar_log`)
3. Add columns one by one using the schema above. Column type: **String** for everything except `timestamp` which you can leave as **String** too (the workflow already writes ISO 8601 strings).
4. Save

Repeat for all three tables.

---

## Finding the table ID

After creating each table, open it and look at the URL:

```
https://your-n8n.example.com/data-tables/abc123XYZ456/edit
                                         └──────┬─────┘
                                              table ID
```

Capture all three:

| Placeholder | Table |
|---|---|
| `{{SIGNAL_LOG_TABLE_ID}}` | `signal_log` |
| `{{TASK_LOG_TABLE_ID}}` | `task_log` |
| `{{CALENDAR_LOG_TABLE_ID}}` | `calendar_log` |

These go into the find-and-replace step of SETUP.md.

---

## Sanity check

After the workflow runs for the first time, you should see:

- A row in `signal_log` for every signal (noise or otherwise)
- A row in `task_log` for every Jira create/update
- A row in `calendar_log` for every calendar block

If `signal_log` is populating but `task_log` isn't, your Jira create is failing — check the HTTP node execution and the custom-field mapping. If `task_log` is populating but `calendar_log` isn't, check the MS Graph calendar credential.
