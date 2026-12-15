---
title: Approve or reject requests
manual: voxbi-desktop
section: management
roles: [validator]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [approve leave, reject request, approve absence, approve home office, approve correction, validator, pending requests, approval, requests, management]
legal: []
locale: en
---

> [!NOTE]
> **Management** shows in the sidebar only if your account records working time in Voxbi and your administrator made you a validator. By default, the sidebar shows the previous **Tempus** page instead. To switch, select the gear icon at the right end of the top bar, then **Experimental**. Set **Tempus version** to `v2`.

## Approve or reject a request

1. In the sidebar, select **Management**. While requests wait for you, the panel left of the team calendar shows **Requests**, grouped by person.
2. Under the person's name, find the card and read its dates and note. A line "Also off" or "Also home office" names colleagues booked the same way on those days.
3. To approve, select the check icon (1) in the top-right corner of the card. It approves at once, without a confirmation.
4. To reject instead, select the cross icon (1) right of the check. A form titled **Reject this request?** opens.
5. Optional: In **Reason (optional)**, type a reason of up to 500 characters.
6. In the form, select **Reject**.

The card leaves the list, and a message reads **Request approved** or **Request rejected**. A chime plays, at most once every 2 minutes, unless **Action sounds** is set to **None**.

The check and cross icons of a card sit at its top-right corner (1).

![The Requests panel with Léa Martin's three cards and Tom Reuter's one, and the check and cross icons of the absence card marked 1.](images/validations-requests-queue.svg)

Related: [Find the requests waiting for you](#find-the-requests-waiting-for-you), [How your turn to decide works](#how-your-turn-to-decide-works).

## Find the requests waiting for you

1. In the sidebar, read the number on **Management**. It counts each absence request, each correction and each home office day that waits for you.
2. Select **Management**. While requests wait, the panel left of the team calendar opens on **Requests**.
3. If the panel shows another view, open the menu at the top of the panel and select **Requests**.
4. Read the groups. Each group starts with a person's name, and the person with the most cards comes first.
5. Read the cards. An absence card names its type, such as **Illness**, and its dates.
6. Read a home office card.
7. Read a correction card. It shows its day and **Change**, **Addition** or **Removal** with the status and time, or the old and the new location.

With nothing waiting, the panel opens on **Employees**, and **Requests** reads **All caught up**.

Related: [Check a person's attendance and absences](team.md#check-their-absences-and-balance), [Request time off](../calendar/request-time-off.md#ask-for-time-off), [Request home office days](../calendar/home-office.md#request-days).

## Approve or reject all requests from one person

1. In **Requests**, find the person's group. With 2 or more cards you can decide now, a check icon and a cross icon show at the right end of the group header.
2. Point at the check or the cross in the header. Every card it would decide turns green or red.
3. Select the check to approve them all, or the cross to reject them all. It acts at once, without a confirmation and without a reason.

The decided cards leave the group, and a message such as "3 requests approved" counts them. Cards with a clock icon stay.

Related: [Approve or reject a request](#approve-or-reject-a-request).

## Check a correction before you decide

1. In **Requests**, select the day at the top left of a correction card. The person's week replaces the team calendar, under **Verifying a correction**.
2. Read the day marked with a count of pending corrections, for example **1 pending** (1). It shows its timepoints after the correction, with **Added**, **Changed** or **Removed** on the rows that change.
3. Optional: On the correction row, select **Verify** (2). A dialog shows the day **Before** and **After**, each with its total time.
4. Select the dialog's cross icon to close it.
5. At the left of the week's header, select **Close** (3). The team calendar shows again.
6. On the correction card, select the check or the cross icon, as in [Approve or reject a request](#approve-or-reject-a-request). The card leaves the list.

The day marked 1 pending (1), **Verify** (2) and **Close** (3) are numbered in the picture.

![Léa Martin's week under Verifying a correction: Tuesday marked 1 pending (1), the Verify button (2) and Close at the top left (3).](images/validations-verify-correction-week.svg)

Related: [Check and fix your clock-ins](../attendance/timepoints-and-corrections.md#request-a-correction), [Check a person's attendance and absences](team.md#check-their-clock-ins-and-hours).

## See a request on the team calendar

1. In **Requests**, select the dates of an absence or home office card. The card is highlighted, and the team calendar scrolls to the request's first day and highlights the request.
2. Look at the days of the request. For an absence, the calendar also marks other people's absences on those days.
3. To return to the plain calendar, select the card again.

On the calendar, selecting another person's pending request highlights its card in **Requests**.

Related: [View your calendar and who is off](../calendar/view-your-calendar.md#see-who-is-off-or-working-from-home), [Check your team's hours and calendar settings](team-absence-and-hours.md#check-your-teams-hours).

## How your turn to decide works

Your administrator sets the validators for each kind of request. A kind can have several steps, and a request then passes each step's validators in turn. The check and cross icons show on a card only when it is your turn. Otherwise, or when you see the request for information only, a clock icon takes their place. Its tooltip names the validators whose turn it is, or reads "Not your turn to decide yet".

## Troubleshooting

### There is no Management in the sidebar

Only validators see **Management**. Ask your administrator to make you a validator.

### Management shows, but Requests stays empty

**All caught up** means that nothing waits for you. If you expected a request, ask your administrator which kinds of request and which people you validate.

### The number on Management is higher than your cards

The number counts each home office day, and one home office card can hold several days. Before **Management** opens, it also counts corrections on days before the current period in which your company counts overtime.

### A card shows a clock icon instead of the check and cross

It is not your turn to decide, or you see this request for information only. See [How your turn to decide works](#how-your-turn-to-decide-works).

### A correction is missing from Requests

The day is before the current period in which your company counts overtime. There, a correction that changes the time or whether the time is paid is not in **Requests**, and you can only refuse it.

1. Open the person's **Attendance** page at the period of that day, as in [Check a person's attendance and absences](team.md#check-their-clock-ins-and-hours).
2. On the correction row of that day, select the cross icon. **Refuse with a comment** opens with an explanation filled in.
3. Select **Reject**.

### A message reads "Could not save your decision"

The card stays in the list.

1. Wait a moment, then decide again.
2. If the message stays, tell your administrator.
