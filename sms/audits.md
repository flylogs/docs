---
description: >-
  Plan a risk-based audit programme, record internal and authority audits with
  the auditor's independence and competence, attach results and assess each
  area for compliance and effectiveness.
audience: [managers, auditors]
plan: premium
---

# Audit programme

{% embed url="https://youtu.be/a1L2WyZRk1Q" %}

**Safety > Audits** is where you plan and record the audits of your organisation: your own **internal audits** (compliance monitoring), your **inspections** and the audits carried out by your **competent authority**. It is built for any type of operation (AOC, SPO, ATO, CAMO or general aviation) and **supports** your compliance monitoring and safety assurance activities. It does not make an operator compliant by itself: it keeps the plan, the evidence, the findings and the decisions in one place so you can show them.

From the programme to a closed finding:

```mermaid
flowchart TD
    A["Audit areas<br/>criticality and frequency"] --> P["Audit programme<br/>the plan of the year"]
    P --> AU["Audit or inspection<br/>Planned, In progress, Completed"]
    AU --> AS["Assessment<br/>of each area"]
    AS -->|"Non-compliance found"| F["Finding<br/>owner and deadlines"]
    AU -->|"Add finding"| F
    F --> CA["Corrective actions<br/>marked done by their owners"]
    CA --> V["Actions verified<br/>as effective"]
    V --> C["Finding closed<br/>by you or the authority"]
    AU --> R["Audit report<br/>approved and issued"]
    AU -.->|"A completed internal audit<br/>sets the next due date"| A
```

The Safety menu has one **Audits** entry. The audit pages share a tab bar at the top:

* **Programme** (this page): the yearly plan, the audited areas' coverage and the audits themselves.
* **Findings** ([Audit findings](audit-findings.md)): every finding tracked to closure, with root cause, corrective actions and authority decisions.
* **My findings** ([My findings](audit-findings.md#my-findings)): the findings you own. Every user except auditors has this tab.
* **Areas** ([Audit areas](#audit-areas)): the processes you audit and how often.
* **Questions** and **Checklists** ([Audit checklists](audit-checklists.md)): the question bank and the checklists you apply to audits.
* **Management reviews** ([Management review](management-review.md)): the management audit report and the accountable manager's review of it.
* **Settings** ([Audit settings](#audit-settings), managers only): the classifications, deadlines and references that make the tool match your own procedures.

Managers and auditors land on **Programme** when they open **Safety > Audits**. Everyone else lands on **My findings** and only sees that tab.

![Audit programme page](../.gitbook/assets/audits-programme.png)

## What is company configuration

Audit frequencies, finding classifications and finding deadlines are **company configuration**. Flylogs proposes sensible defaults so you can start quickly, but they are **not ICAO values** and not a regulatory requirement: you set them to match your own procedures, your approval and what your authority has agreed with you. Nothing in the audit tools assumes, for example, an annual authority audit; if your authority decides the frequency of its own audits, you simply plan them when they happen.

## Who can do what

| Who | Programme, areas, audits and settings |
| --- | --- |
| **Audit managers**: Company Administrators, Operations Managers and the user types switched on under **Who can manage audits** in [Settings → Permissions](../company-management/company-settings/permissions.md#safety-and-compliance-permissions). Unless you change it, that is the Compliance & Safety Manager | Full: set up areas and settings, plan, record and complete audits, enter assessments, approve and issue reports, record findings (also on behalf of external auditors) |
| **Accountable manager** (the user chosen in Audit settings, any group) | **Read-only** on the programme, areas, audits and issued documents. Records the [management review](management-review.md) |
| **Auditor** (user group 250) | **Read-only** on the programme, areas, every audit, findings, management reviews, attached files and issued PDFs. On an audit they **lead or are on the team of**, while it is not completed or cancelled, they also record their own work: see [When the auditor records the audit](#when-the-auditor-records-the-audit) |
| Finding owner (any group) | No access to the programme or to audits. Sees their own [findings](audit-findings.md#what-a-finding-owner-sees) only |
| Everyone else | No access |

* Requires the **Premium** or **Unlimited** plan. On other plans the pages show the usual "disabled on your subscription" message. Files already attached stay readable after a downgrade; nothing new can be written.
* On this page, *managers* means the audit managers of the first row. Managing audits and managing safety are two separate permissions, so a company can give them to different user types.
* You can still use **external auditors without an account**: a manager enters the external auditor's name as lead auditor, records their findings (raised by = the auditor's name) and attaches their report.
* An auditor who has an **Auditor** account (user group 250) can record the audit themselves once you name them as lead auditor or team auditor.
* The **accountable manager** opens **Safety > Audits** like everyone else. If they are not a manager or an auditor, it opens on **My findings**, and the programme tabs are not shown to them there. They reach the programme and the review from the notification they receive when a management report is issued, or by the address of the page.

## Audit areas

**Safety > Audits > Areas** lists the processes you audit, as a tree: an **area** can have one level of **sub-areas** (for example *Operational control* with *Flight planning* below it).

![Audit areas tree](../.gitbook/assets/audits-areas.png)

Each area has:

| Field | Meaning |
| --- | --- |
| Name and description | Free text |
| Applicable requirements | The regulations or standards that apply to this area, as free text |
| Safety report department | Optional link to a department of your safety reports. It lets the programme use the hazards of that department as a planning input and lets you filter by department |
| Safety criticality | Low, medium or high: how critical the process is for safety |
| Audit frequency | 1, 2, 3, 6, 12 or 24 months |
| Active | A retired area stays in the history but is never reported as overdue |

### Area templates

You do not have to type your areas one by one. **Templates** (managers only, also offered when the list is empty) adds a ready-made set of areas for your kind of organisation in one click:

| Template | For |
| --- | --- |
| Air operator (AOC) | Commercial air transport: management system, flight operations (operational control, flight planning and fuel, performance, mass and balance), crew training and checking, flight and duty time, ground operations, dangerous goods, security, continuing airworthiness, records, emergency response, contracted activities |
| Specialised operations (SPO) | Aerial work: risk assessments and SOPs, task specialists, operational control, crew training, flight and duty time, aircraft and special equipment |
| Training organisation (ATO) | Flight schools: training programmes (theoretical knowledge, flight training), instructors and examiners, student records, training aircraft and simulators, aerodromes and operating sites |
| Continuing airworthiness (CAMO) | Exposition, maintenance programme, airworthiness directives, defects and deferrals, maintenance planning and records, airworthiness reviews, personnel, contracted maintenance |
| Maintenance organisation (Part-145) | Facilities, certifying staff, tools, components, maintenance data, production planning, performance of maintenance (critical tasks), certification of maintenance, records |
| General starter list | The 12 common operator areas, all of medium criticality |

![Area templates](../.gitbook/assets/audits-area-templates.png)

Pick a template to see its areas before adding them. Each area comes with:

* its **sub-areas**, where the template has them (for example *Operational control* under *Flight operations*);
* a **safety criticality**, and the **suggested frequency** for it (high every 3 months, medium every 6, low every 12), so no reason is needed;
* example **applicable requirements**. They are **EASA references**, given as examples: replace them with your own regulations and manuals.

Area names are added in the language you use Flylogs in. A template **never adds a name you already have**, at any level, so you can add a second template later, or the same one again, without duplicates: areas already in your list show as *Already in your list* and are skipped. Sub-areas of a template area you already have are added under your existing area. Templates are examples, not requirements: rename, re-rate, retire or [delete](#deleting-an-area) whatever does not apply to your approval. Like any new area, nothing is written to the change history when a template adds it.

### Deleting an area

A manager can delete an area that nothing uses yet, for example areas added from a template you do not want. Open the area with its edit button and press **Delete**, then confirm. Deleting an area also deletes its sub-areas, and it cannot be undone.

**Delete** only appears while the area is unused: no audit, assessment, finding, checklist item or question refers to it or to any of its sub-areas. Once an area has been used, it is part of your audit records and can no longer be deleted. Untick **Active** instead: a retired area stays in the history but is never reported as overdue.

![Deleting an unused audit area](../.gitbook/assets/audit-area-delete.png)

### Risk-based frequency

Next to the frequency you choose, the area shows a **suggested frequency** and the reasons behind it, so your decision and its justification sit next to the evidence. The suggestion supports your planning and is **never applied automatically**.

How the suggestion is worked out:

1. It starts from the criticality: **high every 3 months, medium every 6, low every 12**.
2. It moves **one step more frequent** (steps are 1, 2, 3, 6, 12, 24 months) when any of these applies:
   * the last completed internal audit of the area concluded *non-compliance found* or *meets requirements, not effective*;
   * the area has **open non-compliance findings**;
   * the area has **repeat findings** raised in the last 24 months;
   * the mapped safety report department has **high-risk hazards** in the [hazard log](hazard-log.md).
3. Otherwise it moves **one step less frequent** after **two consecutive** internal audits concluded *meets requirements, effective*, with no open non-compliance findings.

The reasons are listed on the area, for example "Medium criticality: starting point is every 6 months" and "Open non-compliance findings".

![Area form with the suggested frequency and reason](../.gitbook/assets/audits-area-edit.png)

### Changing frequency or criticality needs a reason

A manager must write a **reason** when:

* the **frequency** or the **criticality** of an area changes, or
* a new area is saved with a frequency that **differs from the suggestion**.

Every change is stored with who made it, when, the old and new value and the reason, in the append-only **Change history** of the area.

![Area change history](../.gitbook/assets/audits-area-history.png)

### Next due date

The next due date of an area is the date of its **last completed internal audit** plus its frequency. Only **completed internal audits** reset it: authority audits and [inspections](#inspections) never do. An active area that has never been audited, or whose due date has passed, is **overdue**. Managers receive a reminder 30 days before the due date.

## The programme page

**Safety > Audits > Programme** opens the programme of one year (year selector at the top).

![Audit programme: the year at a glance and the audits of the year](../.gitbook/assets/audits-programme.png)

* **The year at a glance**: a timeline from January to December with one marker per audit at its planned date, coloured by status (green completed, blue planned, amber postponed, grey cancelled), and a line for today. Above it, the number of audits in each status. A planned audit whose date has passed gets a red ring. Click a marker to open the audit.
* **Audits of the year**: internal audits, inspections and authority audits by planned date, with kind, areas, lead auditor, status and the findings by classification. A planned date that has passed while the audit is still planned shows in red. An audit that was postponed shows its new date with the date it was originally planned, so the postponement stays visible, also when it was postponed out of the year. Cancelled audits are dimmed.
* **Area coverage**: for each area its criticality, chosen frequency, suggested frequency, last conclusion, open findings and next due date, with overdue areas flagged. A non-compliance shows in red, and a conclusion of *not effective* or *improvement opportunity* in amber. The last conclusion comes from the latest completed internal audit that assessed the area. If that audit has several assessments for the area, the worst conclusion is shown.
* **Procedures and notes**: the audit procedure, the reporting procedure and the follow-up and corrective action procedure, picked from your [document library](../documents/document-library.md) in Audit settings, plus free programme notes.
* **Issue programme PDF**: see [Issued documents](#issued-documents-and-versions).

## Audits

Use **New audit** to plan one. The plan and the executed audit are the same record, so the audit keeps its identity from planning to report. Each audit gets a number of the form `AU-YYYY-NNN`, and each inspection one of the form `IN-YYYY-NNN`.

| Field | Meaning |
| --- | --- |
| Kind | **Internal**, **Inspection** or **Authority**. For an authority audit also the authority's name |
| Title, scope, criteria | What is audited, how far, and against what |
| Requirements and revision | The applicable requirements and the edition or revision audited against |
| Methodology | A procedure from your document library and/or a note |
| Planned date, start and end date | Dates of the plan and of the audit as carried out |
| Areas | One or more audit areas covered |
| Lead auditor | A user, or a free-text name for an external auditor |
| Team auditors (users) | Other users on the audit team. An **Auditor**-role user chosen here, or as lead auditor, records the audit themselves (see below) |
| Other team members | Free text, for team members without an account |

### Inspections

The audit programme also holds **inspections**, as a third kind next to internal and authority audits. Part-ORA keeps the two apart. GM3 ORA.GEN.200(a)(6) defines an *audit* as "a systematic, independent and documented process for obtaining evidence and evaluating it objectively to determine the extent to which requirements are complied with", and an *inspection* as "an independent documented conformity evaluation by observation and judgement accompanied as appropriate by measurement, testing or gauging, in order to verify compliance with applicable requirements". AMC1 ORA.GEN.200(a)(6)(3)(6) asks for independence for "audits and inspections". How many audits and inspections you carry out, and how, comes from your own approved manual: Flylogs does not set it.

![The new audit form with the kind set to Inspection](../.gitbook/assets/audits-inspection-new-audit.png)

An inspection is recorded exactly like an internal audit: team, auditor independence and competence, assessments by area, findings, auditor verification of the findings they raised, report approval and report PDF. What differs:

* **Number.** `IN-YYYY-NNN`, in its own series. A finding of an inspection is numbered `IN-YYYY-NNN-N`.
* **Programme.** The kind shows in the programme table, and the programme counts planned and completed inspections apart from audits.
* **Area coverage.** An area shows **Last inspection** with its date, next to *Last audit*. An inspection **never changes the next due date** of an area and does not feed its suggested frequency or last conclusion: only completed internal audits do. There are no inspection frequencies, due dates or reminders.
* **Report.** The PDF is titled **Inspection report** and its type reads **Internal inspection**.
* **Findings.** An inspection's findings follow the internal rules (no authority stages or decisions), and the findings list can be filtered by **Inspection**.

![Last inspection on the area coverage](../.gitbook/assets/audits-inspection-coverage.png)

![An inspection in the programme](../.gitbook/assets/audits-inspection-programme.png)

#### Changing between audit and inspection

An audit that was filed as an internal audit but was really an inspection (or the other way round) can be corrected with **Edit** and the **Kind** field:

* Managers only, at **any status except cancelled**. Auditors never change the kind, not even of an audit they conduct.
* A **reason** is required. The field and a reminder appear as soon as you switch between audit and inspection.
* The record gets a **new number** of the other series, and its findings are **renumbered** with the new prefix. The **old number is retired**: it is never given to another record. Issued PDFs keep the number they were issued with.
* The **approval of the report is withdrawn**, as its title and number change. Approve it again.
* The audit's **History** card records the old and new number, how many findings were renumbered and the reason, and the header shows **Previously** followed by every earlier number, so you can still find the record by its old reference.
* The last-audit date of the areas follows at once, since an inspection no longer counts as an audit.
* An authority audit with findings at an authority stage (action plan submitted or accepted, awaiting or recorded authority closure, or an accepted action plan decision) cannot leave authority until they are closed or moved.

![History card of an audit reclassified as an inspection](../.gitbook/assets/audits-inspection-history.png)

Switching between internal and authority works as before, with no reason and no new number.

![Changing an audit to an inspection: reason and hint](../.gitbook/assets/audits-inspection-change-kind.png)

### Checklists

An audit or inspection can carry the questions of your own [checklists](audit-checklists.md): apply a checklist, add questions from the bank or write them on the spot, answer each one with evidence, and raise findings from them. The checklist is printed in the audit report. The **Questions** and **Checklists** tabs of the audit pages hold the question bank and the checklists.

### Status

An audit moves **Planned > In progress > Completed**.

At the top of the audit page, a progress bar shows where the audit stands: **Planned**, **In progress**, **Completed**, **Approved** and **Report issued**, each step done with its date. The ringed step is where the audit is now or what it waits for, for example the approval once the audit is completed. Below it are the lead auditor and team, the areas and the number of findings. The report approval and the history of the audit are at the side on a wide screen, and below the audit on a smaller one.

* **Postpone** moves the planned date. A new date and a **reason** are required. The first planned date is kept as *Originally planned*, and the audit shows as *Postponed* until it starts.
* **Cancel** needs a reason and can be done until the audit is completed.
* A cancelled audit cannot be changed.

### Auditor independence and competence

Every audit, internal or authority, records:

* a **declaration that the auditor(s) are independent** of the activity audited (a checkbox plus a statement, for example that they are not responsible for the activity), and
* the **competence and qualification** of the auditor(s): qualifications, training and experience. Attach certificates to the audit files.

For an **authority audit** you can instead tick *Authority inspector: not applicable*. The option is not offered on an internal audit.

When the audit has more than one auditor, write one paragraph per auditor in each field. Both fields open tall enough to show all their text and grow as you type, so an inspector reads the whole declaration without scrolling inside the box. The long text fields across the audit pages (scope, criteria, area and question texts, assessment notes, findings and decisions) behave the same way.

![An audit: progress, details and auditor declaration](../.gitbook/assets/audits-audit-view.png)

![Auditor declaration with one paragraph per auditor](../.gitbook/assets/audits-auditor-declaration.png)

### Results and files

The **Results** field is free text for the audit report. Under **Result files** attach the audit report, the authority's letter or evidence, as many files as you need. Files are stored with the audit and are visible to managers, the accountable manager and auditors only, never to finding owners. Managers can add and remove any file. The auditor conducting the audit can add files and remove only the files they added.

### When the auditor records the audit

{% embed url="https://youtu.be/aRF3A7idlfA" %}

An internal auditor who must stay independent of the SMS can get an **Auditor** account (user group 250): they read the safety reports, the Hazard Log, safety actions and the Safety Assurance dashboard, but cannot change any of them. To let them carry out an audit, name them as **lead auditor** or tick them under **Team auditors (users)** in the audit's form.

While that audit is **planned, in progress or postponed**, the auditor sees a banner at the top of the audit and can:

* record the **independence and competence declaration**;
* fill in the **assessments by area** and their conclusions;
* write the **results** and add **result files** (and remove the files they added themselves);
* **raise findings** on the audit, from **Add finding** or from the prompt after a *non-compliant* assessment, and correct the findings they raised while they are still **Open**.

![An auditor recording the audit they lead](../.gitbook/assets/audits-auditor-conducts.png)

A finding raised by the auditor records them as *raised by*. They do not choose the owner or the dates: the **owner**, the **action plan due** and the **target** date are set by a manager, as are the status, corrective actions and authority decisions.

![Raising a finding as the auditor](../.gitbook/assets/audits-auditor-finding.png)

After the audit, the auditor who raised a finding of an internal audit also **verifies its corrective actions and closes it**, so the manager who owns the actions never verifies them: see [Independent verification by the auditor](audit-findings.md#independent-verification-by-the-auditor).

Everything else stays with your managers: the audit's title, scope, dates, areas and team, starting, completing, postponing or cancelling it, approving and issuing the report. On audits they are not assigned to, and once the audit is completed or cancelled, the auditor is read-only again. Everything they record appears in the audit's and the finding's history under their name.

![Choosing the audit team](../.gitbook/assets/audits-team-users.png)

### Assessments by area

For every audited area (and optionally a specific process within it) a manager records an **assessment**. It answers six questions with *Yes*, *Partially*, *No* or *N/A*, so you assess both compliance and **effectiveness** (a procedure can be followed and still fail to control the risk):

1. Documented
2. Followed
3. Understood
4. Achieves its purpose
5. Risk controls effective
6. Corrective actions effective

and ends with a **conclusion**:

| Conclusion | Meaning |
| --- | --- |
| Meets requirements, effective | Compliance and effectiveness both satisfactory |
| Meets requirements, not effective | The procedure is followed but does not control the risk |
| Non-compliance found | A requirement is not met |
| Improvement opportunity | No non-compliance, but room to improve |
| Not applicable | Nothing to conclude |

An assessment is **not a finding**: you decide whether to raise one. Flylogs only prompts you: a *non-compliance found* conclusion offers **Create finding**, and *meets requirements, not effective* offers to link or raise a hazard and to trigger a risk reassessment (see [risk links](audit-findings.md#links-to-risk-management)). The latest conclusion also feeds the suggested frequency of the area.

![Assessments by area](../.gitbook/assets/audits-assessments.png)

### Approving the report

Once the audit is **completed**, a manager can **approve the report**. Approval needs:

* the audit to be completed, and
* the **independence declaration confirmed** and the **competence field filled in** (not needed for an authority audit marked *not applicable*).

Approval is **cleared automatically** if the audit is changed afterwards (including its areas, assessments or status), or if one of its findings is added, changed or moves to another status (the report includes its findings), so an approved report always matches what was approved. The audit's history records each of these. Approve it again after a correction.

### Issued documents and versions

Documents you send to the authority or keep as the record of a period are issued as PDFs:

| Document | Where | Needs |
| --- | --- | --- |
| Programme PDF | Programme tab | Nothing |
| Audit report PDF | Audit page | The audit report approved |
| Corrective action response and decision proposal PDFs | [Finding page](audit-findings.md#documents-for-the-authority) | Nothing |
| Management report PDF | [Management review](management-review.md) | A management review |

The flow is the same everywhere:

1. **Preview** shows exactly what would be issued now. Nothing is stored.
2. **Issue** stores the next **version** with a snapshot of the data and its PDF. An optional note can say why this version was issued.
3. Issued versions are listed in a **Versions** panel and can be downloaded at any time.

An issued version is **immutable**: it is never changed or deleted, not even its PDF, and it reproduces exactly what was issued even if the audit, the finding or the area is edited afterwards. To change the content, issue a new version. The PDF carries the company logo, the company date format and time zone, and a footer with the document kind, version, who issued it and when.

![Issued versions of an audit report](../.gitbook/assets/audits-audit-versions.png)

Flylogs does not send documents to the authority: download the issued PDF and send it yourself.

## Audit settings

**Safety > Audits > Settings** (managers only) holds the configuration of the audit tools.

![Audit settings](../.gitbook/assets/audits-settings.png)

* **Finding classifications**: a set of classes with a name, a rank (critical, major, minor or observation, which drives colours and indicators), whether it is a **non-compliance** (observations are not), and the default number of days to submit the corrective action plan and to implement it. Flylogs creates an editable starter set the first time a manager opens the audit pages (until then auditors see the classifications as not configured yet): *Level 1* (critical, action plan due immediately), *Level 2* (major, 90 days to implement) and *Observation*. These are **your company defaults, not ICAO values**: change the names and deadlines to match your own procedures. A deadline left empty is set per finding. A classification that findings already use is **deactivated** instead of removed.
* **Accountable manager**: the active user who can read all audit data and records the [management review](management-review.md). Any group except auditors.
* **Procedure documents**: the audit procedure, the reporting procedure and the follow-up and corrective action procedure, chosen from the document library and shown on the programme page and on the programme PDF.
* **Programme notes**: anything else that describes your audit programme.

## Notifications

* Company Administrators, Operations Managers and the user types that manage audits are reminded **30 days before** the next due date of an active area.
* Finding owners and managers receive the reminders described in [Audit findings](audit-findings.md#notifications).

## Safety Assurance dashboard

The **Audits and findings** section of the Assurance tab summarises the programme. See [Safety Assurance dashboard](safety-assurance.md#audits-and-findings).

## API

See [Audits API](../API/audits.md).
