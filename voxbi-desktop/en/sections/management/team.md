---
title: Check a person's attendance and absences
manual: voxbi-desktop
section: management
roles: [validator]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [team, employee, employee page, team attendance, employee timepoints, team leave, absence balance, validator, management]
legal: []
locale: en
---

> [!NOTE]
> **Management** shows in the sidebar only if you are a validator and your account records working time in Voxbi. It also needs **Tempus version** set to `v2`. With `v1`, the default, the sidebar shows **Tempus** instead. To change it, select the gear icon at the right end of the top bar, then **Experimental**, and select `v2`.

## Find a person

1. In the sidebar, select **Management**. The menu at the top of the left panel shows **Requests** while requests wait for you.
2. If the menu shows another view, open it and select **Employees** (1).
3. Find the person. People with requests waiting for you come first in their department, with the number of requests in a round badge (2).
4. Optional: With more than 10 people, type a name, email or department in **Search by name, email or department**.

The list shows the active people whose requests you validate, without you.

The view menu (1) reads **Employees**, and a round badge (2) counts the requests waiting for a person.

![The Employees list: the view menu (1) and people by department, with a round badge 3 on Léa Martin (2).](images/team-employees-list.svg)

Related: [Open their page](#open-their-page), [Approve or reject requests](validations.md#approve-or-reject-a-request).

## Open their page

1. In the list, select the person's row. The left panel shows a page menu for the person.
2. To change the page, open the page menu and select **Attendance**, **Absences** or **Home office**. A person with requests waiting for you also has **Requests**.
3. If the list is gone, select the left arrow at the top of the left panel to return to it.

You can also select **Voxbi** in the sidebar, right-click a person whose requests you validate and select **View employee**.

Related: [Check their clock-ins and hours](#check-their-clock-ins-and-hours), [Check their absences and balance](#check-their-absences-and-balance).

## Check their clock-ins and hours

1. On the person's page, open the page menu (1) and select **Attendance**. The main area shows the person's current overtime period, the weeks Voxbi adds up overtime over, newest first, with every day open.
2. Read each week's worked time over its required time to find a short week.
3. Read a day: its date, its timepoints with their time and status, and a **Home office** label on an approved home office day. A day shows no worked total of its own.
4. To see another overtime period, select the left or right arrow at the top of the main area. A **Past period** bar shows above the weeks.
5. Optional: To pick an overtime period from a list, select the dates beside the arrows.
6. To return to the current overtime period, select **Back to current** in that bar.
7. In the left panel, read the overtime period's total at the top, then the **Weeks** table (2). **Worked** shows worked time over required time.
8. Below the table, read **Time by status** (3) for the overtime period.

In the left panel, the page menu (1) reads **Attendance**, the period total and the **Weeks** table share one block (2), and **Time by status** follows (3).

![A person's Attendance page, left panel: the page menu (1), the period total with the Weeks table (2) and Time by status (3).](images/team-person-attendance.svg)

If a person forgets to clock out, Voxbi by default leaves the timepoint open, and your administrator can change that. An open timepoint counts for at most 8 hours, within its start day.

Related: [Check and fix your clock-ins](../attendance/timepoints-and-corrections.md#see-your-clock-ins), [Check your hours and decide on overtime](../attendance/hours-and-overtime.md#check-your-worked-hours).

## Check their absences and balance

1. On the person's page, open the page menu and select **Absences** or **Home office**. The main area shows the person's calendar for this month.
2. On either page, under the menus in the left panel, read the tiles **Absence available**, in 8-hour days, and **Absence rights**, the person's yearly leave.
3. Below the tiles, read the person's past entries by month, then any under **Upcoming**.
4. Optional: For a table of the year, select **Overview** right of the page menu. The **Overview** dialog opens, with **Export** at the top when the year has data.
5. Optional: To see another year, select the left or right arrow beside the year in the dialog.

Related: [Request time off](../calendar/request-time-off.md#ask-for-time-off), [Check your team's hours and calendar settings](team-absence-and-hours.md#check-your-teams-hours).

## Troubleshooting

### There is no Management in the sidebar

The sidebar row needs the `v2` pages, a validator role and an account that records working time in Voxbi.

1. Select the gear icon at the right end of the top bar, then select **Experimental**.
2. In **Tempus version**, select `v2`.
3. If **Management** is still missing, ask your administrator to make you a validator and to set you up for time and attendance.

### A person is missing from the list

The list leaves out you and people who are not active.

1. If you typed in the search box, clear it.
2. If the person is still missing, ask your administrator whether you validate their requests.

### You cannot correct a person's clock-in

Only the person can ask for a correction of their own timepoints.

1. Ask the person to request the correction from their own Attendance page.
2. When the request reaches you, decide it as in [Approve or reject requests](validations.md#approve-or-reject-a-request).
