---
title: Authentication
weight: 1
---

Fly API keys are bearer tokens that identify your dashboard account. Every API
request must include one in the `Authorization` header:

```http
Authorization: Bearer <your-api-key>
```

## What an API key is

A Fly API key is an opaque string starting with `fly_`. You never need to
inspect or decode it — just send it as a bearer token. Each key carries a
**name** (for the dashboard's key list) and a **scope** (what the key may do),
and lives for **365 days** from the moment it is created.

A key only ever reaches the surveys, responses and accounts that belong to its
owner. It cannot access other users' data.

## Create an API key

API keys are created in the Fly dashboard's **Access** page.

1. Sign in at [https://fly.vlab.digital](https://fly.vlab.digital).
2. Open **Access** (the first item in the top navigation).
3. Click **+ New key** and give it a name (for example `nightly-export`).
4. Choose a **role**:

| Role | What the key can do |
|---|---|
| **Full study management** | Read and write everything a study touches — surveys, responses, exports, media, message templates, bails, connected accounts, platform notices. The default for agents and scripts. |
| **Read-only** | See all of the above, change nothing. |
| **Custom…** | Exactly the scopes you pick. |
| **Full access — not recommended** | Everything, including creating and revoking other API keys. |

**Key management is not part of any role except Full access**: an ordinary key
cannot mint or revoke keys, including its own replacement.

5. Copy the token that appears.

::: warning

The token is shown **only once**. Store it somewhere safe — a secrets manager,
environment variable, or `.env` file that is not committed to version control.
Anyone with the token can act as you, within the key's scope. If you lose it,
rotate the key or create a new one.

:::

Key names must be unique among your active keys. Revoking a key frees its
name for reuse.

## Use the key

Send the token as a bearer token on every request. For example, to list your
surveys:

```bash
curl https://fly-dashboard-api.vlab.digital/api/v1/surveys \
  -H "Authorization: Bearer $FLY_API_KEY"
```

In Python:

```python
import os
import requests

BASE = "https://fly-dashboard-api.vlab.digital/api/v1"
headers = {"Authorization": f"Bearer {os.environ['FLY_API_KEY']}"}

r = requests.get(f"{BASE}/surveys", headers=headers)
r.raise_for_status()
print(r.json())
```

## Expiry, rotation and revocation

Every key expires **365 days after it was created**; the Access page shows the
date, and flags keys expiring within two weeks.

- **Rotate** a key in the Access page to give it a brand-new secret on the same
  name and scope, good for another 365 days. The old secret stops working
  immediately — update whatever used it, or create a second key first and
  revoke the old one when you are done.
- **Revoke** a key when nothing should hold it any longer. A revoked key stops
  working within a minute; its row stays in the list as history.

## Errors

| Status | Meaning |
|---|---|
| `401` | Missing, malformed, invalid, revoked or expired key. The body's `message` says which: *"Invalid API key."* (wrong or unknown key), *"This API key was revoked."*, *"This API key has expired…"*, or *"This API key format was retired…"* (a pre-2026-12 JWT key — create a new one on the Access page). |
| `403` | The key is valid but its scope does not cover the request. The body names the scope the request needed and the scopes the key holds. |

If you receive `401`, check that the `Authorization` header is present, starts
with `Bearer `, and contains the full token copied from the dashboard.

## Keeping your key safe

- Store the key in an environment variable (`FLY_API_KEY`) rather than
  hard-coding it into scripts.
- Do not commit the key to git or share it in chat.
- Use a distinct, named key per integration (for example `vlab-connector`,
  `analytics-notebook`) so you can tell them apart — and so a compromised one
  can be revoked without breaking the others.
- Prefer **Full study management** over **Full access**: the smaller scope
  bounds what a leaked or tricked agent can do, and it cannot mint keys that
  outlive its own revocation.
