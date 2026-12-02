---
audience: [developers]
plan: api
---

# Usage

The usage of Flylogs API requires acceptance of our [Terms and conditions](https://www.flylogs.com/static/legal).\
Questions about the API can be sent to [our support team](https://www.flylogs.com/home/contact).

**NOTES ABOUT THE API USAGE:**

* API access requires a paid plan: it is included in Unlimited and is a paid add-on on Club Essentials and Premium. It is not available on the Free plan.
* A Company Administrator activates it once, under **Company Settings → API** (see [API settings](../company-management/company-settings/api.md)). On Unlimited it is switched on with one click; on Club Essentials and Premium it is paid online and enabled as soon as the payment succeeds.
* If the company moves to the Free plan, API access is paused: requests are answered with `402` until the company is back on a paid plan. Keys are kept and work again unchanged.
* Integrations authenticate with an **API key**, created by a Company Administrator or Operations Manager under **Company Settings → API**. A key is bound to a Flylogs user (a company manager up to Human Resources Manager), and the access to features and functions depends on that user's role and the company's plan.
* Every API request requires an `Authorization: Bearer <api-key>` header. API keys begin with `flk_` and are long-lived — there is no login step. See [Authentication](authentication.md).
* A key remains valid until it is **revoked** by an administrator, or until its optional **expiry** date passes. The full key is shown only once, at creation.
* Use the API with care: cache responses and avoid unnecessary polling. Requests may be throttled (`429`), and Flylogs may suspend API access for a company whose traffic harms the service.

**The API reference is also available in the [help site](https://neo.flylogs.com/help/article/view/API/description.md) of the NEO app.**
