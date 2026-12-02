---
audience: [developers]
plan: api
---

# News

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

Company news: articles a manager publishes to chosen user groups, with an optional signed read receipt. Every signed-in user can read the news addressed to their group; managers (`user_group_id` ≤ 135) create, edit and delete articles and see who has read them.

Dates: `created` (the publication time) and `modified` are unix seconds, returned as strings. An article dated in the future stays hidden from users above group 105 until that time.

Categories (`category`): `product`, `features`, `company`, `aviation`, `events`, `procedures`, or `null`.

---

## List Company News

<mark style="color:blue;">`GET`</mark> `/news/company.json`

<mark style="color:blue;">`GET`</mark> `/news/news/company/{base_id}.json`

The news of the caller's company, newest first, 10 per page (`/news/news/company/page:2.json`). Every group may call it.

* Users with `user_group_id` > 105 see only articles addressed to their own group and already published.
* Users up to 105 (Operations Manager and above) see every article, including future-dated ones.
* Managers (`user_group_id` ≤ 135) also get `read_users` and `signed_users` on each article.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| base_id | string | Optional. Articles for this base or for every base |

#### Response

```json
{
  "news": [
    {
      "News": {
        "id": "616f6674-9931-415b-b1b7-6189e758ad34",
        "slug": "winter_operations_update",
        "name": "Winter Operations Update",
        "category": "procedures",
        "view_count": "0",
        "sign": true,
        "created": "1794663506",
        "read_users": 12,
        "signed_users": 9
      },
      "NewsRecipient": { "user_group_id": "100" },
      "Base": { "id": null, "name": null },
      "NewsRead": [
        { "id": "187d5b52-81df-4989-9768-f86daa1362d1", "news_id": "616f6674-9931-415b-b1b7-6189e758ad34", "signed": true, "created": "1794670000" }
      ],
      "NewsSignature": [
        { "id": "187d5b52-81df-4989-9768-f86daa1362d1", "news_id": "616f6674-9931-415b-b1b7-6189e758ad34", "user_id": "100", "signed": true, "read_count": "2", "created": "1794670000", "modified": "1794680000" }
      ]
    }
  ],
  "pagination": {
    "page": 1,
    "current": 10,
    "count": 23,
    "prevPage": false,
    "nextPage": true,
    "pageCount": 3,
    "limit": 10
  }
}
```

| Field | Description |
|-------|-------------|
| `sign` | `true` when readers must sign a read receipt |
| `read_users` / `signed_users` | Managers only: how many people have opened / signed the article |
| `NewsRead` | The caller's own read of the article (empty when unread). Drives the unread mark |
| `NewsSignature` | The caller's own signature (empty when not signed) |
| `NewsRecipient` | Groups up to 105 only |
| `view_count` | Legacy counter, no longer increased. Use `read_users` |

---

## Unread Count

<mark style="color:blue;">`GET`</mark> `/news/unread_count.json`

How many articles visible to the caller (same rules as the list) they have not opened yet. Every group.

```json
{ "unread": 3 }
```

---

## View News Article

<mark style="color:blue;">`GET`</mark> `/news/news/view/{slug}.json`

One article by its slug. Opening it records a read for the caller (repeated opens increase that person's `read_count`).

- **Managers** (`user_group_id` ≤ 135): the recipient groups (`NewsRecipient`, a list of group ids), the number of people in those groups (`NewsRecipientUsers`), every read (`NewsRead`) and every signature (`NewsSignature`) with the person's name, and `NewsNotificationStats`.
- **Other users**: only their own signature in `NewsSignature`.
- **Without a session**: only the public Flylogs news.

Slugs published before slugs stopped carrying a date (`..._2025_03_01`) still resolve to their article.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| slug | string | Article slug |

#### Response

The article is returned at the top level:

```json
{
  "News": {
    "id": "616f6674-9931-415b-b1b7-6189e758ad34",
    "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "user_id": "100",
    "base_id": null,
    "slug": "winter_operations_update",
    "category": "procedures",
    "view_count": "0",
    "sign": true,
    "notification": "1794663600",
    "name": "Winter Operations Update",
    "entry": "<p>Important information about winter operations...</p>",
    "created": "1794663506",
    "modified": "1794663506"
  },
  "NewsRecipient": ["150", "170", "190"],
  "NewsRead": [
    {
      "id": "187d5b52-81df-4989-9768-f86daa1362d1",
      "news_id": "616f6674-9931-415b-b1b7-6189e758ad34",
      "user_id": "190",
      "signed": true,
      "read_count": "2",
      "created": "1794670000",
      "modified": "1794680000",
      "User": { "id": "190", "UserDetail": { "id": "190", "fullname": "John Doe" } }
    }
  ],
  "NewsSignature": [
    {
      "id": "187d5b52-81df-4989-9768-f86daa1362d1",
      "news_id": "616f6674-9931-415b-b1b7-6189e758ad34",
      "user_id": "190",
      "signed": true,
      "read_count": "2",
      "created": "1794670000",
      "modified": "1794680000",
      "User": { "id": "190", "UserDetail": { "id": "190", "fullname": "John Doe" } }
    }
  ],
  "NewsRecipientUsers": 42,
  "NewsNotificationStats": {
    "sent": 38,
    "skipped": 4,
    "total": 42,
    "skip_by_reason": { "alerts_off": 3, "unconfirmed": 1 },
    "notified": true,
    "pending": false
  }
}
```

| Field | Description |
|-------|-------------|
| `notification` | `"0"`: no e-mail requested. `"1"`: e-mail requested, waiting to be sent. A unix time: when the e-mails went out |
| `NewsNotificationStats.notified` / `pending` | The same state as booleans |
| `skip_by_reason` | People not e-mailed, by reason: `no_email`, `unconfirmed` (address not confirmed), `no_profile`, `alerts_off` (e-mail alerts turned off) |

Returns `404` if the slug is unknown or the article belongs to another company.

---

## Create / Edit News

<mark style="color:green;">`POST`</mark> `/manager/news/news/edit.json`

Create or update an article. Managers only (`user_group_id` ≤ 135). Saving publishes it: there is no draft state.

#### Request Body

```json
{
  "News": {
    "id": "616f6674-9931-415b-b1b7-6189e758ad34",
    "name": "Winter Operations Update",
    "entry": "<p>Updated content...</p>",
    "category": "procedures",
    "sign": "1",
    "notify": true,
    "base_id": null,
    "created": "2026-12-05 08:00:00"
  },
  "NewsRecipient": ["150", "170", "190"]
}
```

| Field | Description |
|-------|-------------|
| `News.id` | Omit to create an article. An id of another company's article answers `404` |
| `News.name` | Required. On create the slug is made from it; the slug never changes afterwards, so published links keep working |
| `News.entry` | Required. HTML, cleaned on save |
| `News.sign` | `1` to ask readers for a signed read receipt. Also requests the e-mail notification |
| `News.notify` / `News.notification` | Truthy to e-mail the recipients. The e-mails are sent shortly after by a background job, once. A falsy value leaves the current state unchanged |
| `News.created` | Optional publication time (`Y-m-d H:i:s`). On create it defaults to now |
| `NewsRecipient` | List of `user_group_id` values the article is addressed to. When the key is sent, it replaces the recipient groups; when it is left out, the groups stay as they are |

`company_id` and `user_id` are always taken from the session.

#### Response

```json
{
  "result": true,
  "message": "News article saved",
  "errors": []
}
```

On validation failure: `result` is `false` and `errors` holds the errors per field (for example `{"name": ["Required field"]}`). A request with no body answers `400`.

---

## Delete News

<mark style="color:green;">`POST`</mark> `/manager/news/news/delete/{id}.json`

Delete an article of the caller's company. Managers only (`user_group_id` ≤ 135).

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | News article ID |

#### Response

```json
{
  "result": true,
  "message": "News deleted"
}
```

Returns `404` when the article does not exist in the caller's company.

---

## Sign News Article

<mark style="color:green;">`POST`</mark> `/news/sign/{id}.json`

Sign the read receipt of an article. The caller confirms with their password. Every group.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | News article ID |

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| password | string | Yes | The signing user's account password |

#### Response

```json
{
  "result": true
}
```

#### Errors

| Status | Cause |
|--------|-------|
| 400 | Not a POST, missing password (`Password is required`), or wrong password (`Bad password`) |
| 404 | Article not found in the user's company |

---

## Public Flylogs News

<mark style="color:blue;">`GET`</mark> `/news.json`

The public news feed of Flylogs itself (the articles shown on www.flylogs.com), newest first, 10 per page. No session needed; the result is the same with one. Use the query string: `?category=features&page=2`. A page past the end answers `404`.

```json
{
  "news": [
    {
      "News": {
        "id": "524ba2fb-2660-4d24-8986-09ba0e7e0e48",
        "slug": "operating_hours_can_now_follow_sunrise_and_sunset",
        "name": "Operating hours can now follow sunrise and sunset",
        "category": "features",
        "created": "1794778481",
        "entry": "<p>...</p>"
      }
    }
  ],
  "pagination": { "page": 1, "current": 8, "count": 8, "prevPage": false, "nextPage": false, "pageCount": 1, "limit": 10 }
}
```

A public article is read with `GET /news/news/view/{slug}.json` without a session.
