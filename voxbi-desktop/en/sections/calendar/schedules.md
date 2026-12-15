---
title: Find your shifts
manual: voxbi-desktop
section: calendar
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [schedule, shifts, roster, work schedule, planning, week, timeline, who works today]
legal: []
locale: en
---

> [!NOTE]
> **Schedule** shows only after your administrator sets up your account for shifts. It also needs **Tempus version** set to `v2`, not the default `v1`. To change it, select the gear icon in the top bar, then **Experimental**.

## See your shifts this week

1. In the sidebar, select **Calendar**. In the left panel of the Calendar page, the menu below **New request** reads **Calendar**.
2. Select that menu, then select **Schedule** (1). This week's shifts replace the calendar.
3. If one day's timeline shows instead, select **Grid**, the first of the two buttons at the right end of the bar above it.
4. In the left panel, under **Employees**, find your name (2) and its color. **Employees** shows when anyone has a shift this week.
5. In the grid, find the boxes in your color (3). Each box runs from its start time to its end time on the time column at the left.
6. Optional: Point to a box. A tooltip shows the name and the start and end times.

![Schedule on the Calendar page: the menu reading Schedule (1), Léa Martin under Employees (2) and one of her shift boxes in the week grid (3).](images/schedules-open-orient.svg)

If the left panel is a narrow bar of icons, use its stacked-layers icon for the menu, and find your name above the grid. Each time you open the Calendar page, select **Schedule** again.

| What you see | Meaning |
|---|---|
| A box filled with a color | A shift of the person with that color under **Employees** |
| An empty box with a dashed outline | A time slot with nobody assigned |
| A line across today's column | The current time, while it is inside the hours of the [schedule](glossary:tempus-schedule) |

Related: [Choose another schedule](#choose-another-schedule), [Your name is not under Employees](#your-name-is-not-under-employees).

## Move between weeks

1. In the toolbar above the grid, select the right arrow for the next week or the left arrow for the week before. The week title right of the arrows shows the new dates, and **Today** shows right of the title.
2. Optional: If the left panel shows a date with a week number instead of a month, select it. The month opens.
3. Optional: In the month in the left panel, select a day. The grid shows the week of that day.
4. Select **Today**. The grid shows this week, and **Today** is gone.

If the left panel is a narrow bar of icons, select its top icon, a gray square with a right arrow, to open the month.

Related: [See your shifts this week](#see-your-shifts-this-week).

## Choose another schedule

Schedule opens on the [schedule](glossary:tempus-schedule) you viewed last. The first time, it opens a schedule of your department if one exists.

1. Optional: At the right end of the toolbar above the grid, select **Timeline**. It shows one day, today on a fresh page.
2. Optional: Select the right or left arrow at its top left, one day per click, until your name shows first. Under your name, the timeline names the schedules of your shifts that day.
3. If the timeline shows, select **Grid**.
4. In the left panel, select the menu that shows the schedule's name. If the left panel is a narrow bar of icons, this menu is in the toolbar above the grid.
5. Optional: Type part of a name in the search field at the top of the list.
6. Select a schedule. The menu shows its name, and the grid shows its shifts.
7. Under **Employees**, check for your name. If it is missing, see [Your name is not under Employees](#your-name-is-not-under-employees).

Related: [See your shifts this week](#see-your-shifts-this-week).

## Focus on your own shifts

1. Under **Employees**, select your name. Every other box fades, and your shifts keep their color.
2. To end the focus, select your name again. All boxes show at full color.

If the left panel is a narrow bar of icons, select the dot-in-a-frame icon right of the names above the grid. That icon shows only on a schedule that plans you.

Related: [Your name is not under Employees](#your-name-is-not-under-employees).

## See who works on a day

1. At the right end of the toolbar above the grid, select **Timeline**. If the two buttons there show only icons, select the second.
2. Find your row (1). On a day with a shift of yours, your row is first, and its bar runs from your start time to your end time.
3. Optional: For another day, select the right or left arrow (2) at the top left of the timeline. To pick a date, select the day title right of the arrows.
4. Optional: Check the departments to show under **Departments** in the left panel, or in the menu right of the day title (3). To show every department again, select **All departments** in the left panel, or clear every check in the menu.
5. To return to the week, select **Grid**. The week grid shows again.

![The Timeline for Monday 2026-12-14 with Léa Martin's row first (1), the day arrows and title (2) and the departments menu showing Sales (3).](images/schedules-timeline-verify.svg)

Related: [Plan your team's schedule](../management/edit-schedules.md#assign-an-employee-to-a-slot).

## Troubleshooting

### There is no Schedule in the menu

**Schedule** is hidden in a phone-size window.

1. Make the window wider, then open the menu again.
2. If **Schedule** is still missing, ask your administrator to set up your account for shifts.

### Your name is not under Employees

**Employees** lists only the people with a shift in the week and [schedule](glossary:tempus-schedule) on screen.

1. Select the right or left arrow above the grid to find a week with a shift of yours.
2. [Choose another schedule](#choose-another-schedule). Your name shows on a schedule that has a shift of yours that week.

### The grid says "No shifts this week"

The week has no shifts, or it did not load. The screen shows the same message for both.

1. Select the right arrow above the grid, then the left arrow. The week loads again.
2. If the message stays, ask the person who plans the schedule.

### A changed shift is missing

When you open Schedule again within 1 minute of its last load, it keeps the shifts it already has.

1. Select the right arrow above the grid, then the left arrow. The grid shows the week as it is now.
2. If the shift is still missing, ask the person who plans the schedule.

### The grid says "No schedules available"

Your company has no [schedule](glossary:tempus-schedule), or the list did not load.

1. In the menu that reads **Schedule**, select **Calendar**.
2. Wait 1 minute, then select **Schedule** again.
3. If the message stays, ask the person who plans the schedule.

### The timeline says "No shifts today"

A checked department hides the schedules of the other departments.

1. If the left panel lists **Departments**, select **All departments**. If a menu right of the day title lists them, clear every check in it.
2. If the message stays, select **Grid** and check the week there.

Related: [View your calendar and who is off](view-your-calendar.md#see-who-is-off-or-working-from-home), [Request time off](request-time-off.md#ask-for-time-off), [Plan your team's schedule](../management/edit-schedules.md#assign-an-employee-to-a-slot).
