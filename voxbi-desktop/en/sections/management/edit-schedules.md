---
title: Plan your team's schedule
manual: voxbi-desktop
section: management
roles: [validator]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [edit schedule, rota, roster, plan shifts, assign employee, slot, multi-assign, assignment conflict, send schedule, add schedule]
legal: []
locale: en
---

> [!NOTE]
> These tasks need the right to manage schedules and **Tempus version** set to `v2`. To set it, select the gear icon in the top bar, then **Experimental**.

## Assign an employee to a slot

A slot is a block of time on the [schedule](glossary:tempus-schedule).

1. In the sidebar, select **Calendar**.
2. In the side panel, open the menu below **New request**, then select **Schedule** (1). The week grid and the **Manage** list (3) open. If the side panel has no **Manage** list, select the three-dot icon above the grid.
3. Optional: For another schedule, choose its name in the menu above **Manage** (2). Before a schedule is chosen, that menu reads **Select a schedule**.
4. Optional: For another week, select the left or right arrow above the grid. If one day shows as a timeline, select the week icon at the right of the bar above it.
5. Select an empty slot (4), a dashed cell with a plus sign that [Add a slot](#add-a-slot) creates. The **Assign employee** dialog opens.
6. In **Employee**, choose the person.
7. Optional: Select **Apply to all future occurrences**.
8. Select **Save**. The person's tile appears in the slot.

The view menu (1) reads **Schedule**. Under the calendar, the schedule menu (2) sits above the **Manage** list (3), and an empty slot shows a plus sign (4).

![The Schedule view: the view menu (1), the schedule menu (2), the Manage list (3) and an empty slot with a plus sign (4).](images/edit-schedules-manage-panel.svg)

Related: [Handle an assignment conflict](#handle-an-assignment-conflict), [Send the schedule](#send-the-schedule).

## Change or remove an assignment

1. Open the week, as in [steps 1 to 4 above](#assign-an-employee-to-a-slot).
2. Select the person's tile. The **Edit assignment** dialog opens.
3. Change **Employee**, **Comment**, **Start time** or **End time**.
4. Select **Save**. The tile changes in the grid.

To remove the person from this day, select **Remove assignment** in the dialog, then **Delete**.

Related: [Assign an employee to a slot](#assign-an-employee-to-a-slot).

## Assign several slots at once

1. Open the week, as in [steps 1 to 4 above](#assign-an-employee-to-a-slot).
2. In the **Manage** list, select **Multi-assign**. A bar with **Clear** and **Assign** appears above the grid.
3. Select each empty slot to assign. A check mark appears in each slot you pick.
4. In the bar, select **Assign**. The **Assign employee** dialog lists your slots.
5. In **Employee**, choose the person.
6. Optional: Select **Apply to all future occurrences** where a slot shows it.
7. Select **Save**. When every slot saves, the tiles appear and Multi-assign turns off.

A slot that already has a person cannot be picked.

Related: [Handle an assignment conflict](#handle-an-assignment-conflict).

## Handle an assignment conflict

A save that clashes with another entry or a holiday opens **Assignment conflict**. In Multi-assign, one question covers every clash, and **Cancel** keeps your picks.

1. Select **Assign anyway** to keep this person despite the clash, or **Cancel** to save only the slots without a clash.
2. If a **Schedule warning** appears, read it within 5 seconds. Its save went through.
3. If it says dates were skipped and you need them, ask your administrator to renew the person's contract or work shift. A warning about an overlap or approved time off needs no action.

Related: [Check a person's attendance and absences](team.md#check-their-absences-and-balance), [View your calendar and who is off](../calendar/view-your-calendar.md#see-who-is-off-or-working-from-home).

## Send the schedule

The emails cover the week on screen. Only the people assigned in it get an email with their shifts.

1. Open the week to send, as in [steps 1 to 4 above](#assign-an-employee-to-a-slot).
2. In the **Manage** list, select **Send schedule**. Voxbi sends at once, with no question.
3. Read the **Schedule sent** notice.

Related: [Assign an employee to a slot](#assign-an-employee-to-a-slot).

## Add a slot

1. Open the week, as in [steps 1 to 4 above](#assign-an-employee-to-a-slot).
2. In the **Manage** list, select **Add slot**, or drag over free rows of one day. The **Add slot** dialog opens.
3. In **Start time** (1), pick the hour, then the minutes. It offers only times inside the hours of the [schedule](glossary:tempus-schedule), in 5-minute steps.
4. In **End time** (1), pick the hour, then the minutes.
5. Optional: Change how the slot repeats, as in steps 1 to 4 of [Repeat a slot](#repeat-a-slot). By default it repeats **Weekly** on **Mon** to **Fri**.
6. Select **Save**. The slot appears on each of its days.

**Start time** and **End time** (1), **Recurrence** (2), **Days** (3) and the dates (4) are numbered in the picture.

![The Add slot dialog at its defaults: Start time and End time (1), Recurrence (2), Days (3), Start date and End date (4).](images/edit-schedules-add-slot-dialog.svg)

Related: [Repeat a slot](#repeat-a-slot), [You do not see Add slot](#you-do-not-see-add-slot).

## Repeat a slot

1. In the **Add slot** dialog, in **Recurrence** (2), select **One-time**, **Daily**, **Weekly** or **Custom days**. **Weekly** and **Custom days** both repeat every week on the days you select.
2. Select the slot's days in **Days** (3), which enables only the days of the [schedule](glossary:tempus-schedule) and is hidden for **One-time**. **Daily** takes exactly one day.
3. In **Start date** (4), choose the first day. A date before today becomes today.
4. Optional: In **End date** (4), choose the last day.
5. Select **Save**. The slot appears in the grid on its days.

Related: [Add a slot](#add-a-slot), [Edit or delete a slot](#edit-or-delete-a-slot).

## Edit or delete a slot

> [!WARNING]
> **Delete slot** removes the slot and all its assignments. It deletes at once in the **Assign employee** and **Edit assignment** dialogs, and asks first in **Edit slot**.

1. Open the week, as in [steps 1 to 4 above](#assign-an-employee-to-a-slot).
2. Right-click the slot or its tile, then select **Edit slot**. The **Edit slot** dialog opens.
3. Change **Start time**, **End time** or **Days**.
4. Select **Save**. The slot flashes once in the grid with its new times.
5. To delete the slot instead, select **Delete slot**, then **Delete**.

Related: [Add a slot](#add-a-slot).

## Add a schedule

1. Open **Schedule**, as in [steps 1 and 2 above](#assign-an-employee-to-a-slot).
2. In the **Manage** list, select **Add schedule**.
3. In **Name**, type a name.
4. Under **Scope**, select **Departments** or **Employees**, then pick them.
5. Optional: In **Days**, change the days it runs. **Mon** to **Fri** are on when the dialog opens.
6. Optional: In **Day start** and **Day end**, change the hours its slots can use. The dialog opens with 08:00 and 18:00.
7. Select **Save**. The grid opens on the new schedule.

**Edit schedule** in the same list adds **Active** and **Delete schedule**. A [schedule](glossary:tempus-schedule) with **Active** cleared stays in the menu and its grid.

Related: [Add a slot](#add-a-slot).

## Troubleshooting

### You do not see Add slot

**Add slot** needs the right to manage [schedules](glossary:tempus-schedule) and a selected schedule.

1. If one day shows as a timeline, select the week icon at the right of the bar above it.
2. If the side panel has no **Manage** list, select the three-dot icon above the grid.
3. If no schedule is selected, choose one in **Select a schedule**.
4. If **Add slot** is still missing, ask your administrator for the right to manage schedules.

### Saving fails with "You do not have permission to change this schedule"

The person or the schedule is outside the people you may manage.

1. Choose a person you may manage, or ask your administrator to let you manage this person or schedule.

### After Assign in Multi-assign, some slots stay empty

Voxbi refused those slots and showed no message.

1. Assign each of those slots on its own. A refused save then shows its reason.
