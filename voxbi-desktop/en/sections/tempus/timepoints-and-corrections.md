---
title: Timepoints and corrections
manual: voxbi-desktop
section: tempus
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [timepoint, clock in, correction, add timepoint, travel time, cancel request, corrections history]
legal: []
locale: en
---

## Review your timepoints

Voxbi records a timepoint each time you change your status, as [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status) shows.

1. In the sidebar, select **Tempus** (the clock icon). Tempus opens on the tab you used last, **Overview** at first.
2. In the tabs at the top, select **Timepoints**. Your timepoints show by week, newest day first, or **No timepoints recorded** if there are none.
3. Select a day header to open or close that day. Your newest day starts open.
4. Read your worked time at the right end of the day header. A day with no time worked and no required time shows **No working time expected**.
5. Optional: For other dates, select the date range button, right of **Search**. Select a preset such as **This week**, or a first and last day in the two calendars, then close the panel.
6. Optional: To find an entry, type a status, time, comment or location in **Search**.
7. Optional: If a row shows a pin icon at its right side, select it to see the place on Google Maps.

Use the date range button (1), the filter menu (2), **Add** (3) and, on the row you point to, **Correct** (4).

![The Timepoints tab: date range button, filter menu, Add, and Correct on a row, numbered 1 to 4](images/timepoints-and-corrections-f1-timepoints-tab.svg)

Related: [Add a timepoint](#add-a-timepoint), [Ask for a correction](#ask-for-a-correction), [Tempus is missing from the sidebar](#tempus-is-missing-from-the-sidebar), [Check your worked hours](hours-and-overtime.md#check-your-worked-hours).

## Add a timepoint

1. On the **Timepoints** tab, select **Add** (the plus icon) in the toolbar. The **Add timepoint** form opens.
2. In **Status**, select the status you forgot to set.
3. In **Date** and **Time**, set when it happened. Both start at the current date and time.
4. Optional: In **Location (optional)**, select where you were.
5. Optional: In **Reason for correction**, tell your validator for this kind of request why you add it. **My validators** on the **Overview** tab names them once your administrator sets them.
6. Optional: In **New comment**, type a comment for the timepoint.
7. Select **Add timepoint** at the bottom of the form. It turns on once **Status** has a value.

The form closes, and the day shows the new row with **Pending** until your validator decides. Your worked time leaves the row out until it is accepted.

Related: [Check or cancel a correction request](#check-or-cancel-a-correction-request), [Could not add status or Could not submit correction](#could-not-add-status-or-could-not-submit-correction).

## Add travel time

**Add travel time** shows in the toolbar only when travel time is on for your account.

1. On the **Timepoints** tab, point to **Add travel time**, left of **Add**, to read the minutes it adds.
2. For today, select **Add travel time** and stop here. For another day, select the calendar icon at its right end.
3. In **Add travel time for another day**, select the day. Future days and days with no working time expected cannot be selected.
4. Optional: In **Comment**, type a note.
5. Select **Add travel time**.

A green message shows the minutes added, and the day gets a new timepoint.

Related: [Add travel time is dimmed or missing](#add-travel-time-is-dimmed-or-missing), [Ask for time off](request-time-off.md#ask-for-time-off).

## Ask for a correction

1. On the **Timepoints** tab, point to a row without **Pending** and select **Correct** at its right end. Or right-click the row and select **Request correction**.
2. In **Request correction**, keep **Change time or status** to fix the row, or select **Remove status** to delete it.
3. For a change, select the new status beside the time under **Current timepoint**, or change **Date**, **Time**, **Location (optional)** or **New comment**.
4. Optional: In **Reason for correction**, tell your validator for this kind of request why. **My validators** on the **Overview** tab names them once your administrator sets them.
5. Select **Submit correction**.

After you submit, **Pending** marks the row until your validator decides. Your worked time stays as it was until the correction is accepted.

Related: [Check or cancel a correction request](#check-or-cancel-a-correction-request), [Add a timepoint](#add-a-timepoint).

## Check or cancel a correction request

1. On the **Timepoints** tab, open the filter menu (it reads **All**), right of the date range. Select **Pending** for waiting requests, or **Corrected** for every row with a request.
2. To see a request, select the history icon (a clock with a counterclockwise arrow) at the right side of its row. A panel opens with its decision: **Pending**, **Accepted**, **Rejected** or **Canceled**.
3. To change or withdraw a pending request, select the red **Cancel request** at the bottom of the panel. **Cancel correction** opens.
4. Select **Yes**. **Pending** disappears, and you can ask for a new correction.

Check the history icon on the row (1), and in the panel the decision (2), your reason (3) and **Cancel request** (4).

![The history icon on a row and the panel of its pending request: the Pending badge, the reason and Cancel request, numbered 1 to 4](images/timepoints-and-corrections-f2-correction-popover.svg)

To see your requests by month with their decisions, select **Corrections history** in the toolbar.

Related: [Ask for a correction](#ask-for-a-correction), [Add a timepoint](#add-a-timepoint).

## Troubleshooting

### Tempus is missing from the sidebar

**Tempus** shows only when your account is linked to Tempus.

1. Ask your administrator to link your account to Tempus.

### Could not add status or Could not submit correction

Voxbi shows this red message in the form when the time is more than 30 days back.

1. Select **Cancel**.
2. Ask your administrator to add or correct the timepoint.

### Days are missing after you pick dates

Voxbi loads at most 100 days. For a longer range it shows only the days it loaded before, or **No timepoints match your search**.

1. With the date range button, pick 100 days or fewer.

### Add travel time is dimmed or missing

If it is dimmed, you used today's travel time, and pointing to it shows "Travel time already used for today". If it is missing, travel time is off for your account.

1. For a past day, select the calendar icon at the right end of **Add travel time**.
2. If the button is missing, ask your administrator to turn travel time on.
