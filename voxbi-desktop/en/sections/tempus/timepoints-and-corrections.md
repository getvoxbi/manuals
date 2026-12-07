---
title: Timepoints and corrections
manual: voxbi-desktop
section: tempus
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [timepoint, clock in, correction, change status, add timepoint, travel time, locked period, cancel request]
legal: []
locale: en
---

## Review your timepoints

A new timepoint starts each time you change your status. For how, see [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status).

1. In the sidebar, select **Tempus** (the clock icon), then select the **Timepoints** tab.
2. Find the day, newest first, and select its day header to open it.
3. Read your worked time at the end of the day header.
4. Optional: To see older days, select the range button (it shows two dates) and pick the first and last day, at most 100 days.
5. Optional: To find an entry, type a status, time, comment or location in **Search**.

Use the range button (1), Add travel time (2), Add (3) and, when you point to a row, Correct (4).

![The Timepoints tab: range button, Add travel time, Add and Correct, numbered 1 to 4](images/timepoints-and-corrections-f1-timepoints-tab.svg)

Related: [Add a timepoint](#add-a-timepoint), [Ask for a correction](#ask-for-a-correction), [Check your worked hours](hours-and-overtime.md#check-your-worked-hours).

## Add a timepoint

Use this when you forgot to change your status, for example back to Available after lunch. Your validators, the people who approve your Tempus requests, must accept it: **My validators** on the **Overview** tab lists them.

1. On the **Timepoints** tab, select **Add** (the plus button).
2. In **Status**, select the status you should have set.
3. In **Date** and **Time**, set when it happened.
4. Optional: In **Location (optional)**, select where you were.
5. Optional: In **Reason for correction**, tell your validator why you add it.
6. Optional: In **New comment**, type a comment for the timepoint.
7. Select **Add timepoint**.

The new entry is marked Pending in its day. Your worked time leaves it out until a validator accepts it, and you get an email with the decision.

Related: [Check or cancel a correction request](#check-or-cancel-a-correction-request), [Could not add status or Could not submit correction](#could-not-add-status-or-could-not-submit-correction).

## Add travel time

If your toolbar has no **Add travel time** button, travel time is not set up for your account: ask HR.

1. On the **Timepoints** tab, point to **Add travel time** to read how many minutes it adds.
2. For today, select **Add travel time** and go to step 6: the app does not ask you to confirm. For another day, select the calendar icon next to it.
3. In the calendar, select the day. You cannot select future days or days with no working time expected, such as holidays and absence days.
4. Optional: In **Comment**, type a note.
5. Select **Add travel time**.
6. Check the message that appears. It names the minutes added.

If the button is dimmed and its tooltip says **Travel time already used for today**, use the calendar icon for other days. For any other message, ask HR.

Related: [Ask for a correction](#ask-for-a-correction). For absence days, see [Ask for time off](request-time-off.md#ask-for-time-off).

## Ask for a correction

Use this when a timepoint has the wrong time or status, or should not be there.

1. On the **Timepoints** tab, point to the row and select **Correct**. Or right-click the row and select **Request correction**.
2. Select **Change time or status** or **Remove status**.
3. Change what is wrong: the status list beside the time under **Current timepoint**, **Date**, **Time**, **Location (optional)** or **New comment**. Skip this step for a removal.
4. Optional: In **Reason for correction**, tell your validator why.
5. Select **Submit correction**.

The row shows **Pending** until a validator decides, and your worked time stays as it was. An accepted correction changes the timepoint itself.

Shortcut for the same request: right-click the row and select **Change status** and the new status, or **Delete status**. Type a reason in **Reason for correction**, then select **Confirm**.

On a day whose header shows **Locked period** after the date, the row shows **Add comment** instead of **Correct**. To change the time, ask HR.

Related: [Check or cancel a correction request](#check-or-cancel-a-correction-request), [Add a timepoint](#add-a-timepoint).

## Check or cancel a correction request

1. On the **Timepoints** tab, open the filter menu (it reads **All**). Select **Pending** for requests still waiting, or **Corrected** for every row you asked to change.
2. Select the marker icon in the row (a briefcase with a clock) to see your request and its decision: **Pending**, **Accepted**, **Rejected** or **Canceled**.

   Check the marker icon (1), the decision (2), your reason (3) and the cancel button (4).

   ![The popover of a pending request: Lunch changed to Available, the Pending badge, the reason and Cancel request, numbered 1 to 4](images/timepoints-and-corrections-f2-correction-popover.svg)

3. Select **Cancel request**.
4. In **Cancel correction**, select **Yes**. The row no longer shows **Pending**.

To change a pending request, cancel it and ask again. To see past requests and their decisions, select **Corrections history** in the toolbar, next to the filter menu, and pick a date range.

Related: [Ask for a correction](#ask-for-a-correction), [Add a timepoint](#add-a-timepoint).

## Troubleshooting

### Could not add status or Could not submit correction

The message shows in red in the form, above **Cancel**. The time is too far back to change yourself.

1. Close the form with **Cancel**.
2. Ask HR to add or correct the timepoint.

### The list does not change after you pick dates

The range is longer than 100 days, and the list keeps the old dates. Pick a shorter range.
