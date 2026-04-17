# Azure AD App Registration

Microsoft Graph doesn't let n8n read your email / Teams / calendar without an Azure AD app registered in your tenant. This guide takes you from zero to a working OAuth credential.

**Total time**: 15–20 minutes. Requires tenant admin consent on the scopes at the bottom.

---

## 1. Register the app

1. Sign in to <https://portal.azure.com>
2. Search for **Azure Active Directory** (or **Microsoft Entra ID**) → **App registrations** → **+ New registration**

   [screenshot: Azure Portal, App registrations blade, "+ New registration" button highlighted]

3. Fill in:
   - **Name**: `n8n AI Task Manager`
   - **Supported account types**: **Accounts in this organizational directory only (Single tenant)** — do NOT pick multi-tenant
   - **Redirect URI**:
     - Platform: **Web**
     - URL: `https://{{N8N_DOMAIN}}/rest/oauth2-credential/callback` (replace `{{N8N_DOMAIN}}` with your actual n8n hostname, no trailing slash; the path is literal)
4. Click **Register**

On the app overview page, copy:
- **Application (client) ID** → this is your `AZURE_CLIENT_ID`
- **Directory (tenant) ID** → this is your `AZURE_TENANT_ID`

   [screenshot: App overview page with client ID and tenant ID boxed]

---

## 2. Create a client secret

1. In the app → **Certificates & secrets** → **+ New client secret**
2. Description: `n8n`, Expires: 24 months (or your security policy)
3. **Copy the value immediately** — Azure hides it after you leave the page. This is your `AZURE_CLIENT_SECRET`

   [screenshot: Certificates & secrets page, new secret row with "Value" column highlighted]

---

## 3. Grant API permissions

In the app → **API permissions** → **+ Add a permission** → **Microsoft Graph** → **Delegated permissions**, then add each of the following:

**Required (all delegated):**

| Permission | Why |
|---|---|
| `Mail.Read` | Read your Outlook inbox |
| `Calendars.ReadWrite` | Create calendar blocks for new tasks |
| `Files.ReadWrite` | Read attachments (optional — leave out if you don't need attachment handling) |
| `Chat.ReadWrite` | List your Teams chats |
| `ChatMessage.Read` | Read Teams chat message content |
| `User.Read` | Resolve your own Graph user ID |
| `offline_access` | Keep the OAuth refresh-token alive |
| `openid` | Required by the v2 OAuth flow |

**Avoid these (admin-only, rarely granted in enterprise):**

- `Mail.ReadWrite` — not needed; we only read
- `ChannelMessage.ReadWrite` / `ChannelMessage.Read.All` — app-only, requires admin consent per channel
- `Chat.Create` — we don't create chats
- `Files.ReadWrite.All` — too broad; stick to `Files.ReadWrite`

   [screenshot: API permissions page with all delegated scopes listed and "Admin consent required" column visible]

---

## 4. Grant admin consent

Most of these scopes require admin consent even though they're delegated. In the **API permissions** page:

1. Click **Grant admin consent for {your tenant}**
2. Confirm in the popup
3. The **Status** column on every permission should switch to a green checkmark

   [screenshot: API permissions page after consent granted, all rows green]

If you're not an admin: ask your IT/IAM team to grant consent. Point them at this page — all scopes are delegated, not app-level.

---

## 5. Build the OAuth URLs

The workflow uses the **v2.0 tenant-scoped** endpoints. **Do not use `/common/`** — single-tenant apps will fail with `AADSTS50194` on `/common/`.

Using your `AZURE_TENANT_ID` from step 1:

- **Authorization URL**:
  `https://login.microsoftonline.com/{{AZURE_TENANT_ID}}/oauth2/v2.0/authorize`
- **Access Token URL**:
  `https://login.microsoftonline.com/{{AZURE_TENANT_ID}}/oauth2/v2.0/token`

**Why tenant-scoped?** The `/common/` endpoint expects a multi-tenant app. When a single-tenant app hits `/common/`, Azure refuses the token exchange. You'll see:

```
AADSTS50194: Application '<client-id>' is not configured as a multi-tenant application.
```

If you see that error, the only fix is to replace `/common/` with your tenant ID in both URLs.

---

## 6. Wire it into n8n

Create a new **Microsoft OAuth2 API** credential in n8n (the workflow uses the `microsoftExcelOAuth2Api` type — don't let the name confuse you; it's a generic MS Graph credential):

- **Grant Type**: Authorization Code
- **Authorization URL**: from step 5
- **Access Token URL**: from step 5
- **Client ID**: from step 1
- **Client Secret**: from step 2
- **Scope**: `Mail.Read Calendars.ReadWrite Files.ReadWrite Chat.ReadWrite ChatMessage.Read User.Read offline_access openid` (space-separated)
- **Auth URI Query Parameters**: leave blank
- **Authentication**: `Body` (default)

Click **Connect my account** → sign in with your work account → accept the permissions. You should be redirected back to n8n with a green "account connected" status.

   [screenshot: n8n MS OAuth credential form, all fields filled, "Connect my account" button visible]

---

## 7. Get your Microsoft Graph user ID

The workflow needs your Graph user ID (a GUID) for one filter (skipping chats where you are the last sender).

Option A — via browser:
1. Open <https://developer.microsoft.com/en-us/graph/graph-explorer>
2. Sign in with the same account
3. Run `GET https://graph.microsoft.com/v1.0/me`
4. Copy the `id` field

Option B — via curl (requires a valid access token):
```bash
curl -H "Authorization: Bearer $TOKEN" \
  https://graph.microsoft.com/v1.0/me | jq -r .id
```

This is your `{{MS_USER_ID}}` placeholder value.

---

## Summary — values you collected

| Name | Where used |
|---|---|
| `AZURE_TENANT_ID` | OAuth URLs (n8n credential) |
| `AZURE_CLIENT_ID` | n8n credential |
| `AZURE_CLIENT_SECRET` | n8n credential |
| `MS_USER_ID` | `{{MS_USER_ID}}` placeholder in workflow.json |

Keep the tenant / client IDs somewhere; you'll reference them if you ever rotate the client secret.
