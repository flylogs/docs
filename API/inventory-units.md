# Inventory Units

Manage individual serialized parts (units) within inventory items. Requires the **club**, **premium** or **unlimited** plan: on the free plan every call answers `402` `PLAN_REQUIRED`.

**Who can call it:** reading (list, selectables, view) is open to every group except Theory Knowledge Instructor (175), Captain (180), Pilot (190), Student Pilot (200), Cabin Crew (240) and Specialist (245); Auditors (250) can read. Writing (edit, delete, attach, detach) is for Managers (1, 100, 105, 110) and Mechanics (300). Other groups get `403`.

## List Units

<mark style="color:green;">`POST`</mark> `/maintenance/unit/index.json`

Retrieve a paginated list of inventory units for the company.

#### Request Body (optional filters)

| Parameter | Type | Description |
|-----------|------|-------------|
| inventory | string | Filter by inventory item UUID |
| workorder | string | Filter by work order UUID (empty string returns unassigned units) |
| aircraft | number | Filter by aircraft ID |
| status | string | Filter by unit status, e.g. `installed` (see enumerations). An unknown value is ignored |
| name | string | Search in part number, name, and serial number |
| limit | number | Results per page (default 50, max 500) |

#### Response

```json
{
  "items": [
    {
      "InventoryUnit": {
        "id": "e5f6a7b8-c9d0-1234-efgh-i12345678901",
        "inventory_id": "d4e5f6a7-b8c9-0123-defg-h12345678901",
        "serial_number": "SN-001234",
        "status": "installed",
        "aircraft_id": "45",
        "installation_date": "2026-01-15",
        "expiration": "2027-12-22",
        "certificate_type": "EASA Form 1",
        "certificate_number": "F1-70017",
        "life_limit_hours": "500.00",
        "life_limit_cycles": null,
        "installed_aircraft_seconds": "14905800",
        "installed_aircraft_cycles": "10820",
        "used_seconds": "0",
        "used_cycles": "0"
      },
      "Inventory": {
        "id": "d4e5f6a7-b8c9-0123-defg-h12345678901",
        "deleted": false,
        "name": "Dry air vacuum pump",
        "part_number": "215CC",
        "ata_chapter": "37",
        "certification": "EASA Form 1"
      },
      "Aircraft": {
        "id": "45",
        "registration": "EC-ABC",
        "hours": "4560.50000",
        "landings": "11290",
        "log_reference": "1795472580"
      },
      "InventoryProvider": { "id": "f6a7b8c9-d0e1-2345-fghi-j12345678901", "name": "Aviation Parts Inc." }
    }
  ],
  "paginate": {
    "page": 1,
    "current": 1,
    "count": 1,
    "prevPage": false,
    "nextPage": false,
    "pageCount": 1,
    "order": "serial_number asc",
    "limit": 500
  }
}
```

Each `InventoryUnit` carries every unit field (see [View Unit](#view-unit)); the example is trimmed. `Aircraft` carries the aircraft's current logbook totals (`hours` decimal, `landings`, `log_reference` Unix time of the latest logbook entry). When the unit is not on an aircraft, or has no supplier, the `id` and other fields of `Aircraft` / `InventoryProvider` are `null`.

Units are ordered by serial number. The aircraft page in NEO calls this with `aircraft` and `status=installed` to list the installed parts, and computes each unit's life left from the aircraft's current hours and landings (see [Edit Unit](#edit-unit)).

---

## Unit Selectables

<mark style="color:blue;">`GET`</mark> `/maintenance/unit/selectables.json`

The unit status values and their labels, for building forms.

```json
{
  "partStatus": {
    "available": "Available",
    "ordered": "Ordered",
    "received": "Received",
    "installed": "Installed",
    "removed": "Removed",
    "overhauled": "Overhauled",
    "retired": "Retired"
  }
}
```

Only the statuses are returned. The condition values are listed in [Unit Condition](#unit-condition).

---

## View Unit

<mark style="color:blue;">`GET`</mark> `/maintenance/unit/view/{id}.json`

Retrieve full details for a single inventory unit, including its part, supplier, work order, change history and aircraft. The object is returned at the top level (no wrapper key). A deleted unit, a unit of a deleted part, or one of another company answers `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Unit UUID |

#### Response

```json
{
  "InventoryUnit": {
    "id": "e5f6a7b8-c9d0-1234-efgh-i12345678901",
    "workorder_id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
    "inventory_id": "d4e5f6a7-b8c9-0123-defg-h12345678901",
    "aircraft_id": "45",
    "base_id": "b1c2d3e4-f5a6-7890-bcde-f12345678901",
    "deleted": false,
    "status": "installed",
    "condition": "SV",
    "serial_number": "SN-001234",
    "batch_number": null,
    "lot_number": null,
    "certificate_type": "EASA Form 1",
    "certificate_number": "F1-70017",
    "certificate_date": "2024-01-10",
    "supplier_id": "f6a7b8c9-d0e1-2345-fghi-j12345678901",
    "alternate_part_numbers": null,
    "installation_date": "2024-01-15",
    "installed_aircraft_seconds": "16273800",
    "installed_aircraft_cycles": "11230",
    "used_seconds": "756000",
    "used_cycles": "0",
    "last_inspection_date": "2024-04-25",
    "next_due_inspection": "2024-10-25",
    "life_limit_cycles": null,
    "life_limit_hours": "500.00",
    "expiration": null,
    "remarks": null,
    "created": "1704067200",
    "modified": "1714003200"
  },
  "Inventory": {
    "id": "d4e5f6a7-b8c9-0123-defg-h12345678901",
    "deleted": false,
    "company_id": "c1d2e3f4-a5b6-7890-abcd-ef1234567890",
    "inventory_provider_id": "f6a7b8c9-d0e1-2345-fghi-j12345678901",
    "part_number": "CH48110-1",
    "name": "Oil filter",
    "mfr_name": "Champion Aerospace",
    "mfr_model": "CH48110-1",
    "category": "Engine",
    "approval_status": "Approved",
    "certification": "EASA Form 1",
    "ata_chapter": "79",
    "dimensions": null,
    "weight": null,
    "description": null,
    "created": "1704067200",
    "InventoryProvider": { "id": "f6a7b8c9-d0e1-2345-fghi-j12345678901", "name": "Aviation Parts Inc.", "...": "..." }
  },
  "Aircraft": {
    "id": "45",
    "registration": "EC-ABC",
    "active": true,
    "maintenance": "htime",
    "flight_count": "1200",
    "aircraft_model_id": "2009",
    "AircraftModel": {
      "name": "C172",
      "aircraft_manufacturer_id": "292",
      "AircraftManufacturer": { "name": "Cessna" }
    },
    "hours": "4560.50000",
    "landings": "11290",
    "log_reference": "1795472580"
  },
  "WorkOrder": {
    "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
    "job_id": "325cc0ef-2d93-4b9a-b160-0448b3e3b772",
    "n_id": "3",
    "sort_order": "1",
    "status": "completed",
    "name": "Replace vacuum pump",
    "ata": "37",
    "description": null,
    "time": "01:30",
    "user_id": "123",
    "supervisor_id": null,
    "signature_id": null,
    "created": "1714003200"
  },
  "InventoryProvider": { "id": "f6a7b8c9-d0e1-2345-fghi-j12345678901", "name": "Aviation Parts Inc." },
  "Base": { "id": "b1c2d3e4-f5a6-7890-bcde-f12345678901", "name": "Main base", "...": "..." },
  "InventoryChange": [
    {
      "id": "912",
      "user_id": "123",
      "action": "INSTALL",
      "model": "InventoryUnit",
      "foreign_key": "e5f6a7b8-c9d0-1234-efgh-i12345678901",
      "inventory_id": "d4e5f6a7-b8c9-0123-defg-h12345678901",
      "serial_number": "SN-001234",
      "aircraft_id": "45",
      "aircraft_seconds": "16273800",
      "aircraft_cycles": "11230",
      "created": "1714003200",
      "Aircraft": { "id": "45", "registration": "EC-ABC" },
      "User": {
        "id": "123",
        "UserDetail": { "name": "John", "surname": "Doe" }
      }
    }
  ]
}
```

`InventoryProvider` (top level) is the unit's own supplier; `Inventory.InventoryProvider` is the part's. A unit with no work order, aircraft, supplier or base returns those keys with every field `null`. `InventoryChange` lists this unit's history rows (the part's full history is on [View Inventory Part](inventory.md#view-inventory-part)); its `Aircraft` is `[]` when the row is not about an aircraft. `Aircraft.maintenance` is the aircraft's airframe hours clock (see [Aircraft → Clocks](aircraft.md#clocks)).

---

## Edit Unit

<mark style="color:green;">`POST`</mark> `/maintenance/unit/edit.json`

Create or update an inventory unit, or create several identical units at once.

**Several identical units.** Send `quantity` (1–200) with a new unit (no `InventoryUnit[id]`) to create that many copies with the same details — for parts held in numbers without individual serial numbers, such as spark plugs or oil filters. Each copy is its own unit, so it is fitted, removed and counted one at a time, and each gets its own `ADD` history row. Identical units carry no serial number: `serial_number` is ignored when `quantity` is more than 1. The units are created in one transaction (all or none). A `quantity` outside 1–200, or not a whole number, is rejected with `errors.quantity`. NEO shows such units folded into one "12 identical units" row on the part page.

`InventoryUnit[supplier_id]` must be one of the company's suppliers (404 otherwise). An `InventoryUnit[id]` that is not a unit of the company answers `404`, and so does an `inventory_id` that is not a live part of the company. A new unit without `inventory_id` answers `400 Missing inventory_id`; on an edit it is taken from the stored unit, so a partial update needs only `id` and the fields to change.

A unit is **installed** when its `status` is `installed` and it has an `aircraft_id`. Saving a unit records its life and its history automatically:

* **Installed** (not installed before, or moved to another aircraft): `installed_aircraft_seconds` / `installed_aircraft_cycles` are set to the aircraft's airframe time (whole seconds) and landings — at the end of `installation_date` when that date is in the past, otherwise now — unless you send them. An `INSTALL` history row is written with the aircraft and those figures.
* **Removed** (status changed from `installed`, aircraft cleared, or moved): the time and landings flown since installation are added to `used_seconds` / `used_cycles`, the installation snapshot is cleared, `aircraft_id` is cleared when the unit is no longer installed, and a `REMOVE` row is written with the aircraft's figures at removal.
* Any other save writes `ADD` (create) or `CNG` (edit).

Life used = `used_*` + (aircraft now − `installed_aircraft_*`) while installed. NEO shows it against `life_limit_hours` / `life_limit_cycles`.

#### Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| InventoryUnit[id] | string | no | Unit UUID (omit to create new) |
| InventoryUnit[inventory_id] | string | yes (create) | Parent inventory item UUID |
| InventoryUnit[base_id] | string | yes (create) | Base UUID |
| InventoryUnit[serial_number] | string | no | Serial number |
| InventoryUnit[alternate_part_numbers] | string | no | Alternate part numbers |
| InventoryUnit[status] | string | no | Unit status (see enumerations) |
| InventoryUnit[condition] | string | no | Unit condition (see enumerations) |
| InventoryUnit[aircraft_id] | number | no | Aircraft ID (set to install, clear to remove) |
| InventoryUnit[workorder_id] | string | no | Associated work order UUID |
| InventoryUnit[life_limit_cycles] | number | no | Life limit in cycles |
| InventoryUnit[life_limit_hours] | number | no | Life limit in hours |
| InventoryUnit[used_seconds] | number | no | Time used before the current installation, in whole seconds (earlier installations, or a used part) |
| InventoryUnit[used_cycles] | number | no | Cycles used before the current installation |
| InventoryUnit[installed_aircraft_seconds] | number | no | Aircraft airframe time at installation, in whole seconds. Empty = record automatically (or keep the stored value) |
| InventoryUnit[installed_aircraft_cycles] | number | no | Aircraft landings at installation. Empty = record automatically (or keep the stored value) |
| InventoryUnit[expiration] | string | no | Expiration date |
| InventoryUnit[installation_date] | string | no | Installation date |
| InventoryUnit[last_inspection_date] | string | no | Last inspection date |
| InventoryUnit[next_due_inspection] | string | no | Next due inspection date |
| InventoryUnit[remarks] | string | no | Remarks |
| InventoryUnit[supplier_id] | string | no | Supplier UUID (see [Suppliers](inventory.md#list-suppliers)) |
| InventoryUnit[batch_number] | string | no | Batch number |
| InventoryUnit[lot_number] | string | no | Lot number |
| InventoryUnit[certificate_type] | string | no | Release document type (see Selectables `certifications`) |
| InventoryUnit[certificate_number] | string | no | Release document number |
| InventoryUnit[certificate_date] | string | no | Release document date (`YYYY-MM-DD`) |
| quantity | number | no | New units only: how many identical units to create (1–200, default 1) |

#### Response

```json
{
  "result": {
    "InventoryUnit": {
      "id": "e5f6a7b8-c9d0-1234-efgh-i12345678901",
      "serial_number": "SN-001234",
      "status": "installed"
    }
  },
  "message": "Inventory item saved",
  "errors": null,
  "data": { ... },
  "created": 1,
  "ids": ["e5f6a7b8-c9d0-1234-efgh-i12345678901"]
}
```

`result` is the saved unit (the last one of a batch). `created` is the number of units created and `ids` their UUIDs (0 and empty on an edit). With `quantity=12` the message is `"12 units saved"`.

---

## Delete Unit

<mark style="color:green;">`POST`</mark> `/maintenance/unit/delete/{id}.json` (or `/maintenance/unit/delete.json` with `id` in the body). GET is refused (405).

Delete an inventory unit. Only user groups 1, 100, 105, 110 and 300 may delete. A unit of another company, or one already deleted, answers `404`. A unit that is installed on an aircraft or attached to a work order cannot be deleted (400): remove or detach it first. A `DEL` row is written to the part's history with the unit's serial number, and the unit's earlier history is kept.

#### Request

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | yes | Unit UUID, in the URL or as POST data |

#### Response

```json
{
  "result": true,
  "serial": {
    "InventoryUnit": {
      "id": "e5f6a7b8-c9d0-1234-efgh-i12345678901",
      "serial_number": "SN-001234"
    }
  }
}
```

---

## Attach Unit to Work Order

<mark style="color:green;">`POST`</mark> `/maintenance/unit/attach.json`

Attach an inventory unit to a work order. This installs the unit on the work order's aircraft.

Server-stamped fields on the unit (no need to send these):

- `workorder_id` → target work order
- `aircraft_id` → copied from `WorkOrder.Job.aircraft_id`
- `status` → `installed`
- `installation_date` → today (`YYYY-MM-DD`)
- `last_inspection_date` → now (`YYYY-MM-DD HH:MM:SS`)

#### Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | yes | Unit UUID |
| workorder | string | yes | Work order UUID |

#### Response

```json
{
  "result": true,
  "item": {
    "InventoryUnit": {
      "id": "e5f6a7b8-c9d0-1234-efgh-i12345678901",
      "serial_number": "SN-001234"
    }
  },
  "message": "Inventory item updated",
  "url": { "action": "view", "0": "e5f6a7b8-c9d0-1234-efgh-i12345678901" }
}
```

`item` is the unit as it was before the call (`id`, `serial_number`, `inventory_id`, `aircraft_id`, `workorder_id`, plus `Inventory`). A unit or work order of another company answers `404`; a missing `id` or `workorder`, `400`. `result` is `false` with `"Error saving the inventory item"` when the save is refused.

---

## Detach Unit from Work Order

<mark style="color:green;">`POST`</mark> `/maintenance/unit/detach.json`

Unlink an inventory unit from its work order. Reverses `attach()`.

Server-stamped fields on the unit:

- `workorder_id` → `null`
- `aircraft_id` → `null`
- `status` → `available`
- `installation_date` → `null`
- `last_inspection_date` → **unchanged** (reflects last physical inspection, not the work-order link)

#### Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | yes | Unit UUID |

#### Response

```json
{
  "result": true,
  "item": {
    "InventoryUnit": {
      "id": "e5f6a7b8-c9d0-1234-efgh-i12345678901",
      "serial_number": "SN-001234"
    }
  },
  "message": "Inventory item updated",
  "url": { "action": "view", "0": "e5f6a7b8-c9d0-1234-efgh-i12345678901" }
}
```

A missing `id` answers `400`; a unit of another company, `404`.

---

## Enumerations Reference

#### Unit Status

| Value | Description |
|-------|-------------|
| `available` | Available and ready for use or installation |
| `ordered` | Ordered but not yet received |
| `received` | Received, awaiting processing or inspection |
| `installed` | Installed on aircraft or system |
| `removed` | Removed from aircraft, may still be serviceable |
| `overhauled` | Fully inspected and restored to original specifications |
| `retired` | Permanently removed from service |

#### Unit Condition

| Value | Code | Description |
|-------|------|-------------|
| `NEW` | New | Brand-new, never used |
| `USED` | Used | Previously installed or operated |
| `SV` | Serviceable | Used but inspected, tested, and fit for use |
| `OH` | Overhauled | Fully disassembled, inspected, repaired, reassembled |
| `RP` | Repaired | Underwent repairs, now operational |
| `AR` | As Removed | Removed from aircraft, not yet inspected |
| `SCR` | Scrap | No longer serviceable, designated for disposal |
| `FN` | Factory New | New and directly from manufacturer |
| `EX` | Exchanged | Replaced through exchange program |
| `TS` | Tested | Undergone testing, confirmed operational |
| `MOD` | Modified | Altered or upgraded to meet new specifications |
| `UNS` | Unserviceable | Not fit for use without repairs or overhaul |
