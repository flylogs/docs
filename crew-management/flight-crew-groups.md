---
description: Group your flight crew by class, intake or role, and name the instructors of each group
audience: [managers]
---

# Flight crew groups

A flight crew group is a named list of people of your company: a class, an intake, the instructors, the crew of one base. You create as many groups as you need, and a person can be in several.

Groups save you from picking people one by one. With a group you can:

* [enrol a whole class](../training-courses/student-management.md#enrolling-new-students) in a training course,
* [send a message](messaging-system.md) to all its members,
* [request a custom form](../company-management/custom-forms.md) from all its members,
* filter the Flight Crew list and the **Trainings → Students** list,
* download its members as a spreadsheet,
* and give its **instructors** the training records of its members.

**Who can use this:** Company Administrators, Operations Managers, Compliance & Safety Managers and Human Resources Managers find **Flight Crew Groups** under **Flight Crew** in the main menu. Groups are available on every plan. The training records that a group's instructors see need the Premium or Unlimited plan, like [trainings](../training-courses/training-basics.md) themselves.

<figure><img src="../.gitbook/assets/flight-crew-groups-list-instructor.png" alt="The Flight Crew Groups page with six groups. The group Private Pilot class, January 2027 shows its description and the line Instructors: Jason Whitaker under its name"><figcaption>The groups of a company. A group with instructors shows their names under its own</figcaption></figure>

### Create or change a group

1. Open **Flight Crew → Flight Crew Groups**.
2. Click **New Group**. To change a group, click its row or its pencil.
3. Type the **Group Name**. Flylogs picks a colour from the name, and you can choose another one. The description and the start and end dates are optional.
4. Under **Flight Crew In Group**, tick the members. The search box above the list finds a person by name.
5. Under **Instructors**, tick the people who instruct this group. You can leave it empty.
6. Click **Create**, or **Save** on a group you are changing.

<figure><img src="../.gitbook/assets/flight-crew-group-form-instructors.png" alt="The Edit Group window with the group name, colour, description, dates, four members ticked under Flight Crew In Group and Jason Whitaker ticked under Instructors"><figcaption>A group with four members and one instructor</figcaption></figure>

The green spreadsheet icon on a row downloads the members of that group. The bin deletes the group. Deleting a group does not delete its members: they only stop being in that group.

### Instructors of a group

The **Instructors** field names the people who instruct a group. **They see the training records of the group's members**: the members appear in their **Trainings → Students** list, and they can open each member's training record and training report.

* The field offers the active users of your company with a user type from Company Administrator down to Theory Knowledge Instructor. Captains, Pilots, Student Pilots, Cabin Crew, Auditors and Mechanics cannot be the instructor of a group.
* An instructor does not have to be a member of the group, and a group can have several instructors.
* You can tick **yourself** as an instructor only when your user type is switched on under **Who can see all students**. Otherwise your own name is not saved: ask someone who sees every student to name you. An instructor who is already named stays named when they save the group.
* The members of the group are the instructor's **own students**, together with the students they supervise. See [Which students a person sees](../company-management/company-settings/permissions.md#which-students-a-person-sees).
* An instructor whose account is deactivated, or whose user type changes to Captain or below, no longer sees the members through the group. They stay ticked in the field until you untick them.

Naming an instructor does not make them the teacher of a class or the supervisor of a student, and it does not change what they see in the Flight Crew list, in pilot profiles or in flights.

{% hint style="info" %}
With the starting settings, Flight Instructors and every user type above them see all students, so naming the instructors of a group shows them nothing new. It matters once your company switches a user type off under **Who can see all students** in [Settings → Permissions](../company-management/company-settings/permissions.md#trainings-permissions): from then on, those people see the students they supervise and the members of the groups they instruct. Theory Knowledge Instructors see the members of their groups in addition to the students of the courses they teach.
{% endhint %}
