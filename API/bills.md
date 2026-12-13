# Bills

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

Billing and wallet management. Requires a **non-free** company plan: on the free plan every endpoint returns `402` `PLAN_REQUIRED`. Pilots need `billing: true` on their user record to appear in billing operations.

Manager endpoints live under `/manager/bills/` (for example `/manager/bills/index.json`). Calling them as `/bills/manager_index.json` returns `404`.

Several endpoints return a single value without a wrapping key: a bare number, list or object. Their examples below show the body exactly as it comes back.

## Billing permissions

Who works with other people's bills follows three [company permissions](company.md#company-permissions), which a company sets per role in **Settings → Permissions**. Each starts with `user_group_id` 110, 120 and 130; 1 to 105 always have all three.

| Key | Endpoints |
|-----|-----------|
| `Billing.manage` | Every `/manager/bills/` list, statistic, balance, package and rate endpoint, the full-company download, and editing or deleting the bill of a package purchase or a card payment. Also [Refuelings](refuelings.md) and the pilots' own prices ([Aircraft](aircraft.md)) |
| `Billing.issue` | [Next Bill Number](#next-bill-number), creating a manual transaction, editing or deleting one, and the recurring charges |
| `Billing.flights` | Billing a flight, automatic re-billing, editing or deleting a flight's bill, the flight billing list, and `bill_to_id` / `bill_rate_id` of a [flight](flights.md) |

* **Any of the three** is enough to read another pilot's transactions, balance, packages and download, any package of the company, and the list of billable pilots.
* **Everyone reads their own** transactions, balance, packages and bills.
* **The kind of a bill decides who changes it** (Create with an `id`, Delete): a bill with a `flight_id` needs `Billing.flights`; a card payment (`tx_id`) or a package purchase needs `Billing.manage`; any other bill needs `Billing.issue`. Otherwise `403` `You are not authorized to change this bill`.
* [List Bills](#list-bills-pilot-wallet) and [Manager: List All Bills](#manager-list-all-bills) return `UserBill.package_purchase` (`true` for the purchase of a package), so a client can tell the kind of each bill.

Amounts are in the company currency. Bill and package `created` / `modified` are Unix timestamps returned as strings.

A flight bill (`flight_id` set) stores a positive `total` that is taken off the pilot's balance. Any other transaction (`flight_id` empty) is signed: negative is a charge, positive a credit. `balance` on each bill is the pilot's running balance after it.

> `CompanyBillingSetting.send_notification` is still returned in some responses but is no longer used: whether a receipt is emailed depends on the kind of bill (see `notify` and `receipt` below).

---

## List Bills (Pilot Wallet)

<mark style="color:blue;">`GET`</mark> `/bills/index.json`

<mark style="color:blue;">`GET`</mark> `/bills/index/{userId}.json`

<mark style="color:blue;">`GET`</mark> `/bills/index/{userId}/{offset}.json`

List wallet movement records for a pilot, newest first. All roles can call it. Callers with any of the [billing permissions](#billing-permissions) can pass any billing pilot's `userId`; everyone else always gets their own records, whatever `userId` says. Returns `404` when the pilot does not have billing enabled. Bills of flights that were cancelled or deleted are left out.

#### Path / Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| userId | number | Pilot (path, optional) |
| offset | number | Records to skip (path, default `0`) |
| limit | number | Records to return (query, default `10`) |

`total` counts all of the pilot's records.

#### Response

```json
{
  "bills": [
    {
      "UserBill": {
        "id": "xyz789",
        "user_id": "100",
        "company_id": "42",
        "flight_id": "5678",
        "name": "2025-01-10 LEBL-LEMD",
        "price": "120.00",
        "total": "120.00",
        "balance": "-240.00",
        "n_id": "12",
        "n_year": null,
        "receipt": false,
        "created": "1736521200"
      },
      "Flight": {
        "status": "LANDED",
        "callsign": "EC-ABC",
        "rules": "IFR",
        "offblocks_time": "1736505000",
        "block_time": "6900"
      }
    }
  ],
  "total": 42
}
```

---

## View Bill

<mark style="color:blue;">`GET`</mark> `/bills/view/{id}.json`

Full detail for a single bill including client info, company billing settings, and linked flight. No login is needed: anyone with the bill ID can open it (receipt links in emails use this). The response is the bill object itself, without a wrapping key. Amounts are numbers here; `n_id` is a number and `n_year` a number or `null`. `extras` lists the itemized extra charges of a flight bill (see [Bill a Flight](#bill-a-flight)).

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | UUID | Bill ID |

#### Response

```json
{
    "UserBill": {
      "id": "xyz789",
      "n_id": 12,
      "n_year": null,
      "name": "2025-01-10 LEBL-LEMD",
      "price": 120.00,
      "price_hour": 60.00,
      "airport": 0.0,
      "fuel": 0.0,
      "handling": 0.0,
      "others": 0.0,
      "collected_tax": 0.0,
      "subtotal": 120.00,
      "total": 120.00,
      "packaged": 0.0,
      "packaged_time": 0.0,
      "billed_time": 2.0,
      "balance": -120.00,
      "extras": [],
      "receipt": false,
      "created": "1736521200"
    },
    "Flight": {
      "date": "2025-01-10",
      "callsign": "EC-ABC",
      "departure_airport": "LEBL",
      "landing_airport": "LEMD",
      "flight_time": "6900",
      "block_time": "6900",
      "rules": "IFR",
      "landings": "1",
      "Aircraft": { "registration": "EC-ABC", "billing_timer": "btime" }
    },
    "Client": {
      "id": "100",
      "email": "john@example.com",
      "UserDetail": { "name": "John", "surname": "Doe", "passport": "AB123456", "phone": "+34600000000", "address": "...", "city": "Barcelona", "pc": "08001", "Country": { "name": "Spain" } },
      "Company": {
        "id": "42",
        "name": "My FTO",
        "CompanyTheme": { "...": "..." },
        "CompanyDetail": { "Country": { "name": "Spain" } },
        "CompanyBillingSetting": { "tax": "21", "billed_person": "pilot", "send_notification": true, "bill_notes": "IBAN: NL00 BANK 0123 4567 89" }
      }
    },
    "Creator": {
      "id": "50",
      "UserDetail": { "name": "Admin", "surname": "User" }
    },
    "UserBillPackageFlight": []
}
```

Returns `404` with `Bill not found` for an unknown ID.

`UserBill.n_id` is the bill number. Flight bills and manual bills (`flight_id` empty) each have their own sequence per company. By default a sequence is consecutive and continues after the most recently created bill of its kind. Companies that enable yearly reset restart it every 1 January and store the year in `UserBill.n_year` (shown as `2026/1`). `n_id` is `null` for transactions saved without a number. Bills created before October 2026 keep their old number, which may repeat across years; older bills without a number can be numbered by editing them with `assign_number`.

---

## Next Bill Number

<mark style="color:blue;">`GET`</mark> `/bills/next_number.json?created={unix}`

The bill number the next bill would receive, so a form can show it before saving. `created` (Unix timestamp, optional) is the bill date; it decides the year when the company restarts numbering yearly. Needs `Billing.issue` (see [Billing permissions](#billing-permissions)); other callers get `400`. The value is informational: the number is assigned when the bill is saved, so another bill saved in between takes it.

```json
{ "next": { "n_id": 505, "n_year": null } }
```

`n_year` is `null` unless the company restarts numbering every year.

---

## Create Manual Bill

<mark style="color:green;">`POST`</mark> `/bills/create.json`

Create a manual wallet transaction for one or more pilots. If `id` is provided, updates an existing record. `user_id` can be a single pilot ID, an array of pilot IDs and/or pilot group UUIDs (group members are expanded automatically). A new transaction needs `Billing.issue` (see [Billing permissions](#billing-permissions)); other callers get `400`. With an `id`, the permission depends on the kind of bill.

Only pilots of the company with billing enabled receive the transaction. Any other recipient (including group members without billing) is skipped with a line in `errors`, and `result` is `false`; the other recipients are still billed. If the same transaction was already created for a recipient moments before (a retried request), it is not created twice: it counts in `skipped`. Receipts are sent just after the response.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| user_id | number \| string \| array | Yes (new) | Pilot ID(s) and/or pilot group UUID(s) |
| price | number | Yes (new) | Amount (negative = charge, positive = credit). Thousands commas are removed |
| name | string | Yes | Transaction description (blank is saved as `Payment Bill`) |
| created | string \| number | No | Transaction date, a date string or Unix timestamp (defaults to now) |
| receipt | boolean | No | Send the receipt notification to the user. It does not control numbering |
| assign_number | boolean | No | Give the bill a bill number (`n_id`). `false`/`0` stores it without number and removes an existing one. When omitted, the bill is numbered |
| id | UUID | No | Existing bill ID to update |

To post a charge on a schedule instead, see [Recurring charges](#manager-recurring-charges).

#### Response

```json
{
  "result": true,
  "new": true,
  "UserBills": [
    {
      "id": "xyz789",
      "user_id": "100",
      "name": "Manual adjustment",
      "price": "-50.00",
      "creator": "Admin User",
      "client": "John Doe"
    }
  ],
  "errors": [],
  "skipped": 0
}
```

Each `UserBills` entry is the full saved bill row plus `creator` and `client` names.

---

## Bill a Flight

<mark style="color:blue;">`GET`</mark> `/bills/flight.json?id={flightId}`

<mark style="color:green;">`POST`</mark> `/bills/flight.json?id={flightId}`

Retrieve flight billing data (GET) or create/update a flight bill (POST, any non-empty body). Flight must be confirmed (`status = LANDED`); otherwise `404` with `Flight not found, only confirmed and non deleted flights can be billed.` A flight has at most one bill: posting again updates it. Needs `Billing.flights` (see [Billing permissions](#billing-permissions)); other callers get `403`.

On GET, `flight.Pic.hourly_price` and `flight.Sic.hourly_price` hold each pilot's own hourly price for the aircraft, or `null`.

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | UUID | Flight ID |

#### Request Body (POST)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| user_id | number | Yes | Pilot to bill |
| price_hour | number | Yes | Hourly rate |
| price | number | Yes | Flight price before extras and taxes |
| has_extras | string | No | `1` when sending the itemized `extras` list. With `has_extras=1` and no `extras`, all extra charges are cleared |
| extras | array | No | Itemized extra charges, each `{cat, desc, amount}`. `cat` is `fuel`, `airport`, `handling`, `catering`, `permits`, `crew`, `deice` or `other`; `desc` up to 255 characters. Items with another `cat` are dropped. Amounts are added up into `airport`, `fuel`, `handling` and `others` (catering, permits, crew, deice and other go to `others`) |
| airport | number | No | Airport fees. Only used without `has_extras=1`; defaults to the company default |
| fuel | number | No | Fuel charges (same rule) |
| handling | number | No | Handling charges (same rule) |
| others | number | No | Other charges (same rule) |
| rate_id | number | No | Rate applied |
| notify | string | No | `true` emails the receipt to the billed person. Any other value, or leaving it out, saves the bill without emailing |
| use_packages | string | No | `true` takes the flight from the pilot's valid packages first. Any other value, or leaving it out, does not use packages |
| created | string \| number | No | Bill date, a date string or Unix timestamp (defaults to the flight's on-blocks time) |

The billed time is the flight's block time.

#### Response

```json
{
  "defaults": { "tax": "21", "default_airport": "0", ... },
  "payment": { "UserBill": { ... } },
  "flight": { "Flight": { ... }, "Aircraft": { ... }, "UserBill": { ... } },
  "errors": null
}
```

On POST, `payment` is the flight's bill as it was before this save (`null` for a first bill) and `flight` is re-read with the saved bill. `errors` holds the validation errors when the bill could not be saved. Missing `user_id` or `price_hour` returns `400` with `Cant create payment record, missing params.`

---

## Delete Bill

<mark style="color:green;">`POST`</mark> `/bills/delete.json`

Delete a bill of the company and recalculate the pilot's balance. The permission depends on the kind of bill (see [Billing permissions](#billing-permissions)); callers without any billing permission get `403`.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| bill | UUID | Yes | Bill ID to delete |

#### Response

```json
{
  "result": true,
  "message": "The transaction has been deleted",
  "balance": -240.00,
  "bill": { "UserBill": { "id": "xyz789", "user_id": "100", "n_id": "12", "name": "...", "total": "120.00" } }
}
```

`balance` is the pilot's balance after the delete. With an unknown ID: `result` and `balance` are `false`, `bill` is `null` and `message` is `Transaction not found` (`Missing bill id` when `bill` is not sent).

---

## Auto-Bill a Flight

<mark style="color:blue;">`GET`</mark> `/bills/autobill/{flightId}.json`

<mark style="color:blue;">`GET`</mark> `/bills/autobill/{flightId}/{userId}.json`

<mark style="color:green;">`POST`</mark> `/bills/autobill.json`

Automatically generate a bill for a confirmed flight using the aircraft's default rate. Any existing bill for the flight is replaced; if the new bill cannot be made, the existing one is kept. Optionally override which pilot to bill (the choice is stored on the flight). The receipt is always emailed to the billed person. Needs `Billing.flights` (see [Billing permissions](#billing-permissions)); other callers get `403`.

#### Request Body (POST)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| flight | UUID | Yes | Flight ID |
| user | number | No | Pilot to bill instead. Must be an active pilot of the company with billing enabled |

#### Response

```json
{
  "bill": "xyz789",
  "result": true,
  "message": "The flight has been billed."
}
```

`bill` is the new bill ID. When nothing could be billed (the aircraft does not bill automatically, has no default rate, or the flight has no billable pilot), `bill` and `result` are `false` and `message` says so. Errors: `400` without a flight ID, `404` `Flight not found` (unknown or not confirmed) and `404` `User not found`.

---

## Get Pilot Balance

<mark style="color:blue;">`GET`</mark> `/bills/balance.json`

<mark style="color:blue;">`GET`</mark> `/bills/balance/{userId}.json`

Returns the current wallet balance for a pilot. All roles can call it. Callers with any of the [billing permissions](#billing-permissions) can query any billable pilot; everyone else always gets their own balance. Returns `404` when the pilot does not have billing enabled.

#### Response

The balance as a bare number:

```json
-240.5
```

---

## Pay Balance by Card

<mark style="color:green;">`POST`</mark> `/bills/pay.json`

Opens a Stripe Checkout session so the logged-in pilot can pay their balance by card into the company's own Stripe account. Requires company billing enabled, the pilot's own billing enabled, and a valid pair of Stripe keys in the company billing settings (`CompanyBillingSetting.stripe` is `true` in `/companies/settings.json`). Only card payments are offered. External auditors (group 250) are denied.

#### Request Body (form-encoded)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| amount | number | No | Amount to pay in the company currency, up to two decimals. Defaults to what the pilot owes; required when the balance is not negative |
| ui | string | No | `embedded` returns the data to mount Stripe's embedded Checkout form; otherwise a hosted Checkout URL is returned |

#### Response (`ui=embedded`)

```json
{
  "result": {
    "client_secret": "cs_test_..._secret_...",
    "publishable_key": "pk_live_...",
    "payment_id": "cs_test_..."
  },
  "message": "",
  "amount": 795
}
```

#### Response (hosted)

```json
{
  "result": {
    "checkout_url": "https://checkout.stripe.com/c/pay/cs_...",
    "payment_id": "cs_..."
  },
  "message": "",
  "amount": 795
}
```

`result` is `null` with a `message` when the amount is missing or invalid, or when Stripe refused to open the session. Returns `400` when online payments are not set up for the company and `403` when billing is off for the pilot. After a hosted payment Stripe returns the pilot to `/bills?stripe_session={id}`.

---

## Confirm Card Payment

<mark style="color:green;">`POST`</mark> `/bills/checkout/{sessionId}.json`

Records a finished Checkout session on the pilot's account as a `Stripe payment` receipt and notifies the Company Administrators and Financial Managers. Only the pilot who opened the session can confirm it. Safe to call more than once: a session is recorded once. Paid sessions nobody confirms are recorded by an hourly job.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| sessionId | string | Stripe Checkout session id (`payment_id` from `/bills/pay.json`) |

#### Response

```json
{
  "result": true,
  "pending": false,
  "message": "Payment received, thank you!"
}
```

`result` is `false` and `pending` is `true` while the session is not paid yet.

---

## Download Bills (XLS)

<mark style="color:blue;">`GET`</mark> `/bills/download?token={token}`

<mark style="color:blue;">`GET`</mark> `/bills/download/{userId}?token={token}`

Download a pilot's bills as an Excel file, oldest first. Call it without `.json` (the `.json` form has no JSON response) and pass the session token as `token`, so it can be opened in a new window. Without `userId`, callers with `Billing.manage` (see [Billing permissions](#billing-permissions)) get every bill of the company, and everyone else their own. With `userId`, callers with any of the billing permissions get that pilot's bills; for anyone else it is ignored. Returns `404` when the pilot does not have billing enabled.

---

## List Rates

<mark style="color:blue;">`GET`</mark> `/bills/rates.json`

<mark style="color:blue;">`GET`</mark> `/bills/rates/packs.json`

List the company's rates (deleted ones left out), cheapest first. Add any second segment (NEO sends `packs`) to return only package rates. Roles up to Chief Pilot (`user_group_id ≤ 150`).

#### Response

A bare list:

```json
[
  {
    "Rate": {
      "id": "31",
      "company_id": "42",
      "deleted": false,
      "name": "C172 Standard",
      "description": null,
      "hourly_price": "120.00",
      "pack": false,
      "hours": null,
      "created": "1636985087",
      "modified": "1638384128"
    },
    "Aircraft": [
      { "id": "45", "registration": "EC-ABC", "AircraftRate": { "id": "31", "rate_id": "31", "aircraft_id": "45" } }
    ]
  }
]
```

---

## View Rate

<mark style="color:blue;">`GET`</mark> `/bills/rate/{id}.json`

A single rate of the company with its linked aircraft, as one bare object (`{ "Rate": {...}, "Aircraft": [...] }`, same shape as a list entry). `404` for an unknown or deleted rate. All roles except Auditor (250).

---

## Get Rates for Aircraft

<mark style="color:blue;">`GET`</mark> `/bills/aircraft/{aircraftId}.json`

A bare list of the rates linked to one of the company's aircraft, each `{ "Rate": {...} }`. `400` without an aircraft ID, `404` for an aircraft of another company. All roles.

---

## List Packages (Pilot)

<mark style="color:blue;">`GET`</mark> `/bills/packages/{userId}.json`

<mark style="color:blue;">`GET`</mark> `/bills/packages/{userId}/true.json`

List a pilot's prepaid packages, latest expiry first. Add any second segment (for example `true`) to return only valid packages: not expired (or without expiry) and with balance left. All roles can call it; callers without a [billing permission](#billing-permissions) always get their own packages. Returns `404` when the pilot does not have billing enabled.

A package is a prepaid amount in the company currency (`total`), spent on flights billed with one of its rates. `balance` is what is left.

#### Response

A bare list:

```json
[
  {
    "UserBillPackage": {
      "id": "77b04a61-a0f6-4c4f-b5a4-53fa43cc07c4",
      "creator_id": "50",
      "user_id": "100",
      "total": "1570.00",
      "balance": "1102.50",
      "bill_id": "b170f355-c6e8-4b8a-bbd4-2a3bfd83ac5e",
      "expiration": "2026-12-31",
      "created": "1675178977",
      "modified": "1675178977"
    },
    "Rate": [
      { "id": "195", "name": "C172 10 h pack", "hourly_price": "157.00", "pack": true, "hours": "10", "...": "..." }
    ]
  }
]
```

`expiration` is a date (`Y-m-d`) or `null`.

---

## View Package

<mark style="color:blue;">`GET`</mark> `/bills/package/{id}.json`

Full details for a package as one bare object: `UserBillPackage`, `User` and `Creator` (with names), `Rate`, `UserBill` (the purchase bill) and `Flight` (flights paid from it, with `FlightType`). Everyone for their own packages; any package of the company with a [billing permission](#billing-permissions). `404` `Package not found` otherwise, `403` for a package of another company.

---

## Create / Update Package

<mark style="color:green;">`POST`</mark> `/manager/bills/purchase_package.json`

Create or update a prepaid package for a pilot. A new package can also create the purchase charge on the pilot's account. Needs `Billing.manage` (see [Billing permissions](#billing-permissions)); other callers get `403`.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| user_id | number | Yes | Pilot the package is for (a pilot of the company). Required on update too, though only used on create |
| rate_id | array | Yes | Rate IDs of the company the package can pay for |
| total | number | Yes | Package amount in the company currency |
| id | UUID | No | Existing package ID to update |
| expiration | string \| number | No | Expiry date, a date string or Unix timestamp |
| bill | string | No | New packages only: any value other than `0` also posts a `{total} package` charge of `-total` on the pilot's account and emails the receipt |

#### Response

```json
{
  "new": true,
  "package": { "UserBillPackage": { "id": "77b04a61-a0f6-4c4f-b5a4-53fa43cc07c4", "user_id": "100", "total": "1570.00", "...": "..." } },
  "bill": "b170f355-c6e8-4b8a-bbd4-2a3bfd83ac5e",
  "errors": null
}
```

`bill` is the ID of the purchase charge, or `null`. When the package could not be saved, `package` is `false` and `errors` holds the validation errors. Errors: `400` `Missing post params`, `403` `Not your package` (a rate of another company), `404` `User not found` / `Package not found`.

---

## Delete Package

<mark style="color:green;">`POST`</mark> `/manager/bills/delete_package.json`

Delete a package. Its purchase charge, if any, is deleted too and the pilot's balance recalculated. Same permission as Create / Update Package.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | UUID | Yes | Package ID |

#### Response

A bare boolean, `true` when deleted. `404` `Package not found`, `403` for a package of another company.

---

## Manager: List All Bills

<mark style="color:blue;">`GET`</mark> `/manager/bills/index.json`

<mark style="color:blue;">`GET`</mark> `/manager/bills/index/{type}/page:{n}.json`

<mark style="color:green;">`POST`</mark> `/manager/bills/index/{type}.json`

Paginated list of all company bills, newest first. `type` is `transactions` (default, every non-flight bill), `unnumbered` (non-flight bills without a bill number), `numbered` (non-flight bills with a bill number) or `flights` (flight-linked bills); any other value is read as `transactions`. The manager Bills page uses its tabs **Transactions** = `unnumbered`, **Bills** = `numbered` and **Flights** = `flights`. Needs `Billing.manage` (see [Billing permissions](#billing-permissions)); other callers get `403`.

50 bills per page. When filters are posted, all matching bills (up to 10,000) come back in one page.

#### POST Filters (form body)

| Parameter | Description |
|-----------|-------------|
| from | Start date (anything `strtotime` accepts), company time |
| to | End date, company time. A date without a time includes the whole day |
| pilot | Pilot user ID |

For an Excel file instead of JSON, call `/manager/bills/index/{type}/excel:1?token={token}` (without `.json`).

#### Response

```json
{
  "bills": [
    {
      "UserBill": { "id": "xyz789", "user_id": "100", "flight_id": "", "name": "Club membership", "total": "-72.60", "n_id": "15", "recurring_bill_id": "b15c0c4e-5b7e-4a58-9d2a-0d6f2f3e8a11", "created": "1764547200", "...": "..." },
      "Flight": { "date": null, "departure_airport": null, "landing_airport": null, "Aircraft": { "registration": null } },
      "Client": { "id": "100", "deleted": false, "UserDetail": { "name": "John", "surname": "Doe" } }
    }
  ],
  "paginate": { "page": 1, "current": 50, "count": 1842, "prevPage": false, "nextPage": true, "pageCount": 37, "limit": 50 }
}
```

Each `UserBill` includes `recurring_bill_id`: the ID of the recurring charge that posted it, or `null` for any other transaction. Charges posted by a schedule are ordinary manual transactions otherwise. Bills of deleted pilots stay listed, with `Client.deleted: true`. For `type=flights`, `Flight` also has `block_time`.

---

## Manager: Bill Stats

<mark style="color:blue;">`GET`</mark> `/manager/bills/stats/{type}.json`

<mark style="color:green;">`POST`</mark> `/manager/bills/stats/{type}.json`

Aggregated stats over the **full** filtered set (not paginated). Same `type`, filters and permission as [Manager: List All Bills](#manager-list-all-bills) — `from`, `to`, `pilot`. Filters can be sent as POST body or query string (the body wins when both are sent). Designed to be fetched in parallel with the first page of the bill list and refetched on every filter change. Charts read from this response, not from the paginated bill list.

`type`: `transactions` (default, `flight_id = ''`), `unnumbered` (`flight_id = ''` and no `n_id`), `numbered` (`flight_id = ''` and `n_id > 0`) or `flights` (`flight_id <> ''`).

`totalSeconds` is the billed time in seconds (bills store it in hours to two decimals, so the value can have a fraction). `topClients` returns up to 10 entries ordered by `ABS(SUM(total))` desc. `month` is `YYYY-MM`. Unlike most endpoints, the figures here are numbers, and the response is the stats object itself, without a wrapping key.

#### Filters (POST body or query string)

| Parameter | Description |
|-----------|-------------|
| from | Start date (anything `strtotime` accepts), company time |
| to | End date, company time. A date without a time includes the whole day |
| pilot | Filter by pilot user ID |

#### Response

```json
{
  "type": "transactions",
  "count": 1842,
  "total": 125430.55,
  "avg": 68.10,
  "positive": 145200.00,
  "negative": -19769.45,
  "totalSeconds": 0,
  "monthly": [
    {
      "month": "2026-01",
      "count": 312,
      "total": 21500.00,
      "positive": 24000.00,
      "negative": -2500.00,
      "totalSeconds": 0
    }
  ],
  "topClients": [
    {
      "user_id": "100",
      "name": "John Doe",
      "count": 87,
      "total": 9420.00,
      "totalSeconds": 0
    }
  ]
}
```

For `type=flights`, `totalSeconds` reflects flight billed time across the filtered set.

---

## Manager: Recurring Charges

A recurring charge posts a manual transaction (a charge) on a schedule to a set of pilots and/or pilot groups. Needs `Billing.issue` (see [Billing permissions](#billing-permissions)) and a company with billing enabled; otherwise `403`. The four endpoints below live under `/manager/bills/`.

<mark style="color:blue;">`GET`</mark> `/manager/bills/recurring.json`

List the company's recurring charges.

```json
{
  "RecurringBills": [
    {
      "id": "b15c0c4e-5b7e-4a58-9d2a-0d6f2f3e8a11",
      "name": "Club membership",
      "amount": 60,
      "total": 72.6,
      "assign_number": 1,
      "interval_unit": "month",
      "interval_count": 1,
      "start_date": "2026-12-01",
      "end_date": null,
      "next_due": "2026-12-01",
      "notify": 1,
      "active": 1,
      "status": "active",
      "last_posted_due": null,
      "posted_count": 0,
      "recipients": [
        { "type": "pilot", "id": 100, "label": "John Doe" },
        { "type": "group", "id": "5f998959-90b4-4677-b5b3-097585fac858", "label": "Cadet students", "color": "#1954cf", "count": 24, "ended": false }
      ]
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| amount | Amount before taxes, always positive |
| total | Amount including taxes, always positive |
| status | `active`, `paused` or `ended`. Ended means the charge stopped after its end date, or it is paused and resuming it now would charge after its end date |
| next_due / last_posted_due | Company-local dates (`YYYY-MM-DD`) |
| recipients[].ended | For groups: `true` when the group's end date has passed, so it charges nobody |
| recipients | Deleted pilots, pilots who left the company and deleted groups are not listed. They are never charged, and the next save drops them |

<mark style="color:green;">`POST`</mark> `/manager/bills/recurring_save.json`

Create a recurring charge, or update one when `id` is sent. Form-encoded.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | UUID | Edit only | Recurring charge to update |
| client_id | UUID | No (new only) | A UUID your client makes once per new charge. It becomes the charge's `id`: if the same save is sent again (for example after a timeout), the charge it already created is returned with nothing posted, instead of a second charge. A value that is not a UUID is refused |
| name | string | Yes | Concept shown on each transaction |
| amount | number | Yes | Amount before taxes per charge, greater than zero. Posted as a negative transaction (a charge) |
| user_id[] | array | Yes | Pilot IDs and/or pilot group UUIDs. At least one. On edit, pilots and groups that have left the company since they were added are dropped from the charge |
| interval_unit | string | Yes | `week`, `month` or `year` |
| interval_count | number | Yes | 1 to 24 |
| start_date | string | New only | First charge date (`YYYY-MM-DD`, company time) |
| next_due | string | Edit only | Date of the next charge. Must be after the last posted charge |
| end_date | string | No | Last date a charge can be posted. On create: on or after `start_date`. Also checked after saving (create or edit): it must not be before the next charge |
| notify | boolean | No | Reminder 24 to 48 hours before each charge and the receipt when it posts. Default `true` |
| assign_number | boolean | No | Give each posted transaction a bill number |

When `start_date` is today, the first charge is posted before the response is sent. Its receipts are sent just after the response. Saving can take several seconds for a large group, so allow at least a minute before timing out, and send the same `client_id` if you retry.

```json
{
  "result": true,
  "RecurringBill": { "id": "b15c0c4e-5b7e-4a58-9d2a-0d6f2f3e8a11", "status": "active", "...": "same shape as the list" },
  "posted": { "posted": 1, "skipped": 0, "duplicates": 0, "failed": 0 }
}
```

<mark style="color:green;">`POST`</mark> `/manager/bills/recurring_toggle.json`

Pause or resume a recurring charge. Form fields: `id`, `active` (`0` pauses, `1` resumes). Resuming never charges the paused period. If the next charge after resuming would fall after the end date, the charge ends instead and you get the "has ended" error. Returns `{ "result": true }`.

<mark style="color:green;">`POST`</mark> `/manager/bills/recurring_delete.json`

Delete a recurring charge. Form field: `id`. Transactions it already posted are kept. Returns `{ "result": true }`.

#### Errors

Errors use the usual `400` body, with the reason in `message`:

| Status | Message |
|--------|---------|
| 400 | Enter a concept. |
| 400 | The amount must be greater than zero. |
| 400 | Choose at least one pilot or group. |
| 400 | Enter how often to charge: a number from 1 to 24. |
| 400 | Choose the date of the first charge. / Choose the date of the next charge. |
| 400 | Choose a valid end date. |
| 400 | The end date must be on or after the first charge. (creating) |
| 400 | The end date is before the next charge. (the next charge, once calculated, falls after the end date; a past start date is not back-charged) |
| 400 | The next charge must be after the last charge on `{date}`. |
| 400 | This recurring charge has ended. Create a new one to charge again. (saving, pausing or resuming an ended charge) |
| 400 | One of the recipients is not in this company. (a pilot or group added in this save) |
| 400 | Invalid client id. (`client_id` is not a UUID) |
| 404 | Recurring charge not found. |
| 403 | Not a manager, or billing is not enabled |

---

## Manager: List Billable Pilots

<mark style="color:blue;">`GET`</mark> `/manager/bills/pilots.json`

<mark style="color:blue;">`GET`</mark> `/manager/bills/pilots/{aircraftId}.json`

List the company's active pilots with `billing: true`, plus the caller when billing is on for them, ordered by group then name. If an aircraft ID is provided, also returns each pilot's own hourly price for that aircraft (`price`, `null` when none is set). Needs any of the [billing permissions](#billing-permissions); other callers get `403`.

#### Response

A bare list:

```json
[
  { "id": "100", "name": "John Doe", "group": "190", "groupname": "Pilot", "price": "120.00" }
]
```

---

## Manager: Pilot Balances

<mark style="color:blue;">`GET`</mark> `/manager/bills/balances.json`

The current balance of every active member of the company with billing enabled (pilot or not), ordered by name, plus company totals. Balances are worked out the same way as [Get Pilot Balance](#get-pilot-balance). Needs `Billing.manage` (see [Billing permissions](#billing-permissions)).

#### Response

```json
{
  "balances": [
    { "id": "100", "name": "John Doe", "balance": -240.5 },
    { "id": "101", "name": "Jane Roe", "balance": 150 }
  ],
  "net": -90.5,
  "credit": 150,
  "outstanding": 240.5
}
```

| Field | Description |
|-------|-------------|
| balances[].balance | Number, rounded to two decimals. Negative means the member owes money |
| credit | Sum of the positive balances |
| outstanding | Sum of the negative balances, as a positive number |
| net | `credit - outstanding` |

---

## Manager: List All Packages

<mark style="color:blue;">`GET`</mark> `/manager/bills/packages.json`

<mark style="color:blue;">`GET`</mark> `/manager/bills/packages/pilot_id:{userId}.json`

All packages of the company's pilots (up to 200 per page, `page:{n}` for more), sorted by pilot name. `pilot_id` limits it to one pilot. Needs `Billing.manage` (see [Billing permissions](#billing-permissions)).

#### Response

A bare list. `Rate` is a list of rate names:

```json
[
  {
    "UserBillPackage": { "id": "77b04a61-a0f6-4c4f-b5a4-53fa43cc07c4", "user_id": "100", "total": "1570.00", "balance": "1102.50", "expiration": "2026-12-31", "...": "..." },
    "Rate": ["C172 10 h pack"],
    "User": { "id": "100", "UserDetail": { "name": "John", "surname": "Doe" } }
  }
]
```

---

## Manager: Billable Flights

<mark style="color:blue;">`GET`</mark> `/manager/bills/flights/page:{n}/{filters}.json`

Paginated list (20 per page) of confirmed flights on aircraft with billing enabled, newest first. Needs `Billing.flights` or `Billing.manage` (see [Billing permissions](#billing-permissions)). Filters are named parameters, for example `/manager/bills/flights/page:1/status:notpaid/from:2026-11-01.json`:

| Named Param | Description |
|-------------|-------------|
| pilot | PIC or SIC user ID |
| status | `billed`, `notbilled`, `paid` or `notpaid` |
| base | Base ID |
| flight_type | Flight type ID |
| flight_rules | `IFR` or `VFR` |
| from | Date (`YYYY-MM-DD`): flights off blocks after the start of that day, company time |
| to | Date (`YYYY-MM-DD`): flights on blocks before the start of that day, company time (the day itself is not included) |

A pilot's account is a running balance, so payments are not tied to one flight. A flight bill counts as **paid** once the pilot's credits, applied to their charges oldest first, cover it and every earlier charge. A bill fully covered by a package (`total` 0) is always paid. `paid` and `notpaid` only return billed flights.

#### Response

```json
{
  "flights": [
    {
      "Flight": { "id": "a041fa25-...", "date": "2026-11-28", "callsign": "D-EIIL", "departure_airport": "EIAB", "landing_airport": "EIAB", "offblocks_time": "1795881780", "onblocks_time": "1795884360", "block_time": "2580", "flight_time": "2220", "...": "..." },
      "FlightType": { "name": "Training", "color": "#1954cf" },
      "UserBill": { "id": "7873f05d-...", "user_id": "100", "total": "101.50", "paid": true, "Client": { "id": "100", "UserDetail": { "name": "John", "surname": "Doe" } }, "...": "..." },
      "Aircraft": { "id": "45", "registration": "D-EIIL", "billing_timer": "btime", "AircraftModel": { "name": "C172", "icao": "C172" }, "...": "..." },
      "Base": { "name": "Main base" },
      "Pic": { "id": "100", "user_group_id": "190", "UserDetail": { "name": "John", "surname": "Doe" } },
      "Sic": { "id": null }
    }
  ],
  "paginate": { "page": 1, "current": 20, "count": 312, "prevPage": false, "nextPage": true, "pageCount": 16, "limit": 20 }
}
```

`UserBill.paid` (boolean) is only present on billed flights.

---

## Manager: Create / Update Rate

<mark style="color:green;">`POST`</mark> `/manager/bills/rate_edit.json`

Create or update a billing rate and the aircraft it applies to. Needs `Billing.manage` (see [Billing permissions](#billing-permissions)).

#### Request Body (form-encoded)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| data[Rate][id] | number | No | Existing rate ID to update |
| data[Rate][name] | string | Yes | Rate name |
| data[Rate][hourly_price] | number | Yes | Price per hour (not zero) |
| data[Rate][pack] | boolean | No | `1` for a package rate. Default `0` |
| data[Rate][aircraft_id][] | array | No | Aircraft IDs. The list replaces the rate's aircraft: leaving it out unlinks them all |

#### Response

The saved rate as a bare object, or `false` when it could not be saved:

```json
{
  "Rate": { "id": "31", "company_id": "42", "name": "C172 Standard", "hourly_price": "120", "pack": "0" },
  "Aircraft": ["45", "46"]
}
```

Errors: `400` `Missing rate name` / `Missing rate hourly price`, `404` for a rate of another company.

---

## Manager: Delete Rate

<mark style="color:green;">`POST`</mark> `/manager/bills/rate_delete.json`

Delete a rate and unlink its aircraft. Existing bills and packages keep their data. Needs `Billing.manage` (see [Billing permissions](#billing-permissions)).

#### Request Body (form-encoded)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| rateId | number | Yes | Rate ID to delete |

#### Response

A truthy value (the saved record) when deleted, `false` otherwise. Errors: `400` `Missing rate id`, `404` for a rate of another company.
