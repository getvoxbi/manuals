---
title: Check and fix your clock-ins
manual: voxbi-desktop
section: attendance
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [timepoint, clock in, clock-in, correction, add timepoint, withdraw correction, travel time, attendance]
legal: []
locale: en
---

> [!NOTE]
> **Attendance** is off by default. To turn it on, select the gear icon in the top bar, then **Experimental**, and set **Tempus version** to `v2`.

## See your clock-ins

**Attendance** shows in the sidebar only when your administrator has set you up for time and attendance.

1. In the sidebar, select **Attendance**. The content area lists your weeks between the two dates in the bar above them, newest first.
2. Find the week by its header (1). The header shows the week number, the dates, and your worked hours.
3. Under the week, find the day. Only days with timepoints or pending corrections show, newest first.
4. Read the rows of the day. Each row shows the time and the status, and consecutive rows at one location sit under one band that names the location.
5. Optional: To close or open a day, select the small arrow at the left end of its header (2).
6. Optional: If a row shows several status icons after the time, select them to show each timepoint of that minute.
7. Optional: For older weeks, select the left arrow (4) in the date bar above the weeks.

The week header (1) shows the week number, the dates and your worked hours. The day header (2) closes or opens the day, and the row under the pointer (3) shows **Correct**. The left arrow (4) in the date bar opens an older period.

![Attendance page: date bar with arrows, 12-01 to 12-31, Current period, the pencil-note and plus icons, then Week 51 and Week 50 with days, numbered 1 to 4](images/timepoints-and-corrections-week-days.svg)

Related: [Request a correction](#request-a-correction), [Check your hours and decide on overtime](hours-and-overtime.md#check-your-worked-hours), [Attendance is missing from the sidebar](#attendance-is-missing-from-the-sidebar).

## Request a correction

1. Point to the row and select **Correct** (3), or right-click the row and select **Request correction**.
2. In the **Request correction** form, keep **Change time or status**, or select **Remove status** to delete the timepoint.
3. For a change, set the new **Status**, **Date**, **Time** or **Location (optional)**. The fields start with the values of the row.
4. Optional: In **New comment**, type a comment for the timepoint.
5. Optional: In **Reason for correction**, type why you need the change.
6. Select **Submit correction** at the bottom of the form. The correction shows under its day with **Waiting**, and **Corrections** shows the decision later.

Other right-click entries, such as **Change time** or **Delete status**, open a shorter form with **Reason for correction**. To change only the time, drag the row up or down, and the form opens with the new time when you release it.

**Correct locations** in the header of one of your days opens a form that gives the timepoints you tick one new location, in one request.

Related: [Withdraw a correction](#withdraw-a-correction), [There is no Correct button](#there-is-no-correct-button), [Approve or reject requests](../management/validations.md#approve-or-reject-a-request).

## Add a timepoint

1. In the date bar, select **Add timepoint** (the plus icon).
2. In **Status**, select the status you forgot from your status changer, and for a clock-out a status that is not paid. **Add timepoint** at the bottom of the form turns on once you do.
3. Check **Date** and **Time**, which start at today and the current time. To set the current time again, select **Now**.
4. Optional: In **Location (optional)**, select where you were.
5. Optional: In **Reason for correction**, type why you add it.
6. Select **Add timepoint** at the bottom of the form. The form closes, and the timepoint shows under its day with **Waiting**.

By default, **Lunch** and **Stop** are not paid, and your administrator can change this.

Related: [Check your corrections](#check-your-corrections), [You cannot pick the date](#you-cannot-pick-the-date).

## Check your corrections

1. In the date bar, select **Corrections** (the pencil-note icon), left of **Add timepoint**. A number on it counts your pending corrections.
2. Read what waits for a decision under **Pending corrections**, which shows while a correction is pending.
3. Below, read your decided corrections of this year by month, each marked **Accepted**, **Rejected** or **Canceled**. With none, the panel shows "No corrections found".
4. Optional: Select the date at the top of a card to open its week.
5. Optional: Read a day with a pending correction. Its rows show the change, and its header shows the difference in worked time.
6. Optional: To compare one pending correction, select **Verify** left of **Waiting**. **Before** and **After** show the change.

After a decision, the row shows a pencil-note icon. Select it to read the details of the correction.

Related: [Withdraw a correction](#withdraw-a-correction), [Request a correction](#request-a-correction).

## Withdraw a correction

You can withdraw only a pending correction.

1. Find the correction under its day, on the line (1) with **Waiting**, or as a card under **Pending corrections** in **Corrections**.
2. Select the x (2) at the right end of the line or card. Voxbi withdraws it without asking.

A pending correction shows on its line (1) with **Changed**, **Verify** and **Waiting**. The x (2) at the right end withdraws it.

![Friday 12-11 with one pending correction: Lunch at 12:30 marked Changed, with Verify, Waiting and an x at the right end, numbered 1 and 2](images/timepoints-and-corrections-pending-line.svg)

Related: [Check your corrections](#check-your-corrections), [Request a correction](#request-a-correction).

## Add travel time

**Travel time** shows only when travel time is on for your account, on your days up to today in the weeks **Attendance** opens with. Those weeks cover the dates over which your company adds up your current overtime, or the current month until your administrator sets such dates.

1. Select **Travel time** at the right end of the day header. A calendar opens with that day selected.
2. Optional: To credit another day, select it in the calendar. Days after today and days without required work cannot be selected.
3. Optional: In the comment field, type a note.
4. Select **Add travel time**. The message "Travel time added" shows the minutes and the day.

Related: [Travel time is missing or refused](#travel-time-is-missing-or-refused), [Check your hours and decide on overtime](hours-and-overtime.md#check-your-worked-hours).

## Troubleshooting

### Attendance is missing from the sidebar

1. If the sidebar shows **Tempus**, set **Tempus version** to `v2` in **Experimental**.
2. Otherwise, ask your administrator to set you up for time and attendance.

### There is no Correct button

**Correct** shows only while you point to a row, and not on a day with a pending correction.

1. Point to the row.
2. If the row shows several status icons, select them, then point to the timepoint you need.
3. If the day has a pending correction, withdraw it first.

### Could not add status or Could not submit correction

The form shows this message when Voxbi cannot save the request.

1. Select **Corrections** and look for the same request under **Pending corrections**.
2. If it is not there, ask your administrator to make the change.

### You cannot pick the date

In **Add timepoint**, **Date** offers recent days up to today, not older ones.

1. For an older day, ask your administrator.

### Travel time is missing or refused

**Travel time** shows only when travel time is on for your account, and leaves today once today's travel time is used.

1. If the button is missing, or a red message says "Travel time is not configured for your account", ask your administrator to turn it on.
