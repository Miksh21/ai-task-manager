# Manual Setup Guide

This is the manual path. If you'd rather hand it off to Claude Code Opus, use [CLAUDE-CODE-SETUP-PROMPT.md](CLAUDE-CODE-SETUP-PROMPT.md) instead.

---

## Prerequisites checklist

- [ ] Self-hosted n8n reachable at a stable URL (HTTPS recommended for OAuth callbacks)
- [ ] Microsoft 365 tenant admin access (or someone who can grant admin consent on the app you're about to register)
- [ ] Jira Cloud admin on the target project
- [ ] An OpenAI API key with `gpt-4o-mini` access
- [ ] Terminal with `curl` and `jq`

Have these ready to copy-paste — you'll need them all:

- Your n8n public URL (`https://n8n.example.com` — no trailing slash)
- Your Jira Cloud domain (`yourcompany.atlassian.net`)
- Your Jira email + API token ([create one here](https://id.atlassian.com/manage-profile/security/api-tokens))
- Your OpenAI key (`sk-...`)
- Your Azure tenant ID (GUID)
- Your Microsoft work email

---

## Step 1 — Register the Azure AD app

Follow [AZURE-APP-SETUP.md](AZURE-APP-SETUP.md). At the end you'll have:

- `AZURE_TENANT_ID`
- `AZURE_CLIENT_ID`
- `AZURE_CLIENT_SECRET`
- Admin consent granted for the delegated scopes

---

## Step 2 — Create a Jira API token

1. Go to <https://id.atlassian.com/manage-profile/security/api-tokens>
2. Click **Create API token**, label it "n8n AI Task Manager"
3. Copy the value — you'll use the email + token as basic auth in n8n

---

## Step 3 — Create the Jira custom fields

Follow [jira-setup.md](jira-setup.md). At the end you'll have 7 new custom fields on the OPS project and you'll have captured:

- Numeric IDs for each `customfield_XXXXX`
- Numeric IDs for each select option (effort tiers, urgency levels, etc.)
- Your Jira project numeric ID (not the key — the ID)
- Your "Task" issuetype numeric ID
- Your own Atlassian account ID (for the default assignee)

---

## Step 4 — Create the n8n data tables

Follow [data-tables-schema.md](data-tables-schema.md). You'll end up with three tables:

- `signal_log` — every signal the workflow touched
- `task_log` — every task created or updated in Jira
- `calendar_log` — every calendar block booked

Capture the **table IDs** from the URL bar (the string after `/data-tables/` in each table's URL).

---

## Step 5 — Create the n8n credentials

In n8n → **Credentials** → **New**:

1. **Microsoft OAuth2 API** (type: `microsoftExcelOAuth2Api`)
   - Grant type: Authorization Code
   - Client ID / Secret: from Azure
   - Scopes: `Mail.Read Calendars.ReadWrite Files.ReadWrite Chat.ReadWrite ChatMessage.Read User.Read offline_access openid`
   - **Auth URL**: `https://login.microsoftonline.com/AZURE_TENANT_ID/oauth2/v2.0/authorize` (replace tenant!)
   - **Access Token URL**: `https://login.microsoftonline.com/AZURE_TENANT_ID/oauth2/v2.0/token`
   - Click **Connect my account**, sign in, grant permissions
2. **Jira Software Cloud API**
   - Domain: `https://yourcompany.atlassian.net`
   - Email + API token from Step 2
3. **OpenAI API**
   - Paste the key
4. **n8n API** (used by the workflow's HTTP calls to its own data tables)
   - Go to n8n → Settings → API → create a personal API key
   - Save it as an n8n API credential

---

## Step 6 — Import `workflow.json`

1. In n8n → **Workflows** → **Import from File**
2. Select `workflow.json` from this repo
3. Save (don't activate yet)

---

## Step 7 — Replace placeholders

Open the workflow's JSON view (or edit nodes directly). Do a find-and-replace for **every** placeholder in this list. The full list is at the bottom of this file.

The fastest path: before importing, do the find-and-replace on the raw `workflow.json` in your editor, then import the replaced file.

---

## Step 8 — Wire credentials to nodes

Click each node, pick the matching credential from the dropdown:

- All Microsoft Graph HTTP nodes → your MS OAuth credential
- All Jira HTTP + Jira resource nodes → your Jira Cloud credential
- Both `GPT-4o-mini` nodes → your OpenAI credential
- All data-table HTTP nodes → your n8n API credential

---

## Step 9 — Test with a voicenote

1. Temporarily activate the workflow
2. Find the **Voicenote Webhook** node and copy its public URL
3. POST a test payload:

   ```bash
   curl -X POST https://your-n8n.example.com/webhook/voicenote \
     -H "Content-Type: application/json" \
     -d '{"meeting_title":"Test","transcript":"Remember to update the quarterly forecast by Friday","participants":["you@example.com"],"duration":45}'
   ```
4. Check the workflow execution. Expected: relevance check passes, AI analyses, a new Jira ticket is created, a calendar block is scheduled for the next available morning.

---

## Step 10 — Activate

If Step 9 worked, flip the activation switch on the workflow. Check executions hourly for the first day.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `AADSTS50194: Application is not configured as a multi-tenant application` during OAuth | You used `/common/` in the auth/token URL | Replace `/common/` with `/AZURE_TENANT_ID/` in both URLs |
| `ErrorAccessDenied` from MS Graph | Required scope not granted or admin consent missing | Re-check AZURE-APP-SETUP.md scope list, click **Grant admin consent** in Azure |
| `401 Unauthorized` from Jira | API token invalid, revoked, or email mismatch | Regenerate token; verify email is the exact one tied to the Atlassian account |
| Data-table HTTP call returns `404 not found` | Wrong table ID in URL, or you used `/data-stores/` instead of `/data-tables/` | Grab the ID from the table's URL bar; confirm path is `/api/v1/data-tables/{ID}/rows` |
| IF node errors with `Could not find property option` | `fallbackOutput: none` on the IF when one branch has no items | Set the IF's fallbackOutput to `extra` (or `false`/`true` as appropriate) |
| `Route Decision` Switch always hits the default output | Case mismatch — AI returned `CREATE` but Switch expects `create` | The workflow already lowercases (`.toString().toLowerCase()`) — verify you didn't lose that in a copy-paste |
| Calendar blocks land outside work hours | Your timezone is not what you think | Double-check `{{TIMEZONE}}` replacement and the `WORK_START` / `WORK_END` constants in `Find Free Slots for Task` |
| Every email becomes a task even when you already replied | Conversation Grouper couldn't detect your reply | Verify `{{USER_EMAIL}}` and `{{USER_EMAIL_ALIAS}}` are set correctly inside the Grouper code |
| Jira OPS Trigger node red / disabled | Expected — see README "Known limitations" | Leave disabled; Jira email notifications still reach the pipeline |

---

## Find-and-replace checklist

Before importing, replace every placeholder below in `workflow.json`. The count in parentheses tells you how many times it appears.

### Jira

- `{{JIRA_DOMAIN}}` (5) — e.g. `yourcompany.atlassian.net`
- `{{JIRA_PROJECT_ID}}` (1) — numeric, e.g. `10477`
- `{{JIRA_ISSUETYPE_ID}}` (1) — numeric, e.g. `10001`
- `{{ASSIGNEE_ACCOUNT_ID}}` (1) — your Atlassian `accountId`

### Jira custom field IDs

- `{{CUSTOMFIELD_EFFORT_TIER}}` (3)
- `{{CUSTOMFIELD_ETA_HOURS}}` (1)
- `{{CUSTOMFIELD_SOURCE_CHANNEL}}` (1)
- `{{CUSTOMFIELD_URGENCY}}` (4)
- `{{CUSTOMFIELD_AI_CONFIDENCE}}` (1)
- `{{CUSTOMFIELD_LAST_AI_UPDATE}}` (2)
- `{{CUSTOMFIELD_CATEGORY}}` (3)

### Jira option IDs (select lists)

- `{{OPT_EFFORT_TIER_1}}` (1), `{{OPT_EFFORT_TIER_2}}` (1), `{{OPT_EFFORT_TIER_3}}` (2), `{{OPT_EFFORT_TIER_4}}` (1), `{{OPT_EFFORT_TIER_5}}` (1)
- `{{OPT_URGENCY_NORMAL}}` (4), `{{OPT_URGENCY_HIGH}}` (2), `{{OPT_URGENCY_URGENT}}` (2)
- `{{OPT_CONFIDENCE_HIGH}}` (2), `{{OPT_CONFIDENCE_MEDIUM}}` (4), `{{OPT_CONFIDENCE_LOW}}` (2)
- `{{OPT_CATEGORY_PROCESSES}}` (2), `{{OPT_CATEGORY_REPORTING}}` (1), `{{OPT_CATEGORY_DISCIPLINE}}` (1), `{{OPT_CATEGORY_NON_REVOPS}}` (1)
- `{{OPT_SOURCE_TEAMS}}` (1), `{{OPT_SOURCE_EMAIL}}` (2), `{{OPT_SOURCE_CONFLUENCE}}` (1), `{{OPT_SOURCE_JIRA}}` (1), `{{OPT_SOURCE_VOICENOTE}}` (1)

### n8n data tables

- `{{SIGNAL_LOG_TABLE_ID}}` (3)
- `{{TASK_LOG_TABLE_ID}}` (2)
- `{{CALENDAR_LOG_TABLE_ID}}` (1)

### Microsoft / identity

- `{{MS_USER_ID}}` (1) — your Microsoft Graph user ID (GUID). Get it: `GET https://graph.microsoft.com/v1.0/me` → `id` field
- `{{USER_EMAIL}}` (7) — your primary work email
- `{{USER_EMAIL_ALIAS}}` (1) — any alias; set to same as `{{USER_EMAIL}}` if none
- `{{USER_HANDLE}}` (2) — the local part before `@`, lowercase (e.g. `jane.doe`)
- `{{USER_NAME}}` (1) — display name (e.g. `Jane Doe`)
- `{{COMPANY_DOMAIN}}` (2) — your primary domain (e.g. `example.com`)

### Locale / context

- `{{TIMEZONE}}` (2) — IANA TZ (e.g. `Europe/Berlin`, `America/New_York`)
- `{{TODAY_DATE}}` (1) — leave as `{{TODAY_DATE}}` OR hardcode today's date; the AI tolerates either
- `{{COMPANY_NAME}}` (3) — e.g. `Acme Corp`
- `{{COMPANY_CONTEXT}}` (2) — one sentence describing what the company does (e.g. `"Acme = B2B SaaS selling X to Y"`)
- `{{TEAM_MEMBERS}}` (2) — comma-separated first names of key teammates
- `{{KEY_CLIENTS}}` (3) — comma-separated top client / account names

**Total**: 46 unique placeholders, ~90 occurrences.

After replacing, re-import the workflow. Activate.
