---
audience: [developers]
plan: api
---

# Pilot Groups

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

Groups of pilots for bulk operations (activation, welcome emails, billing, message recipients, training filters). A group can also name its **instructors**, who see the training records of its members: see [Instructors of a group](#instructors-of-a-group). Every endpoint is scoped to the caller's company: a group of another company returns `404`.

Who can call them:

| Endpoints | User groups |
|-----------|-------------|
| List, View, List Group Pilots | Company Administrator, Operations Manager, Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher, Chief Pilot and Flight Instructor (`100`–`170`, not `175`), plus Mechanic (`300`). List is also open to Auditor (`250`) |
| Create, Edit, Delete, Bulk Activate, Welcome Emails | `100`, `105`, `110`, `120`, `130` and `150` |

Any other group gets `403 Forbidden`.

---

## List Pilot Groups

<mark style="color:blue;">`GET`</mark> `/manager/pilot_groups.json`

All pilot groups of the company, ordered by name, each with a `pilot_count` and its `Instructor` list.

#### Response

```json
{
  "pilotGroups": [
    {
      "PilotGroup": {
        "id": "6f1c2a7e-0b8d-4c55-9e3a-2d1f0c9b7a10",
        "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
        "name": "Instructors",
        "description": "Staff instructors",
        "color": "#0079cc",
        "start": null,
        "end": null,
        "created": "1750000000",
        "modified": "1750000000",
        "pilot_count": 5
      },
      "Instructor": [
        { "id": "118", "name": "Jane Roe" }
      ]
    }
  ]
}
```

`start`, `end`, `created` and `modified` are unix timestamps. `pilot_count` counts every membership row of the group. `Instructor` lists the [instructors of the group](#instructors-of-a-group), by surname and name: `id` is the user id, as a string, and `name` is the name and surname. It is an empty list for a group without instructors.

---

## View Pilot Group

<mark style="color:blue;">`GET`</mark> `/manager/pilot_groups/view/{id}.json`

One group with its members (deleted users are left out) and its instructors. Each member also lists the **other** groups they belong to, in `PilotGroups`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | UUID | Pilot group ID |

#### Response

```json
{
  "PilotGroup": {
    "id": "6f1c2a7e-0b8d-4c55-9e3a-2d1f0c9b7a10",
    "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "name": "Instructors",
    "description": "Staff instructors",
    "color": "#0079cc",
    "start": null,
    "end": null,
    "created": "1750000000",
    "modified": "1750000000"
  },
  "User": [
    {
      "id": "100",
      "active": true,
      "email": "pilot@example.com",
      "email_status": "confirmed",
      "user_group_id": "170",
      "PilotGroupsUser": { "id": "9001", "user_id": "100", "pilot_group_id": "6f1c2a7e-0b8d-4c55-9e3a-2d1f0c9b7a10" },
      "UserGroup": { "name": "Flight Instructor" },
      "UserDetail": { "name": "John", "surname": "Doe" },
      "PilotGroups": []
    }
  ],
  "Instructor": [
    { "id": "118", "name": "Jane Roe" }
  ]
}
```

`Instructor` has the same shape as in [List Pilot Groups](#list-pilot-groups): the [instructors of the group](#instructors-of-a-group), an empty list when there are none.

Returns `404 Invalid Pilot group` when the group is not the company's.

---

## List Group Pilots (flat)

<mark style="color:blue;">`GET`</mark> `/manager/pilot_groups/pilots/{id}.json`

The members of a group as a flat array, one object per pilot, without nested `User` / `UserDetail` wrappers. Deleted users are left out. Useful for pickers and exports.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | UUID | Pilot group ID |

#### Response

The body is the array itself:

```json
[
  {
    "id": "100",
    "email": "pilot@example.com",
    "email_status": "confirmed",
    "name": "John",
    "surname": "Doe",
    "user_group_id": "170",
    "active": true,
    "passport": "X1234567",
    "dob": "1990-05-14",
    "phonecode": "34",
    "phone": "600000000",
    "phonecode2": null,
    "phone2": null,
    "nationality": "ES",
    "created": "1750000000"
  }
]
```

`email_status` is one of `unconfirmed`, `confirmed`, `bounced`, `invalid`, `blocked` or `removed`. Returns `404 Invalid Pilot group` when the group is not the company's.

---

## Create Pilot Group

<mark style="color:green;">`POST`</mark> `/manager/pilot_groups/add.json`

Create a group and, optionally, its members and its instructors. Form-encoded. `POST` only; a request without a name returns `400`. The call always creates a group: a posted `data[PilotGroup][id]` is ignored.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| data[PilotGroup][name] | string | Yes | Group name, up to 50 characters (trimmed) |
| data[PilotGroup][description] | string | No | Free text |
| data[PilotGroup][color] | string | No | Hex colour, e.g. `#0079cc` (the default) |
| data[PilotGroup][start] | string | No | Start date, `YYYY-MM-DD`. Stored as a unix timestamp |
| data[PilotGroup][end] | string | No | End date, `YYYY-MM-DD`. Stored as a unix timestamp |
| data[User][User][] | string | No | User id of a member. Repeat the field once per member. Only whole positive ids of users of your company who are not deleted are linked; any other entry is dropped. The same holds when the ids are sent under other keys of `data[User]` (for example `data[User][a]=3`), and a single value sent as `data[User][User]=3` is one member. A `data[User]` that is not a list (`data[User]=3`, or an empty `data[User]=`) is ignored: no member is linked from it |
| data[Instructor][Instructor][] | string | No | User id of an instructor of the group. Repeat the field once per instructor. See [Instructors of a group](#instructors-of-a-group) for who is accepted |

The group, its members and its instructors are saved together: when one of them cannot be saved, none is.

#### Response

```json
{
  "result": true,
  "message": "The new group has been created."
}
```

---

## Edit Pilot Group

<mark style="color:green;">`POST`</mark> `/manager/pilot_groups/edit/{id}.json`

<mark style="color:orange;">`PUT`</mark> `/manager/pilot_groups/edit/{id}.json`

Update a group. Takes the same fields as [Create Pilot Group](#create-pilot-group). The id can also be sent as `data[PilotGroup][id]` instead of in the path. Any other method returns `400`.

* Fields you leave out are not changed.
* When `data[User][User][]` is sent, it **replaces** the whole member list. Leave `data[User]` out to keep the members as they are; a `data[User]` that is not a list (`data[User]=3`, `data[User]=`) also leaves them unchanged. Send `data[User][User]=` (one empty value) to remove every member. Only whole positive ids of users of your company who are not deleted are linked, under whatever key of `data[User]` they are sent.
* When `data[Instructor][Instructor][]` is sent, the instructors of the group become the ids sent. Leave the key out to keep the instructors as they are. Send the field once with an empty value to remove every instructor. See [Instructors of a group](#instructors-of-a-group).
* The group, its members and its instructors are saved together: when one of them cannot be saved, none is, and the answer is `result: false`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | UUID | Pilot group ID |

#### Response

```json
{
  "result": true,
  "message": "The Pilot group has been saved."
}
```

Returns `404 Invalid Pilot group` when the group is not the company's.

---

## Delete Pilot Group

<mark style="color:green;">`POST`</mark> `/manager/pilot_groups/delete/{id}.json`

<mark style="color:red;">`DELETE`</mark> `/manager/pilot_groups/delete/{id}.json`

Delete a group. Its members are not deleted, only the group, the memberships and the instructor links.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | UUID | Pilot group ID |

#### Response

```json
{
  "result": true,
  "message": "The Pilot group has been deleted."
}
```

---

## Bulk Activate / Deactivate Group

<mark style="color:blue;">`GET`</mark> `/manager/pilot_groups/do/{pilotGroupId}/{action}.json`

Activate or deactivate every member of a group (deleted users are skipped). Only users whose `active` state differs from the target are changed. Callers above `user_group_id` 150 get `400`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| pilotGroupId | UUID | Pilot group ID |
| action | string | `1` to activate, `0` to deactivate |

#### Response

```json
{
  "result": true,
  "message": "Pilot status changed"
}
```

---

## Send Welcome Emails to Group

<mark style="color:blue;">`GET`</mark> <mark style="color:green;">`POST`</mark> `/manager/pilot_groups/welcomize/{pilotGroupId}.json`

Sends the welcome / account confirmation email to every active member of the group who has an email address. Callers above `user_group_id` 150 get `400`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| pilotGroupId | UUID | Pilot group ID |

#### Response

```json
{
  "result": true,
  "message": "3 emails sent"
}
```

---

## Instructors of a group

The instructors of a group see the training records of its members: the members are their **own students** in the [student scope](trainings.md#student-scope) of the trainings endpoints. An instructor does not have to be a member of the group. Nothing else follows from being an instructor of a group: the pilot list, profiles and flights are not affected.

`Instructor` in [List Pilot Groups](#list-pilot-groups) and [View Pilot Group](#view-pilot-group) lists them. They are saved with `data[Instructor][Instructor][]` on [Create Pilot Group](#create-pilot-group) and [Edit Pilot Group](#edit-pilot-group):

```
data[PilotGroup][name]=Class of January
data[Instructor][Instructor][]=118
data[Instructor][Instructor][]=131
```

| What is sent | What happens |
|--------------|--------------|
| The key is not in the request | The instructors are left as they are |
| One or more user ids | The instructors become those ids: ids not yet linked are added, linked ids that were not sent are removed |
| The field once, with an empty value (`data[Instructor][Instructor][]=`) | Every instructor is removed |
| Anything else that names no user (text, `0`) | The instructors are left as they are |

Who is accepted as an instructor: an **active** user of your company, not deleted, with `user_group_id` up to 175 (Theory Knowledge Instructor and above). An id that does not meet this is not added, and the rest of the request is saved. Ids are whole positive numbers.

**Adding yourself.** The caller's own id is added only when the caller's role holds `Training.students.all` ([company permissions](company.md#company-permissions)): an instructor of a group sees its members, and nobody gives themself that. Otherwise the caller's id is left out like any id that is not accepted, with no error. A caller who already is an instructor of the group stays one for as long as the list sent names them.

* The check is made when an instructor is added. An instructor who is later deactivated, or moved to a role above 175, stays in `Instructor` until a save leaves them out, but no longer sees the members through the group.
* Only the difference is written: an instructor who is sent again is not unlinked and linked again.
* Deleting a group removes its instructor links.
