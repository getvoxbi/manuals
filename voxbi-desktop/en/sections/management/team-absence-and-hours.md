---
title: Check your team's hours and calendar settings
manual: voxbi-desktop
section: management
roles: [validator]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [team hours, hours worked, missing hours, team calendar, week start, hide weekends, tempus version]
legal: []
locale: en
---

> [!NOTE]
> Only a validator sees **Management** in the sidebar. It also needs **Tempus version** set to `v2`, in Settings under **Experimental**, near the bottom of the list on the left.

## Check your team's hours

1. In the sidebar, select **Management**.
2. At the top of the side panel on the left, open the view menu.
3. Select **Hours**. The table shows this week from Monday to Sunday, and **This week** shows after the dates.
4. Optional: To see the week before, select the left arrow (1) before the dates (3). **Back to current** (2) then shows after the dates and returns to this week.
5. Optional: For other dates, select the dates, then a range under **Overtime periods**. These are the ranges your administrator sets for overtime.
6. Optional: For any days up to today, select the dates, pick the first and last day on the calendar, and select the button that names them. In a narrow window, select **Choose dates** first.
7. Optional: In a range over 7 days, select **Days**, left of **Search**, to show one column per day instead of one per week.
8. Optional: To find people, type a name, email or department in **Search** above the table.
9. Optional: Select a name to open that person's attendance.

| Column | What it shows |
|---|---|
| Each day or week | Time worked, or "–" for none. Where time is required, "/" and the required time follow. The person's work shift sets the required time, and public holidays and approved absence lower it. With **Days** selected, the cell hides the required time. The bar turns green when the required time is reached. |
| **Total** | Time worked and time required over the whole range. |
| **Missing** | Time required minus time worked. A check mark means nothing is missing. |

The **Team** row at the bottom adds up the people shown. **Hours** always starts its weeks on Monday.

After you select the left arrow (1) once, **Back to current** (2) shows after the dates (3).

![The Hours table for last week: the left arrow (1), Back to current (2) and the dates (3), above one row per person.](images/team-absence-and-hours-hours-week.svg)

Related: [Check a person's attendance and absences](team.md#check-their-absences-and-balance), [Check your hours and decide on overtime](../attendance/hours-and-overtime.md#check-your-worked-hours).

## Set the week start and weekends of the team calendar

1. Select the gear icon at the right end of the top bar.
2. In the list on the left of Settings, select **General**.
3. In the card **Calendar**, under **Week starts on** (1), select **Monday** or **Sunday**.
4. Optional: Turn on **Hide weekends** (2).

The change saves at once and applies to the calendar in **Management** and to the **Calendar** page. In **Management**, **Month** starts each week on the day you chose, and **Hide weekends** leaves Monday to Friday in the views **Month** and **Timeline**.

**Week starts on** (1) and **Hide weekends** (2) are in the card **Calendar**.

![The Calendar card in Settings, General: Week starts on with Monday selected (1) and the Hide weekends switch turned off (2).](images/team-absence-and-hours-settings-calendar.svg)

Related: [Approve or reject requests](validations.md#approve-or-reject-a-request), [View your calendar and who is off](../calendar/view-your-calendar.md#see-who-is-off-or-working-from-home).

## Troubleshooting

### Management is missing from the sidebar

Only a validator sees **Management**.

1. If the sidebar shows **Tempus**, set **Tempus version** to `v2` in Settings, under **Experimental**.
2. If the sidebar shows **Attendance**, ask your administrator to make you a validator for a kind of request.
3. If it shows neither, ask your administrator to link your account to time tracking.

### The side panel and its view menu are missing

In a narrow window, the views show as buttons at the top of the page instead. Select **Hours** there.

### Hours shows Could not load for a person

Voxbi could not read that person's hours for the range.

1. Select the left arrow before the dates.
2. Select **Back to current**. The table loads this week again.
3. If **Could not load** stays, ask your administrator.
