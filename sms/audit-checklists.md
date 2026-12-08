---
description: >-
  Build a question bank and checklists of your own, apply them to an audit,
  answer each question with evidence, raise a finding from a question and see
  the result in the audit report.
audience: [managers, auditors]
plan: premium
---

# Audit checklists

{% embed url="https://youtu.be/kWRMRB7vzVQ" %}

An audit is carried out against questions written in advance, each testing a requirement and pointing at the part of your own manual or procedure that covers it. **Audit checklists** keep those questions in Flylogs: you write them once in a **question bank**, group them in **checklists** that carry your own revision label, and apply a checklist to an audit or an inspection. The auditor answers each question, attaches the evidence and, where something is wrong, raises a finding from that very question.

The questions, the requirements and the number of audits and inspections you carry out come from your own approved procedures: Flylogs only holds them. The checklists **support** your compliance monitoring; they do not make an operator compliant by themselves.

```mermaid
flowchart LR
    B["Question bank<br/>text, requirement, reference"] --> C["Checklist<br/>sections, numbers, revision"]
    C -->|"Apply checklist"| A["Audit or inspection<br/>its own copy of the questions"]
    B -->|"Add from bank"| A
    A -->|"Add question<br/>on the spot"| A
    A --> E["Answer, comment<br/>and evidence"]
    E -->|"Raise finding"| F["Finding<br/>linked to the question"]
    A --> R["Audit report<br/>checklist section"]
```

The audit tab bar has two tabs for them, next to **Areas**:

* **Questions**: the question bank.
* **Checklists**: your checklists and their editor.

Both are also readable by auditors and by the accountable manager; only audit managers change them (see [Who can do what](#who-can-do-what)). Requires the **Premium** or **Unlimited** plan.

## The question bank

**Safety > Audits > Questions** lists the questions your audits can draw on.

![The question bank](../.gitbook/assets/audit-checklists-bank.png)

Each question has:

| Field | Meaning |
| --- | --- |
| Question | What the auditor asks, for example "Is the list of instructors up to date and has it been sent to the authority?" |
| Requirement | The requirement this question tests, with its revision |
| Reference | Where your own manual or procedure covers it |
| Guidance | Optional note for the auditor: what to look at, what evidence to ask for |
| Area | Optional [audit area](audits.md#audit-areas). A finding raised from the question starts with this area |
| Status | **Active**, or **Archived** |

Use **New question** to add one. Search by text, requirement or reference, filter by area, and switch to **Archived only** to see the questions you retired. The list shows how many checklists use each question.

An **archived** question stays in the checklists that already hold it (flagged, until you remove it there), but cannot be added to a new checklist or added to an audit from the bank. Applying a checklist that still holds an archived question copies it into the audit.

### Changing a question

**Edit** changes the question in the bank. Every change is stored in the question's **Change history** with who made it, when, and the old and new value.

A question can be in several checklists. When you change its **wording** (the question, the requirement, the reference or the guidance) and checklists use it, Flylogs lists those checklists and asks you to confirm with **Save anyway**: the new wording shows in all of them straight away. Remember to update the revision label of a checklist if your approved checklist changes.

**Audits that already carried out the question are never changed.** An audit keeps the wording it was asked with, whatever happens to the bank afterwards.

## Checklists

**Safety > Audits > Checklists** lists your checklists with their revision, the number of questions and the date they were last updated. **New checklist** asks for a **name**, a **revision** (your own label, for example "Rev 3") and an optional description, and then opens the editor.

![The checklist editor](../.gitbook/assets/audit-checklists-checklist-editor.png)

In the editor:

* **Add from bank** picks questions from the bank, one or many. A question can be in a checklist only once.
* Group the questions in **sections** (for example the phases of your audit) and give each question a **number** such as `A.1`. A question not given a section appears under **No section**.
* Move questions, and whole sections, up and down, then **Save questions**. **Undo changes** drops what you have not saved.
* **Save details** changes the name, revision and description. **Archive** retires the checklist: it can no longer be applied to new audits, and audits that already used it keep their questions.

Changes to a checklist apply to the audits that use it **from now on**. Audits that already copied it keep their own questions.

## Applying a checklist to an audit

Open the audit: its **Checklist** card is where the questions live. While the audit is **planned, in progress or postponed**, managers can:

* **Apply checklist**: every question of the checklist is copied to the audit, after the questions it already has. The copy keeps the section and number of the checklist, and the name and revision of the checklist it came from. A checklist can be applied to an audit only once, and an archived or empty checklist cannot be applied.
* **Add question**: add one question **from the bank**, or **write one on the spot** (the requirement, reference and guidance are optional). A question added once the audit is in progress is marked **Added during the audit**.

The auditor who leads the audit, or is on its team, can also add questions from the bank or on the spot while the audit is not completed or cancelled.

![The checklist section of an audit](../.gitbook/assets/audit-checklists-audit-section.png)

Each question shows where it came from (**From a checklist**, **From the bank** or **Written on the spot**). The copy is the audit's own: the bank and the checklists can change afterwards without altering what this audit was asked.

### Arranging the questions

Managers change a question's section and number, and move questions up and down. The wording of a question copied from the bank or from a checklist cannot be changed on the audit: change it in the bank for next time. The auditor who wrote a question on the spot can reword it; managers can reword any question written on the spot. Rewording has the same window as adding questions: only while the audit is planned, in progress or postponed.

A manager can also **Save to bank** a question written on the spot, so it is available to your next checklists. It is added to the bank only: no checklist changes.

### Removing a question

A question can be removed only while it has **no answer and no comment, no evidence (no linked record and no file) and no finding**. An auditor can remove only the questions they added themselves.

## Answering

For each question the assigned auditor, or a manager, records:

* the **answer**: **Yes**, **No** or **N/A**, stored with who answered and when;
* a **comment**;
* the **evidence**.

The card shows how many questions are answered (**Answered 7 of 12**) and how many are Yes, No, N/A and unanswered.

Answers, comments, linked records, adding, removing and arranging questions, applying a checklist and saving a question to the bank are recorded in the audit's history under the name of the person who did it. Attaching or deleting a file is not. Changing an answer, a comment, a question, a link or the order of the questions **withdraws the approval of the report**, because the report prints them: approve it again before you issue it.

Completing an audit with unanswered questions shows a warning (**Complete with unanswered questions?**) but does not stop you: they print as *Not answered* in the report.

### Evidence

Under **Evidence** a question can have:

* **Files**: **Attach files** adds documents, photos or any other file to the question.
* **Linked records**: **Link record** attaches a record of your company as evidence. The link keeps the label it had when it was linked.

| Who | Can link |
| --- | --- |
| Audit managers who read every safety report | Safety reports, flights and documents |
| Audit managers who do not | Flights and documents |
| Assigned auditor | **Safety reports only**. For anything else, attach a file |

A link opens the record only for people who can open it. Flights and documents open for managers only; everyone else sees the label as plain text. A record that is no longer available shows as **No longer available**. Managers can remove any link; an auditor removes only the links they added.

## Raising a finding from a question

On a question answered **No**, or any time you find something worth recording, use **Raise finding**. Managers, and the auditor who leads the audit or is on its team, can raise a finding from a question; a cancelled audit cannot get findings. The new-finding form opens on that audit with the question's **area** and **requirement** filled in and a notice that it will be linked to the question. Complete it and save: the finding is linked to the question, the question lists its findings, and the finding shows the question block. See [Raised from a question](audit-findings.md#raised-from-a-question).

![A finding raised from a question](../.gitbook/assets/audit-checklists-finding-from-question.png)

## What the report prints

The audit report (and the inspection report) has a **Checklist** section after the assessments by area: the checklists applied with the revision used, the counts (**Answered 7 of 12 · Yes · No · N/A**), then one table per section with the number, the question with its requirement and reference, the answer, the comment, the evidence (how many items, and the labels of the linked records) and the findings raised from it. Questions not answered print as *Not answered*.

![The checklist section of the audit report PDF](../.gitbook/assets/audit-checklists-report-pdf.png)

An audit without questions prints no checklist section. Reports issued before this release stay as they were issued.

## Who can do what

| Who | Question bank and checklists | The questions of an audit |
| --- | --- | --- |
| **Audit managers**: Company Administrators, Operations Managers and the user types switched on under **Who can manage audits** in [Settings → Permissions](../company-management/company-settings/permissions.md#safety-and-compliance-permissions). Unless you change it, that is the Compliance & Safety Manager | Create and change questions and checklists, archive, see the change history | Apply checklists, add questions from the bank or on the spot, answer, comment, attach files, link flights and documents, and safety reports when they also read every safety report, arrange, remove, save to the bank, raise findings from a question and reword the ones written on the spot. Not on a cancelled audit; apply, add and reword only while the audit is planned, in progress or postponed |
| **Auditor** (user group 250) assigned to the audit as lead or team | Read only | Add questions, answer, comment, attach files, link **safety reports**, reword and remove the questions they added, remove the links they added, raise findings from a question. While the audit is planned, in progress or postponed |
| Other auditors and the **accountable manager** | Read only | Read only. They see the questions, answers, evidence and findings |
| **Finding owner** (any group) | No access | No access to the audit. On their own finding they see the question it was raised from (wording, requirement, reference, answer and comment), but not its evidence |
| Everyone else | No access | No access |

* A **cancelled** audit is read-only for everyone.
* Files attached to a question are visible to managers, auditors and the accountable manager only.
* Requires the **Premium** or **Unlimited** plan. On other plans the pages show the usual "disabled on your subscription" message. Files already attached stay readable after a downgrade; nothing new can be written.

## API

See [Audits API](../API/audits.md#audit-questions-and-checklists).
