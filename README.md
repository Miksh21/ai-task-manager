# AI Task Manager

An n8n workflow that turns everyday work signals — emails, Teams chats, voicenotes, and Jira events — into **deduplicated, classified, calendar-blocked Jira tickets**. Built for RevOps / ops teams who live in their inbox and want their backlog to self-organise.

Every five minutes it pulls new signals, filters noise with rules, asks GPT-4o-mini to classify and split multi-task messages, searches Jira for matching existing tickets, then either **creates** a new ticket (and books a calendar block for it) or **updates** the existing one. Three lightweight n8n data tables capture every decision for audit + cost tracking.

---

## Architecture

```
                    ┌───────────────────────────┐
                    │  Schedule (every 5 min)   │
                    │  + Work-hours gate (CET)  │
                    └─────────────┬─────────────┘
                                  │
               ┌──────────────────┼──────────────────┐
               ▼                  ▼                  ▼
        ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
        │ MS Graph:    │   │ MS Graph:    │   │  Webhook:    │
        │ Emails       │   │ Teams chats  │   │  Voicenote   │
        └──────┬───────┘   └──────┬───────┘   └──────┬───────┘
               └─────────┬────────┘                  │
                         ▼                           │
                 ┌───────────────┐                   │
                 │ Merge Signals │                   │
                 │ + Group conv. │                   │
                 └───────┬───────┘                   │
                         ▼                           ▼
                 ┌───────────────┐          ┌───────────────┐
                 │ Tier 1 noise  │          │ Relevance     │
                 │ filter (rules)│          │ check (AI)    │
                 └───────┬───────┘          └───────┬───────┘
                         └──────────┬───────────────┘
                                    ▼
                ┌──────────────────────────────────────┐
                │  Tier 2: AI Task Analyzer (GPT-4o)   │
                │  - Splits multi-task messages        │
                │  - Searches Jira OPS for duplicates  │
                │  - Outputs structured JSON tasks     │
                └──────────────┬───────────────────────┘
                               ▼
                     ┌─────────┴─────────┐
                     ▼         ▼         ▼
                 ┌──────┐  ┌──────┐  ┌──────┐
                 │CREATE│  │UPDATE│  │ SKIP │
                 └──┬───┘  └──┬───┘  └──┬───┘
                    ▼         ▼         ▼
             ┌────────────┐ ┌──────────┐ ┌─────────────┐
             │ Build ADF  │ │ Add Jira │ │ Log Skipped │
             │ + Create   │ │ comment  │ │   to table  │
             │ Jira issue │ │ + bump   │ └─────────────┘
             └──────┬─────┘ │ urgency  │
                    ▼       └────┬─────┘
            ┌──────────────┐     ▼
            │ Find free    │   Log to task_log
            │ calendar slot│
            │ (9–17 local) │
            └──────┬───────┘
                   ▼
            ┌──────────────┐
            │ Book block   │
            │ in Outlook   │
            │ + log        │
            └──────────────┘
                   │
  ┌────────────────┴────────────────┐
  ▼                                 ▼
signal_log (data table)   task_log, calendar_log
```

---

## Key features

- **Multi-source ingestion**: Outlook email (via MS Graph), Teams chats, voicenote webhook, optional Jira trigger
- **Conversation grouping**: emails and Teams messages in the same thread within 30 min become one signal
- **Two-tier filtering**: cheap rules catch auto-replies / OOO / newsletters, then AI classifies the rest
- **Multi-task splitting**: one email asking for two unrelated things becomes two tasks
- **Jira-based deduplication**: the AI searches OPS before every decision and prefers updating existing tickets over creating new ones
- **Automatic calendar blocking**: new tickets get an Outlook block inside working hours, respecting existing meetings with a 15-min buffer
- **Effort-tier-aware scheduling**: tier 1 (15 min) through tier 5 (3 h+ — split into hour-long blocks)
- **Full audit trail**: three data tables log every signal, task, and calendar action with cost estimates
- **Work-hours gate**: runs every 5 min during 9–17 local, every 4 h off-hours
- **Off-the-shelf AI**: uses `gpt-4o-mini` — cheap, fast, works out of the box

---

## Prerequisites

- **Self-hosted n8n** (cloud works too if you have external webhook access)
- **Microsoft 365** tenant admin access (to register an Azure AD app for Graph API)
- **Jira Cloud** with admin rights on the target project (to create 7 custom fields + read option IDs)
- **OpenAI API key** with access to `gpt-4o-mini`
- A terminal, basic YAML/JSON comfort, ~90 minutes for first-time setup

---

## Known limitations

- **Jira OPS Trigger is disabled by default.** The native `jiraTrigger` node requires the "Manage Webhooks" permission, which most enterprise Jira Cloud tenants reserve for site admins and refuse to grant to individual users. The workflow keeps this node in place but marked `disabled: true`. **Workaround**: Jira's built-in email notifications flow through the MS Graph email ingestion path naturally, so you still get Jira signals into the pipeline — just with ~5 min of extra latency. If you are a Jira admin you can enable the node and grant the permission.
- **`@mentions` in Jira descriptions start disabled.** The `SEED_CACHE` in the `Build ADF Body` node ships empty. Populate it with your teammates' Jira `accountId`s as you discover them (see the comment in that node for the curl command). Issues created before the cache is populated will have teammate names as plain text.
- **GPT-4o-mini is the only AI model**. Swap it in the two LM nodes if you prefer Anthropic / a local model / gpt-4o.
- **Working hours are hardcoded to 9–17 and a 5-day week.** Edit `Find Free Slots for Task` and `Check Work Hours (CET)` nodes if you need to change this.
- **Microsoft Graph delegated permissions only.** The workflow avoids admin-consent-heavy app permissions (like `ChannelMessage.Read.All`). It can read your inbox and DMs but not channel messages — by design.

---

## Install

Two paths:

- **Fastest — let Claude Code do it for you.** See [CLAUDE-CODE-SETUP-PROMPT.md](CLAUDE-CODE-SETUP-PROMPT.md). Paste the prompt into a fresh Claude Code session running on **Opus** and answer the questions it asks you.
- **Manual setup.** See [SETUP.md](SETUP.md). Expect about 90 minutes if you have all credentials ready.

Either way you'll need the companion guides:
- [AZURE-APP-SETUP.md](AZURE-APP-SETUP.md) — how to register the Azure AD app and which scopes to grant
- [jira-setup.md](jira-setup.md) — the 7 custom fields and their select options
- [data-tables-schema.md](data-tables-schema.md) — schemas for the three audit tables

---

## License

MIT. Use it, fork it, rip it apart.

---

## Credit

Original built by **Jan Mikeš** for Dateio Platform. Shared here so anyone running a modern stack (M365 + Jira Cloud + n8n + OpenAI) can drop it in and get the same "my inbox is my task queue" workflow without the glue work.
