---
title: Request time off
manual: voxbi-desktop
section: calendar
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [time off, holiday, vacation, leave, day off, half day, absence request, leave balance, withdraw request, remove absence]
legal: []
locale: en
---

> [!NOTE]
> Voxbi opens the previous calendar by default. To switch to the new one, select the gear icon at the right end of the top bar, then **Experimental**. Set **Tempus version** to `v2`. If the **Calendar** menu in the panel left of the calendar has no **Absence** option, your administrator has not switched on absences for your account. Ask your administrator before you send a request.

## Ask for time off

1. In the app sidebar, select **Calendar**.
2. At the top of the panel left of the calendar, select **New request**. The dialog opens with **Absence** selected at the top.
3. In the two months of the dialog (1), select your first day, then your last day, or a button below them such as **Next week**. For one day, select the same day twice.
4. Optional: Below the months, select a part of the day instead of **Full day** (2). **Duration** shows for one day, **First day** and **Last day** for several days:

   | Choice | Offered under | You are off |
   |---|---|---|
   | **Leave at noon** | **Duration**, **First day** | The afternoon |
   | **Return at noon** | **Duration**, **Last day** | The morning |
   | **Custom hours** | **Duration** | From the start time to the end time you type |

5. Optional: At the bottom left of the dialog, select **Add a comment** (3) and type a note in **Comment (optional)**.
6. At the bottom right, check the number of days on the button, for example **Request 3 days** (4). The count leaves out public holidays and your days off.
7. Select that button. The dialog closes, and **Request sent** shows above the calendar for 3 seconds.

![The New request dialog on Absence with 21 to 23 December picked (1), Full day choices (2), Add a comment (3) and the Request 3 days button (4).](images/request-time-off-dialog-range.svg)

A click on a day in the month grid, or a drag across days, opens the same dialog with those days filled in. The **Absences** card under **My stats** shows the request as pending until your validator for this kind of request decides.

Related: [Check or withdraw a request](#check-or-withdraw-a-request), [Request home office days](home-office.md#request-days).

## Read your absence balance

1. In the panel left of the calendar, under **My stats**, read the **Absences** (1) card. It shows the whole days of leave you have left and the days taken of your total.
2. Optional: For the whole year, select **Overview** (2) at the right of the **Calendar** menu. The dialog shows the leave days you get for the year, the days taken and the legal leave left.

![The Calendar panel with the Absences card under My stats, 18 days left and 7 taken of 25 (1), and the Overview button beside the Calendar menu (2).](images/request-time-off-balance-panel.svg)

The overtime line at the bottom of the card is your overtime balance, not your leave.

Related: [Check your hours and decide on overtime](../attendance/hours-and-overtime.md#check-your-overtime-balance).

## Check or withdraw a request

1. In the panel left of the calendar, open the **Calendar** menu and select **Absence**.
2. Find your request. Requests that wait are at the top under **Waiting for approval**, and your absences of the year follow by month.
3. To withdraw a request that waits, select the X on its row in the month list.
4. In **Cancel request**, select **Cancel request**, or **Keep** to leave the request as it is. The dialog closes, and a withdrawn request leaves **Waiting for approval**.

Each row of the month list shows its status, such as **Pending**, except an accepted absence.

Related: [Remove an accepted absence](#remove-an-accepted-absence).

## Remove an accepted absence

1. In the **Absence** panel, select the trash can on the absence's row.
2. In **Remove absence**, select **Remove absence**, or **Keep** to leave the absence as it is.

Until your validator for this kind of request decides, the row shows a pending status and the days stay booked. To keep the absence, select the X on that row and confirm.

Related: [Check or withdraw a request](#check-or-withdraw-a-request).

## Troubleshooting

### The panel left of the calendar is a narrow strip

The panel shows as a narrow strip after you collapse it, or in a window from 670 to 1200 px wide.

1. Select the gray panel icon at the top of the strip.

### A day cannot be selected

Public holidays, your days off and days you already booked or requested cannot be selected. Past days cannot be selected, except days since the start of the current period in which your company counts overtime.

1. Select other days.
2. To replace a booked day, withdraw or remove that request first.

### The dialog asks Which company is this leave for?

Your request needs the company it is for.

1. Under **Which company is this leave for?**, select the company.
2. Select the request button again.

### Red text shows above the buttons

The red text says why the request did not go through, or asks you to try again.

1. Change what the red text names.
2. Select the request button again.

### The confirm dialog stays open

The withdrawal or removal did not go through, and Voxbi shows no message.

1. Select **Keep**.
2. Try again. If the dialog still stays open, ask your administrator.
