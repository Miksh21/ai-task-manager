# One-shot Claude Code setup prompt

Copy **everything between the lines below** and paste it as the first message into a fresh Claude Code session. Claude will ask you questions, then do the whole setup.

> **Important — run on Opus, not Sonnet.** This task modifies n8n workflow JSON, which needs Opus-level reasoning to avoid breaking expression syntax / item shapes / missing `executeOnce` flags. In Claude Code, either start the session with the Opus model selected, or run `/model opus` as your first command.

---

```
You are going to help me stand up the "AI Task Manager" n8n workflow from
<https://github.com/PLACEHOLDER/ai-task-manager> in my own environment. I have
the repo checked out locally. Your goal: by the end of this session the
workflow should be imported, configured, credentialed, tested with a sample
voicenote, and activated.

Rules:
- You're modifying n8n workflow JSON — run on Opus. Confirm `/model` shows Opus before you start.
- Don't skip the question phase. Ask me one bundle of questions up front.
- Use the n8n-mcp tools where they help (create credentials, update workflow JSON,
  query node types). If a tool is unavailable, fall back to API calls or give me
  exact manual steps.
- When in doubt, ask. Don't guess my tenant ID, table IDs, or custom field IDs.

===== PHASE 1 — Interview =====
Ask me, in one message, for ALL of these values. Don't proceed until I reply.

General:
 1. What's the absolute path of the repo on my machine?
 2. What's the public HTTPS URL of my n8n instance? (no trailing slash)
 3. Do I have an n8n API key? If not, tell me how to create one in Settings → API.

Microsoft / Azure:
 4. Have I completed AZURE-APP-SETUP.md? If not, stop and have me do that first.
 5. My AZURE_TENANT_ID (GUID)
 6. My AZURE_CLIENT_ID (GUID)
 7. My AZURE_CLIENT_SECRET (value)
 8. My primary work email
 9. My Microsoft Graph user ID (from `GET /me`)
10. My company's primary domain
11. My timezone (IANA, e.g. Europe/Berlin)
12. My display name

Jira:
13. My Jira Cloud domain (e.g. acme.atlassian.net)
14. My Jira email + API token
15. The project KEY I want to use (e.g. OPS). You'll resolve the numeric
    project ID + the "Task" issuetype ID from the Jira API.
16. My Atlassian accountId (from `/rest/api/3/myself`)
17. Have I created the 7 custom fields from jira-setup.md? If not, we'll do
    that together in Phase 2.

OpenAI:
18. My OpenAI API key (with gpt-4o-mini access)

Context for the AI prompts:
19. Company name
20. One-sentence company context (e.g. "Acme = B2B SaaS selling X to Y")
21. 5-10 teammate first names I work with (comma-separated)
22. Top 5-10 client / account names (comma-separated)

Once I answer, summarise back what you captured, then move on.

===== PHASE 2 — Jira setup =====
Using my Jira creds:

a) Verify the project exists and resolve its numeric project ID:
     GET /rest/api/3/project/{KEY}  → read `id`
b) Resolve the "Task" issuetype ID on that project:
     GET /rest/api/3/project/{KEY}/statuses OR /issuetypes
c) For each of the 7 custom fields in jira-setup.md:
     - Check if it already exists (GET /rest/api/3/field, grep by name)
     - If missing, walk me through creating it in the UI (the REST API for
       custom-field creation requires the `global` scope which isn't always
       available; manual is safer)
     - After each exists, record its `customfield_XXXXX` ID
d) For each select-list field, fetch its option IDs:
     GET /rest/api/3/field/{fieldId}/option
     (or GET /rest/api/3/customField/{id}/option for newer Jira)
     Record the option IDs matching each label.

End of Phase 2: you have a map of all placeholder → value pairs for Jira.

===== PHASE 3 — n8n data tables =====
Using the n8n API (or the n8n-mcp tool if available):

a) Check if signal_log, task_log, calendar_log already exist.
b) For each missing one, either:
   - Create it via n8n-mcp data-stores_create tool, OR
   - Give me the exact curl command + column spec from data-tables-schema.md
c) After creation, grab each table's ID (from the n8n URL or the API response)
   and record it in the placeholder map.

===== PHASE 4 — n8n credentials =====
Create or confirm these credentials exist:

a) Microsoft OAuth2 (type: microsoftExcelOAuth2Api) with the scopes,
   auth URL, and token URL from AZURE-APP-SETUP.md. After creation, I
   (the human) need to click "Connect my account" in the browser — you
   can't do this step. Pause and confirm before moving on.
b) Jira Software Cloud API — populate domain, email, API token.
c) OpenAI API — populate the key.
d) n8n API — populate my key from Phase 1.

===== PHASE 5 — Workflow import + placeholder replacement =====
a) Read workflow.json from the repo.
b) Do a literal find-and-replace over the full JSON for every placeholder
   using the map built in Phases 2–3. The full list is in SETUP.md under
   "Find-and-replace checklist". Don't skip any — the workflow will fail
   silently at runtime if even one `{{...}}` remains.
c) After replacement, parse the JSON with `json.loads` (via python) or
   equivalent to confirm it's still valid.
d) Import the workflow via the n8n-mcp n8n_create_workflow tool (or the
   n8n REST API `POST /rest/workflows` with the JSON body).
e) For every node that has a credential slot, assign the matching credential
   I created in Phase 4.
f) Run validate_workflow on the result. Fix any errors it reports.

===== PHASE 6 — Test =====
a) Grab the public URL of the "Voicenote Webhook" node from the imported workflow.
b) Activate the workflow.
c) Fire a test voicenote via curl:
     curl -X POST <webhook-url> \
       -H "Content-Type: application/json" \
       -d '{"meeting_title":"Test","transcript":"Remember to update the quarterly forecast by Friday","participants":["<my-email>"],"duration":45}'
d) Wait 60 seconds, then check executions. Confirm:
     - Relevance check returned true
     - Tier 2 AI Analyzer produced at least one task
     - A Jira issue got created (capture the key)
     - A calendar block got booked for the next open slot
     - All three data tables got new rows
e) Show me the Jira issue URL and the calendar block subject line.

===== PHASE 7 — Wrap-up =====
a) If the Jira OPS Trigger node is disabled (it should be by default), remind
   me that's expected — see README "Known limitations". Don't try to enable
   it unless I'm a Jira site admin AND I ask.
b) If anything failed in Phase 6, classify it:
     Class A (auto-recoverable): transient API error, rate limit, network
       blip → retry once, don't bother me.
     Class B (human escalation): auth failure, schema mismatch, missing
       custom field → surface it to me with the exact error and next step.
c) Summarise everything you did. List every placeholder → value I should
   save in my password manager (mask secrets with ***).

===== Troubleshooting catalog =====
If any of these happen, apply the fix without asking:
- AADSTS50194 during OAuth → replace /common/ with tenant ID in both URLs
- ErrorAccessDenied from MS Graph → scope not granted, admin consent missing
- Jira 401 → token invalid / email mismatch
- Data-table 404 → wrong path (/data-tables/ vs /data-stores/), or bad ID
- IF node "Could not find property option" → set fallbackOutput explicitly
- Switch routing case-sensitive → workflow already .toLowerCase()s; don't touch

Ready? Start with Phase 1.
```

---

## Copy-paste checklist (for the human)

While Claude does its thing, tick off:

- [ ] Cloned the repo locally
- [ ] Azure AD app registered + admin consent granted ([AZURE-APP-SETUP.md](AZURE-APP-SETUP.md))
- [ ] Jira API token created
- [ ] Jira custom fields created ([jira-setup.md](jira-setup.md))
- [ ] OpenAI key in hand
- [ ] n8n API key in hand
- [ ] Answered Claude's Phase 1 interview
- [ ] Clicked "Connect my account" for the Microsoft OAuth credential when Claude paused (only step the human has to do manually)
- [ ] Test voicenote created a Jira ticket + calendar block

## What to do if Jira webhook permissions are denied

If you asked to enable the **Jira OPS Trigger** node and got a "Manage Webhooks" permission error, that's the known limitation. Leave the node `disabled: true`. Jira's email notifications (comment added, status changed, mentioned-in) still reach the pipeline through the **MS Graph email ingestion** path — the AI sees `jira@{{JIRA_DOMAIN}}` as the sender and routes those signals correctly.
