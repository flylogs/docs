---
audience: [developers]
plan: api
---

# Messages

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

Internal messages between the people of a company. Every group can read, send and file messages. A message can only be sent to active users of the sender's own company.

Dates: `created` is unix seconds, returned as a string. Flags (`urgent`, `starred`, `archived`, `read`, `deleted`, `notified`) are booleans.

A message has one row per recipient. Flags set by a recipient (read, starred, archived, deleted) are stored on their own row, so each recipient files the message for themselves; flags set by the sender are stored on the message.

---

## Unread Messages

<mark style="color:blue;">`GET`</mark> `/messages/messages/unread.json`

The caller's unread messages that are not archived or deleted, oldest first, at most 100. Used for notification badges.

#### Response

```json
{
  "messages": [
    {
      "Message": {
        "id": "9b0c6f3e-2d41-4a8e-9f8c-1a2b3c4d5e6f",
        "subject": "Schedule change tomorrow",
        "created": "1794663506"
      },
      "Sender": {
        "id": "101",
        "email": "manager@example.com",
        "pic": "https://...",
        "name": "Maria Garcia"
      }
    }
  ]
}
```

A message sent by the system (no sender) has `Sender.id` `null` and the name `Flylogs`.

---

## List Messages

<mark style="color:blue;">`GET`</mark> `/messages.json`

The caller's inbox.

<mark style="color:blue;">`GET`</mark> `/messages/messages/index/{mailbox}.json`

One mailbox. Newest first, 20 per page; page with named parameters: `/messages/messages/index/inbox/page:2/limit:50.json` (maximum 100). A page past the end answers `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| mailbox | string | `inbox` (default; also used for an unknown name), `archived`, `sent`, `starred`, `trash` (deleted messages) or `system` (messages sent by Flylogs itself) |

The inbox shows one row per conversation. In `sent`, `Recipient` lists every recipient; in the other mailboxes, only the caller's own recipient row.

#### Response

```json
{
  "messages": [
    {
      "Message": {
        "id": "9b0c6f3e-2d41-4a8e-9f8c-1a2b3c4d5e6f",
        "subject": "Schedule change tomorrow",
        "urgent": false,
        "starred": false,
        "parent_id": "9b0c6f3e-2d41-4a8e-9f8c-1a2b3c4d5e6f",
        "created": "1794663506"
      },
      "Sender": {
        "id": "101",
        "UserDetail": { "id": "101", "name": "Maria" },
        "pic": "https://...",
        "name": "Maria Garcia"
      },
      "Recipient": [
        {
          "id": "2001",
          "user_id": "123",
          "message_id": "9b0c6f3e-2d41-4a8e-9f8c-1a2b3c4d5e6f",
          "read": false,
          "notified": true,
          "starred": false,
          "archived": false,
          "created": "1794663506",
          "name": "John Doe",
          "user_group_id": "190",
          "email": "john@example.com",
          "pic": null,
          "pilot": true,
          "active": true,
          "deleted": false,
          "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad"
        }
      ]
    }
  ],
  "boxes": ["Inbox", "Archived", "Sent", "Starred", "Trash", "System"],
  "currentBox": "inbox"
}
```

Each `Recipient` row carries the person's details (`name`, `user_group_id`, `email`, `pic`, `pilot`, `active`, `company_id`); its `deleted` value is whether that person's account is deleted. The list does not include the message body; open the message with `View Message Thread`. `parent_id` is the id of the first message of the conversation (a new message is its own parent).

---

## View Message Thread

<mark style="color:blue;">`GET`</mark> `/messages/messages/view/{messageId}.json`

A message and its conversation. Only the sender and the recipients can open it; anyone else gets `404 Message not found!`. Opening it marks every message of the conversation as read for the caller.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| messageId | string | Message ID |

#### Response

```json
{
  "message": {
    "Message": {
      "id": "9b0c6f3e-2d41-4a8e-9f8c-1a2b3c4d5e6f",
      "parent_id": "9b0c6f3e-2d41-4a8e-9f8c-1a2b3c4d5e6f",
      "subject": "Schedule change tomorrow",
      "archived": false,
      "redirect": null,
      "starred": false,
      "body": "<p>Your flight has been moved to 10:00.</p>",
      "created": "1794663506"
    },
    "Sender": { "id": "101", "name": "Maria Garcia", "pic": "https://...", "email": "manager@example.com" },
    "Recipient": [ { "id": "2001", "user_id": "123", "read": true, "name": "John Doe" } ]
  },
  "family": [
    { "Message": { "id": "…", "sender_id": "123", "parent_id": "…", "subject": "Re: Schedule change tomorrow", "body": "…", "created": "1794670000" }, "Sender": { }, "Recipient": [ ] },
    { "Message": { "id": "9b0c6f3e-2d41-4a8e-9f8c-1a2b3c4d5e6f", "…": "…" }, "Sender": { }, "Recipient": [ ] }
  ]
}
```

| Field | Description |
|-------|-------------|
| message | The opened message. The sender sees every recipient; a recipient sees their own row |
| family | The conversation, newest first (includes the opened message). Only messages the caller sent or received are listed |
| redirect | For system messages: a path inside the app to open the record the message is about (for example `/flights/view/…`), or `null` |

---

## Send a Message

<mark style="color:green;">`POST`</mark> `/messages/messages/add.json`

Send a new message, or a reply when `parent_id` is set. The body uses top-level keys (no `data` wrapper):

```json
{
  "Message": {
    "parent_id": "",
    "subject": "Schedule change tomorrow",
    "body": "<p>Your flight has been moved to 10:00.</p>",
    "urgent": "1"
  },
  "Recipient": {
    "Recipient": ["123", "124", "6a1f9e2c-3b4d-4e5f-8a9b-0c1d2e3f4a5b"]
  }
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `Message.subject` | Yes | Subject |
| `Message.body` | Yes | HTML body, cleaned on save |
| `Message.parent_id` | No | For a reply: the id of the conversation's first message (`parent_id` of the message being answered) |
| `Message.urgent` | No | `1` to also e-mail the recipients. Every message sends a push notification to recipients with the app |
| `Recipient.Recipient` | Yes for a new message | A numeric entry is a user id. A non-numeric entry (UUID) is a pilot group, sent to each of its members. Entries that are not active users of the caller's company are dropped |

A reply without recipients goes to the author of the message given as `parent_id`. Each recipient gets their own copy: a pilot group is never stored as a single recipient.

#### Response

```json
{
  "message": true,
  "reason": null
}
```

When nothing is sent, `message` is `false` and `reason` is `No valid recipient in your company.` or `The message could not be saved.` (for example a missing subject or body). A request that is not a POST answers `400`.

---

## Send a Plain-Text Message

<mark style="color:green;">`POST`</mark> `/messages/messages/post.json`

A simpler way to send a message, for integrations. The request must be JSON (`Content-Type: application/json`).

```json
{
  "to": "[123, \"6a1f9e2c-3b4d-4e5f-8a9b-0c1d2e3f4a5b\"]",
  "message": "Your flight has been moved to 10:00.\nPlease confirm.",
  "subject": "Schedule change",
  "urgent": "1",
  "redirect": "/schedules/view/4711"
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `to` | Yes | One user id as a number, or a JSON-encoded list (a string) of user ids and pilot group ids. A JSON array (not encoded as a string) is refused |
| `message` | Yes | Plain text. Line breaks are kept |
| `subject` | No | Defaults to `Message from {sender name}` |
| `urgent` | No | `1` to also e-mail the recipients |
| `redirect` | No | A path inside the app that the message links to. Links outside Flylogs are dropped |

#### Response

```json
{
  "result": true,
  "messages": 2,
  "recipients": [123, 124],
  "reason": null
}
```

`messages` is the number of recipients the message was delivered to. With no valid recipient, `result` is `false` and `reason` is `No valid recipient in your company.`

#### Errors

| Status | Cause |
|--------|-------|
| 400 | Not a JSON POST, no `message` (`No data or message received`), no `to` (`No valid recipient received`), or `to` not in one of the accepted forms (`Invalid recipient format`) |

---

## Reply Form

<mark style="color:blue;">`GET`</mark> `/messages/messages/reply/{messageId}.json`

The values to pre-fill a reply to a message: the conversation id, the subject and who to answer. Replying to a message you received addresses its sender; replying to a message you sent addresses all its recipients. Only the sender and the recipients can call it (`404` otherwise).

```json
{
  "message": {
    "Message": {
      "parent_id": "9b0c6f3e-2d41-4a8e-9f8c-1a2b3c4d5e6f",
      "subject": "Schedule change tomorrow",
      "urgent": false,
      "starred": false,
      "archived": false,
      "read": false,
      "deleted": false,
      "created": "1794663506",
      "modified": "1794663506"
    },
    "Recipient": { "Recipient": ["101"] }
  }
}
```

Send the reply with `Send a Message`, passing `parent_id` and `Recipient` from this response.

---

## Change Message Status

<mark style="color:green;">`POST`</mark> `/messages/messages/change/{field}/{value}.json`

Set a flag on one or more messages, on the caller's side of each message (their recipient row, and the message itself when they sent it).

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| field | string | `read`, `starred`, `archived` or `deleted` |
| value | string | `true`/`1` or `false`/`0` |

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | string or array | Yes | One message id, or a list of ids |

#### Response

```json
{
  "result": [
    { "result": true, "message": "9b0c6f3e-2d41-4a8e-9f8c-1a2b3c4d5e6f", "field": "archived", "status": true }
  ]
}
```

#### Errors

| Status | Cause |
|--------|-------|
| 400 | No id (`No message id received.`), unknown field (`Invalid field.`) or value (`Invalid action.`) |
| 404 | A message the caller neither sent nor received (`Message not found!`) |
