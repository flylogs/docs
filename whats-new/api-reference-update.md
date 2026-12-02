---
audience: [managers]
---

# Updated: the API reference covers every endpoint your integrations can call

**December 2026** · API

The [Flylogs API](../API/README.md) reference has been reviewed endpoint by endpoint against the current API. If you connect your own systems to Flylogs with an API key, every page now matches what the API returns today.

***

### What changed

* **Every page is in the menu.** Aircraft reports, maintenance jobs and plans, work orders, inventory, mass & balance, refuelings, flight types, bases, airports, events, bills, pilot groups, currency items, hazard suggestions, uploads and API keys are now listed under **API** in the side menu, next to the pages that were already there.
* **New endpoints documented.** Among others: flight authorizations, flight links and monthly and annual totals; the schedule board feed, availability, booking history, publishing and the FTL forecast; trainings lessons, missions, subjects, exams and requirements; documents, news, messages, uploads and NOTAMs.
* **Who can call each endpoint.** Each page says which roles, plans and company settings an endpoint needs, and what each role sees.
* **Real response shapes.** Examples show what the API sends today: numbers as strings, yes/no values as `true`/`false`, times as Unix seconds where the API uses them, and responses without a wrapper key where the API sends none.
* **One place per resource.** The older duplicate pages under `API/reference/` are gone. Their old links now open the matching page.

***

See the [API description](../API/description.md), [Authentication](../API/authentication.md) and [API settings](../company-management/company-settings/api.md) to get started.
