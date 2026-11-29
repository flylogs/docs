---
audience: [managers, auditors]
plan: premium
---

# New: Inspections in the audit programme

**November 2026** · Safety

The audit programme now has **inspections** as a third kind, next to internal audits and authority audits. An inspection has its own number, shows in the programme and in the area coverage, and does not reset an area's audit due date. Audits and inspections filed under the wrong kind can be corrected.

***

### Why we built it

Part-ORA keeps audit and inspection apart. GM3 ORA.GEN.200(a)(6) defines an *audit* as "a systematic, independent and documented process for obtaining evidence and evaluating it objectively to determine the extent to which requirements are complied with" and an *inspection* as "an independent documented conformity evaluation by observation and judgement accompanied as appropriate by measurement, testing or gauging, in order to verify compliance with applicable requirements". Until now an inspection had to be recorded as an internal audit, which wrongly reset the audit due date of the area, or kept outside Flylogs.

***

### How it works

* **A kind of its own.** In **New audit**, choose **Inspection** under **Kind**. It is numbered **IN-YYYY-NNN**, and its findings **IN-YYYY-NNN-N**.

<figure><img src="../.gitbook/assets/audits-inspection-new-audit.png" alt=""><figcaption><p>Planning an inspection.</p></figcaption></figure>

* **Recorded like an internal audit.** Team, independence and competence, assessments by area, findings, auditor verification of the findings they raised, report approval and the report PDF, titled **Inspection report**.
* **Last inspection per area.** The area coverage shows the date of the **last inspection** next to the last audit. Inspections never move the next due date, and your frequencies are not affected.

<figure><img src="../.gitbook/assets/audits-inspection-coverage.png" alt=""><figcaption><p>Last inspection and last audit on the area coverage.</p></figcaption></figure>

* **Correct the kind.** Managers can change an audit into an inspection, or the other way round, at any status except cancelled. A reason is required. The record gets a new number, its findings are renumbered, the old number is never reused, the report approval is withdrawn and the change history records it all. Auditors never change the kind.

<figure><img src="../.gitbook/assets/audits-inspection-change-kind.png" alt=""><figcaption><p>Changing an audit into an inspection needs a reason.</p></figcaption></figure>

How many audits and inspections you carry out comes from your own approved procedures: Flylogs only records them.

Available to managers on the **Premium** and **Unlimited** plans. In the API, `kind` accepts `inspection` on `audits/add.json` and `audits/edit/{id}.json`, with a `reason` when crossing between audit and inspection.

[Manual →](../sms/audits.md#inspections)
