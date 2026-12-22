---
audience: [developers]
plan: api
---

# Quick Start

Get up and running with the Flylogs API in three steps.

## 1. Get API Access

API access is an add-on that a Company Administrator activates once, in the Flylogs app under **Company Settings → API** (see [API settings](../company-management/company-settings/api.md)):

1. The company needs a paid plan. API access is not available on the Free plan.
2. On **Unlimited** it is included and is switched on with one click.
3. On **Club Essentials** and **Premium** it is paid online from the same tab; access is enabled as soon as the payment succeeds.

## 2. Create an API Key

Integrations authenticate with an **API key** — a long-lived secret you send on every request. There is no login step.

A Company Administrator or Operations Manager creates one in the Flylogs app under **Company Settings → API → API keys → New key**:

1. Give the key a **name** (e.g. `Ops dashboard`).
2. Choose the **user** the key acts as — the key inherits that user's permissions. Only company managers up to Human Resources Manager can hold a key. Use a dedicated, least-privilege user where possible.
3. Optionally set an **expiry** date. Leave it empty for a key that never expires.

The full key (starting with `flk_`) is shown **once** on creation. Copy it immediately — it cannot be displayed again.

See [API Keys](api-keys.md) for full details on managing keys.

## 3. Make Your First Request

Send the key as a Bearer token to fetch the profile of the user the key is bound to:

```bash
curl https://fmc.flylogs.com/v1/users/view.json \
  -H "Authorization: Bearer flk_3pQ8XnX...Zr"
```

#### Response

```json
{
  "User": {
    "id": "1234",
    "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "email": "integration@example.com",
    "active": true,
    "pilot": false,
    "user_group_id": "105"
  },
  "UserDetail": {
    "name": "John",
    "surname": "Doe"
  },
  "UserGroup": {
    "name": "Operations Manager",
    "id": "105"
  }
}
```

(Trimmed; the full response is in [Users](users.md#user-profile).)

## Common Patterns

### Request and response format

* Add `.json` to every path. Send `POST` bodies as JSON (`Content-Type: application/json`) or as form data (`data[Model][field]=value`); file uploads use `multipart/form-data`.
* Numbers come back as JSON numbers (`"id": 1234`, `"hours": 23.45`), on/off fields as booleans, dates as `YYYY-MM-DD` and date-times as `YYYY-MM-DD HH:MM:SS`. Many timestamps are Unix seconds; each endpoint says which.
* Times are stored in UTC and shown in the company's timezone. Durations are whole seconds unless an endpoint says otherwise.

### Pagination

List endpoints (flights, pilots) return paginated results:

```bash
# Page 1 of flights
curl https://fmc.flylogs.com/v1/flights/index/page:1/from:/to:/aircraft:/pilot:/base:/flight_type:/.json \
  -H "Authorization: Bearer <api-key>"
```

Check `paginate.nextPage` in the response to know if more pages exist.

### Filters in URL Path

Many endpoints encode filters in the URL path rather than query parameters:

```
/flights/index/page:1/from:2025-01-01/to:2025-03-31/aircraft:45/pilot:/base:/flight_type:/.json
```

Use empty string for filters you want to skip.

### File Downloads

Export endpoints (XLS, PDF) take the key in the same `Authorization` header; save the response body as the file:

```bash
curl -H "Authorization: Bearer <api-key>" -o safety-reports.xls \
  "https://fmc.flylogs.com/v1/safety_reports/index/excel:true"
```

### Error Handling

All errors return a JSON body with a stable `error` code next to a human-readable `message`:

```json
{
  "code": 403,
  "error": "ACL_DENIED",
  "name": "You are not allowed to perform this action",
  "message": "You are not allowed to perform this action",
  "url": "/manager/users.json"
}
```

| Status | Action |
|--------|--------|
| 400 | Check the parameters; `message` says what is wrong |
| 401 | API key missing, invalid, expired or revoked |
| 402 | API access is not enabled for the company — see [Authentication](authentication.md#error-responses) |
| 403 | The key's user may not do this (`ACL_DENIED`, `FORBIDDEN`), or the company is switched off (`ACCOUNT_UNUSABLE`) |
| 404 | No such record in your company |
| 429 | Too many requests — wait and retry |

Branch on `error`, never on `message`. Some write endpoints report a refused change with status `200` and `"result": false`; check `result` as well.
