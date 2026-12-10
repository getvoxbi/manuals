---
title: Edit schedules
manual: voxbi-desktop
section: tempus
roles: [validator]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [edit schedule, rota, roster, plan shifts, assign employee, slot, double-booked, send schedule]
legal: []
locale: en
---

## Assign an employee to a slot

A slot is a block of time on the schedule, repeated on the days you choose.

HR must give you the right to change schedules for chosen people or departments (your team).

You can assign only team members with a contract and a work shift that day (HR records, not shown here). If the day has no slot yet, [add a slot](#add-a-slot-to-a-schedule) first.

1. In the sidebar, select Tempus (a clock icon), then the Schedules tab at the top (a calendar with a pencil).
2. Choose your team's schedule in the list at the top left, then the week with the arrows beside **Today**.
3. Select an empty slot (a dashed cell with a +) on the day you want.

   ![The Assign employee dialog with Tom Reuter chosen: Employee (1), Apply to all future occurrences (2), Auto-assign (3)](images/edit-schedules-assign-dialog.svg)

4. In **Employee** (1), choose the person. Until you do, Save does nothing.
5. Optional: In **Comment**, type a note.
6. Optional: To also assign every later day of this slot, select **Apply to all future occurrences** (2). When it is cleared, only this day changes.
7. Select **Save**. The person's tile appears in the slot.

Instead of steps 4 to 7, select **Auto-assign** (3) to save at once whoever on this schedule has no clash and the fewest assignments. If it says "No eligible employee found", choose the person yourself (steps 4 to 7).

**Delete slot** in this dialog deletes the slot in every week, without asking.

To change an assignment later, right-click its tile:

- **Edit assignment**: change the person, comment or that day's times, then select **Save**.
- **Change employee**: select a name in the list beside the menu; this saves that day at once.
- **Remove assignment**: removes the person from that day at once.

Related: [Handle an assignment conflict](#handle-an-assignment-conflict), [Send the schedule to your team](#send-the-schedule-to-your-team).

## Handle an assignment conflict

If the person already works at that time on any schedule, or has approved time off that day, saving opens **Assignment conflict**. It does not say which of the two it found.

1. Select **Cancel** to save nothing, then [check the person's leave](team.md#check-an-employees-leave-and-home-office) and try again. Or select **Assign anyway** to save; with Apply to all future occurrences selected, it covers every day.
2. After Assign anyway, a **Schedule warning** says whether the person is now double-booked or scheduled during time off, and from which date. It closes after 5 seconds and is not kept; to undo a day, [remove the assignment](#assign-an-employee-to-a-slot).

Related: [Assign an employee to a slot](#assign-an-employee-to-a-slot).

## Send the schedule to your team

Each person with shifts in the week on screen, Monday to Sunday, gets one email with their shifts as a PDF. Assigning emails nobody, and other weeks need their own send.

1. Go to the week you want to send.
2. At the top right of the tab, select **Send schedule** (the paper-plane icon). The emails go out with no confirmation.
3. Read the **Schedule sent** notice: it counts the people and shifts covered, and the people skipped for no email address or schedule emails turned off.

Related: [Assign an employee to a slot](#assign-an-employee-to-a-slot).

## Add a slot to a schedule

1. Open the schedule and the week, as in steps 1 and 2 of [Assign an employee to a slot](#assign-an-employee-to-a-slot).
2. At the top right, select **Add slot**, or drag down over free rows of one day.

   ![The Add slot dialog at its defaults, 08:00 to 12:00, weekly, Mon to Fri: times (1), Recurrence (2), Days (3), dates (4)](images/edit-schedules-slot-dialog.svg)

3. In **Start time** and **End time** (1), pick hours and minutes that match a time printed down the left of the calendar.
4. In **Recurrence** (2), **Days** (3) and the dates (4), set how the slot repeats. [Repeat a slot](#repeat-a-slot) explains each choice.
5. Select **Save**. The slot appears as a dashed cell with a + on each of its days.

Related: [Assign an employee to a slot](#assign-an-employee-to-a-slot), [You do not see Add slot](#you-do-not-see-add-slot).

## Repeat a slot

Choose how the slot repeats when you add it: Edit slot cannot change it later.

1. In the Add slot dialog, in **Recurrence**, choose **One-time** for the start date only, or **Daily** for every day the calendar shows. **Weekly** and **Custom days** work the same: every week on the days you select.
2. In **Days** (not shown for **One-time**), select the days; for **Daily**, select exactly one, and any one will do. Otherwise Save does nothing.
3. In **Start date**, choose the first day. A date before today is moved to today.
4. Optional: In **End date**, choose the last day.
5. Select **Save**.

Related: [Add a slot to a schedule](#add-a-slot-to-a-schedule), [Edit or delete a slot](#edit-or-delete-a-slot).

## Edit or delete a slot

A change to a slot applies to every week it appears in, past weeks included. For one person on one day, use [Edit assignment](#assign-an-employee-to-a-slot) instead.

Edit slot saves only the times and the days. For the recurrence or the dates, delete the slot and add a new one; its assignments are lost.

1. Right-click the slot, then select **Edit slot**.
2. Change **Start time**, **End time** or **Days**.
3. Select **Save**.

> [!WARNING]
> **Delete slot** removes the slot and every assignment on it, in every week. From the right-click menu and the assignment dialogs it acts at once; only the Edit slot dialog asks first.

To delete a slot, right-click it, then select **Delete slot**.

Related: [Repeat a slot](#repeat-a-slot), [Add a slot to a schedule](#add-a-slot-to-a-schedule).

## Troubleshooting

### You do not see Add slot

You do not have the right to change schedules. Ask HR for it.

### Saving fails with "You do not have permission to change this schedule"

The person or the schedule is outside your team. The Employee list does not mark who is on it.

1. Ask HR who is on your team, or to add the person.
2. Assign someone on your team.

### Saving fails with "no active contract" or "no active work shift"

The person has no active contract or work shift on that date. Assign anyway cannot override this.

Choose another person, or ask HR to renew the contract or add a work shift.

### Saving fails with "Time must align with the configured slot duration"

The time is not one of those printed down the left of the calendar. Choose one of them, or drag over the rows.
