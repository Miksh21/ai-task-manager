# Jira Custom Fields Setup

The workflow writes to 7 custom fields on the target project. Create them in Jira UI, then capture their numeric IDs + the option IDs for every select list.

---

## 1. Create the fields

Go to **Jira settings → Issues → Custom fields → Create custom field**. Create each of the following with the exact label and type.

| Label | Type | Options |
|---|---|---|
| **Effort Tier** | Select List (single choice) | `1-Trivial`, `2-Light`, `3-Medium`, `4-Heavy`, `5-Project` |
| **ETA Hours** | Number Field | — |
| **Source Channel** | Select List (single choice) | `Teams`, `Email`, `Confluence`, `Jira`, `Voicenote` |
| **Source Link** | Text Field (single line) | — |
| **Urgency** | Select List (single choice) | `Normal`, `High`, `Urgent` |
| **AI Confidence** | Select List (single choice) | `High`, `Medium`, `Low` |
| **Last AI Update** | Date Time Picker | — |
| **Category** | Select List (single choice) | `Processes`, `Reporting`, `Discipline`, `Non-RevOps` |

Add each field to the **screen** used by your project's default Task issuetype so the workflow can write to them. If you skip this step, Jira silently drops the values at write time.

> **Adjust to taste.** The Category options reflect Dateio's RevOps-centric breakdown. Swap them to match your team's taxonomy (e.g. `Engineering`, `Ops`, `Marketing`, `Customer Success`). Just keep the list to 3–6 options — the AI prompt is calibrated for small cardinality.

---

## 2. Capture the numeric field IDs

Every custom field gets a numeric ID like `customfield_10xxx` or `customfield_11xxx`. Two ways to get them:

**Via the Jira UI**: on the custom field edit page, the URL looks like
`https://YOURCO.atlassian.net/secure/admin/EditCustomField!default.jspa?id=11779`
→ that's `customfield_11779`.

**Via the REST API**:

```bash
curl -s -u "you@example.com:YOUR_API_TOKEN" \
  "https://YOURCO.atlassian.net/rest/api/3/field" \
  | jq '.[] | select(.custom==true) | {id, name}'
```

Match each entry to your placeholders:

| Workflow placeholder | Field label |
|---|---|
| `{{CUSTOMFIELD_EFFORT_TIER}}` | Effort Tier |
| `{{CUSTOMFIELD_ETA_HOURS}}` | ETA Hours |
| `{{CUSTOMFIELD_SOURCE_CHANNEL}}` | Source Channel |
| `{{CUSTOMFIELD_URGENCY}}` | Urgency |
| `{{CUSTOMFIELD_AI_CONFIDENCE}}` | AI Confidence |
| `{{CUSTOMFIELD_LAST_AI_UPDATE}}` | Last AI Update |
| `{{CUSTOMFIELD_CATEGORY}}` | Category |

(Source Link is optional; the workflow doesn't write it — you can wire it up later to store the original email/Teams URL if you want.)

---

## 3. Capture the option IDs for each select list

For every select-list field, each option has its own numeric ID. Get them with:

```bash
# Replace FIELD_ID with the numeric portion (e.g. 11779)
curl -s -u "you@example.com:YOUR_API_TOKEN" \
  "https://YOURCO.atlassian.net/rest/api/3/customField/FIELD_ID/option" \
  | jq '.values[] | {id, value}'
```

(If that endpoint returns a 404 on your Jira edition, try:)

```bash
curl -s -u "you@example.com:YOUR_API_TOKEN" \
  "https://YOURCO.atlassian.net/rest/api/3/field/customfield_FIELD_ID/context" \
  | jq '.values[0].id' \
  # then:
curl -s -u "you@example.com:YOUR_API_TOKEN" \
  "https://YOURCO.atlassian.net/rest/api/3/field/customfield_FIELD_ID/context/CONTEXT_ID/option" \
  | jq '.values[] | {id, value}'
```

Map the returned option IDs to the workflow placeholders:

**Effort Tier** (`{{CUSTOMFIELD_EFFORT_TIER}}`):

| Option | Placeholder |
|---|---|
| `1-Trivial` | `{{OPT_EFFORT_TIER_1}}` |
| `2-Light` | `{{OPT_EFFORT_TIER_2}}` |
| `3-Medium` | `{{OPT_EFFORT_TIER_3}}` |
| `4-Heavy` | `{{OPT_EFFORT_TIER_4}}` |
| `5-Project` | `{{OPT_EFFORT_TIER_5}}` |

**Source Channel** (`{{CUSTOMFIELD_SOURCE_CHANNEL}}`):

| Option | Placeholder |
|---|---|
| `Teams` | `{{OPT_SOURCE_TEAMS}}` |
| `Email` | `{{OPT_SOURCE_EMAIL}}` |
| `Confluence` | `{{OPT_SOURCE_CONFLUENCE}}` |
| `Jira` | `{{OPT_SOURCE_JIRA}}` |
| `Voicenote` | `{{OPT_SOURCE_VOICENOTE}}` |

**Urgency** (`{{CUSTOMFIELD_URGENCY}}`):

| Option | Placeholder |
|---|---|
| `Normal` | `{{OPT_URGENCY_NORMAL}}` |
| `High` | `{{OPT_URGENCY_HIGH}}` |
| `Urgent` | `{{OPT_URGENCY_URGENT}}` |

**AI Confidence** (`{{CUSTOMFIELD_AI_CONFIDENCE}}`):

| Option | Placeholder |
|---|---|
| `High` | `{{OPT_CONFIDENCE_HIGH}}` |
| `Medium` | `{{OPT_CONFIDENCE_MEDIUM}}` |
| `Low` | `{{OPT_CONFIDENCE_LOW}}` |

**Category** (`{{CUSTOMFIELD_CATEGORY}}`):

| Option | Placeholder |
|---|---|
| `Processes` | `{{OPT_CATEGORY_PROCESSES}}` |
| `Reporting` | `{{OPT_CATEGORY_REPORTING}}` |
| `Discipline` | `{{OPT_CATEGORY_DISCIPLINE}}` |
| `Non-RevOps` | `{{OPT_CATEGORY_NON_REVOPS}}` |

---

## 4. Project / issuetype / assignee IDs

Also capture:

**Project numeric ID** (`{{JIRA_PROJECT_ID}}`):

```bash
curl -s -u "you@example.com:YOUR_API_TOKEN" \
  "https://YOURCO.atlassian.net/rest/api/3/project/OPS" | jq -r .id
```

**"Task" issuetype ID** (`{{JIRA_ISSUETYPE_ID}}`):

```bash
curl -s -u "you@example.com:YOUR_API_TOKEN" \
  "https://YOURCO.atlassian.net/rest/api/3/issuetype/project?projectId={{JIRA_PROJECT_ID}}" \
  | jq '.[] | select(.name=="Task") | .id'
```

**Your Atlassian accountId** (`{{ASSIGNEE_ACCOUNT_ID}}`):

```bash
curl -s -u "you@example.com:YOUR_API_TOKEN" \
  "https://YOURCO.atlassian.net/rest/api/3/myself" | jq -r .accountId
```

---

## Common gotchas

- **Field not writable**: if the workflow creates a ticket but your custom fields are blank, the field isn't on the create screen. Fix via **Project settings → Issue types → Task → Configure fields**.
- **"field cannot be set"** error when updating: the field isn't on the edit screen either.
- **Option ID vs value**: the workflow sends `{id: "11281"}`, not the label. Double-check you grabbed option IDs, not labels.
- **Context-scoped options**: newer Jira Cloud instances tie options to a "context". Make sure you're reading options from the context assigned to your project.
