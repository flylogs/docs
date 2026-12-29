---
audience: [developers]
plan: api
---

# API Keys

API keys are the credential for **third-party server-to-server integrations**. An integration sends a single static key on every request; there is no login step and no session to keep alive.

A key is **bound to a user** in your company and authenticates **as that user** — it inherits exactly that user's permissions (user group / ACL). Choose the bound user carefully; give integrations a dedicated, least-privilege user where possible. Only company managers up to Human Resources Manager (`user_group_id` 100, 105, 110 or 120) can be bound to a key, and never a user with more privileges than the person who creates it.

{% hint style="info" %}
The Flylogs apps sign in with a session token instead. Session tokens are refused when they are replayed from scripts or API tools, so integrations must use an API key. See [Authentication](authentication.md#session-tokens-are-not-an-api-credential).
{% endhint %}

## Using a key

Send the key as a Bearer token. API keys are prefixed with `flk_`:

```
Authorization: Bearer flk_3pQ8...Zr
```

```bash
curl https://fmc.flylogs.com/v1/flights.json \
  -H "Authorization: Bearer flk_3pQ8...Zr"
```

Keys do not expire on inactivity and are not affected by logout. A key stops working permanently only when it is **revoked** or, if an expiry date was set, after that date passes. It also stops working while its bound user is deactivated, deleted, expired or moved to a role that cannot hold a key.

While the company is on the **Free plan** (or has not bought API access), every key is answered with **402 Payment Required**. The keys are not revoked: they work again unchanged once the company is back on a paid plan. See [Authentication](authentication.md#error-responses) for the 402 response.

---

## Managing keys

API keys are created and revoked by a **Company Administrator** or **Operations Manager** in the Flylogs app, under **Company Settings → API → API keys**.

<figure><img src="../.gitbook/assets/api-keys-settings.png" alt="Company Settings → API tab showing the IP whitelist and the API keys section"><figcaption>Company Settings → API: IP whitelist and API key management</figcaption></figure>

The management endpoints below sit under the `manager` routing prefix and are used by the app; they are documented here for completeness. They can also be called with an API key whose bound user is a Company Administrator or Operations Manager.

### List keys

<mark style="color:blue;">`GET`</mark> `/manager/api_keys.json`

Returns the company's keys, newest first, revoked and expired ones included. The secret itself is never returned — only a short, non-secret `key_prefix` (the first 12 characters) for identification. Works while API access is paused, so that keys can still be reviewed and revoked.

#### Response

```json
{
  "keys": [
    {
      "ApiKey": {
        "id": "8f1c2b7e-...",
        "user_id": 1234,
        "name": "Ops dashboard",
        "key_prefix": "flk_3pQ8XnX1",
        "last_used_at": 1718450000,
        "expires": null,
        "revoked": false,
        "created": 1718000000
      },
      "User": { "id": 1234, "email": "integration@example.com" }
    }
  ]
}
```

`last_used_at`, `expires` and `created` are Unix timestamps. `last_used_at` is updated at most every 5 minutes.

### Create a key

<mark style="color:green;">`POST`</mark> `/manager/api_keys/add.json`

Issues a new key. The plaintext key is returned **once, in this response only**, and cannot be recovered afterwards. Store it immediately.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Human label for the integration (e.g. `"Zapier"`), at most 120 characters |
| user_id | number | Yes | An active user of your company, `user_group_id` 100–120, that the key will authenticate as. Not a user with more privileges than yours: an Operations Manager cannot choose a Company Administrator |
| expires | number | No | Unix timestamp after which the key is rejected. Omit for a key that never expires |

#### Response

```json
{
  "result": true,
  "message": "Store this key now — it will not be shown again.",
  "key": {
    "id": "8f1c2b7e-...",
    "name": "Ops dashboard",
    "user_id": 1234,
    "key_prefix": "flk_3pQ8XnX1",
    "expires": null,
    "plaintext": "flk_3pQ8XnX...full-secret...Zr"
  }
}
```

{% hint style="warning" %}
`plaintext` is shown only in this response. Flylogs stores only a hash of the key and cannot recover or re-display it. If a key is lost, revoke it and create a new one.
{% endhint %}

#### Errors

| Status | When |
|--------|------|
| 400 | `name` or `user_id` missing (`name and user_id are required`) |
| 403 | The company has no API access (`API access is not enabled for this company`) |
| 403 | The chosen user's role cannot hold a key (`API keys can only be bound to company managers`) |
| 403 | The chosen user has more privileges than you (`API keys cannot be bound to a user with more privileges than yours`) |
| 404 | No active user with that id in your company |
| 405 | Not a `POST` |

#### Example

```bash
curl -X POST https://fmc.flylogs.com/v1/manager/api_keys/add.json \
  -H "Authorization: Bearer flk_...admin-key..." \
  -H "Content-Type: application/json" \
  -d '{"name": "Ops dashboard", "user_id": 1234}'
```

### Revoke a key

<mark style="color:green;">`POST`</mark> `/manager/api_keys/revoke/{id}.json`

Permanently disables a key (`PUT` and `DELETE` are accepted too). Revocation is immediate and irreversible; the key is kept in the list for audit but is rejected on every subsequent request. Works while API access is paused.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | The key's `id` (not the secret) |

#### Response

```json
{ "result": true, "message": "API key revoked" }
```

A key of another company, or an unknown id, answers `404`.

---

## Access control

| Capability | Who |
|---|---|
| Create / list / revoke API keys | Company Administrators and Operations Managers (`user_group_id` 100, 105). Every other role gets `403` |
| Hold a key (bound user) | `user_group_id` 100, 105, 110 or 120, active, same company, with no more privileges than the creator |
| What a key can do once issued | Whatever the **bound user's** user group permits |

A key can only be bound to a user in the **same company** as the administrator creating it. Cross-company keys are rejected.

---

## API keys vs. session tokens

| | API key | Session token |
|---|---|---|
| Obtained by | Admin issues it in API key management | `POST /users/login.json` with email + password (Flylogs apps) |
| Lifetime | Until revoked (optional expiry) | 7 days without use / until logout |
| Identity | Bound user | Logged-in user |
| Best for | Unattended server-to-server integrations | Interactive clients (the Flylogs apps) |
| Two-factor authentication | Not applicable: `/users/view.json` reports `two_factor` `OFF` and `two_factor_mandatory` `false`, `two_factor` sent to `/users/edit.json` is ignored, and `/users/two_factor_setup.json` and `/users/authenticator.json` answer `403` | Applies to interactive logins |
| Usable from scripts and API tools | Yes | No: refused with 401 unless the company has API access ([details](authentication.md#session-tokens-are-not-an-api-credential)) |
| Requires API access on the company | Yes | No, but only for the Flylogs apps |

See also: [Authentication](authentication.md).
