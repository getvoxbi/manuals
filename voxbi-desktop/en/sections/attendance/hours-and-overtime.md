---
title: Check your hours and decide on overtime
manual: voxbi-desktop
section: attendance
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [hours worked, worked time, overtime, extra hours, overtime balance, overtime period, pay overtime, overtime preference, convert overtime to absence]
legal: []
locale: en
---

> [!NOTE]
> **Attendance** shows in the sidebar only after your administrator links your user to an employee. Until you switch to the new pages, the sidebar shows **Tempus** in its place. To switch, select the gray gear icon at the right end of the top bar, then **Experimental**, and set **Tempus version** to `v2`. The **Overtime** block and **Decisions** show only if overtime is on for your account.

## Check your worked hours

1. In the sidebar, select **Attendance**. The bar above the weeks list shows the dates of your running period and **Current period**.
2. At the top of the left panel, read **Period** (1): your worked time for the whole period, the time your work shift asks, and your overtime.
3. Below it, in the week table, find your week. Weeks are listed by number, newest first.
4. In **Worked** (2), read the time you worked against the time your work shift asks, such as `31h20 / 40h`.
5. In **Overtime** (3), read the week's overtime, such as `+1h30` or `−8h40`.
6. Optional: Select a week. The weeks list at the right scrolls to that week's days and timepoints.

The **Period** summary (1) sits above the week table. In a week row, **Worked** (2) shows the time you worked against the time your work shift asks, and **Overtime** (3) shows the week's overtime.

![Left panel of Attendance: the Period summary (1), then the week table with Worked 41h30 of 40h (2) and Overtime +1h30 (3) for Week 50](images/hours-and-overtime-attendance-panel.svg)

The week table counts up to today, today included, even though the bar shows the period's last date. If you worked on days off, **Period** and the selected week show the overtime on **Workdays** and **Days off** apart.

Related: [Check and fix your clock-ins](timepoints-and-corrections.md#see-your-clock-ins), [Look at another period](#look-at-another-period).

## Look at another period

The list holds your running period and the earlier periods you made a decision for. Without an earlier decision, both arrows are dimmed if Voxbi has your running period, and the left arrow steps back through the last 10 months if not.

1. In the bar above the weeks list, select the left arrow, left of the dates. The bar shows the earlier period, without **Current period**.
2. Optional: Select the right arrow, next to the left one, for the next newer period.
3. To pick from a list, select the dates. A panel opens below them, with **Overtime periods** at the left and **Your dates** at the right.
4. Optional: If the list ends with **More periods**, select it for 10 older periods.
5. Select a period. The panel closes, and the bar shows the period's dates.
6. For a period not in the list, select its first and last day in **Your dates**, then the **Show** button. Days after today cannot be picked.
7. To return, select **Back to current**, or its undo arrow in a narrow window, right of the dates. The bar shows **Current period** again.

Related: [Your period is missing from the list](#your-period-is-missing-from-the-list).

## Check your overtime balance

1. In **Attendance**, check that the bar above the weeks list shows **Current period**. A past period shows a **Decision** card in place of the **Overtime** block.
2. In the left panel, below the week table, read the **Overtime** block.

| Line | What it shows |
|---|---|
| **Preferred decision** | Your standing rule, or **Not set** |
| **Balance before** | The balance your last finished period left, minus the hours you converted since |
| **Overtime this period** | Your overtime in this period until yesterday |
| **Paid out** | What your rule would pay. It shows only when your rule pays something. |
| **Projected balance** | **Balance before**, plus **Overtime this period**, minus **Paid out** |

The lines show in this order: **Preferred decision** (1), **Balance before** (2), **Overtime this period** (3) and **Projected balance** (4). **Paid out** is missing here because no rule pays anything.

![The Overtime block: Preferred decision with a pencil (1), Balance before (2), Overtime this period (3), Projected balance (4) and the Decide button.](images/hours-and-overtime-overtime-block.svg)

Related: [Decide what happens to your overtime](#decide-what-happens-to-your-overtime).

## Decide what happens to your overtime

1. Select **Decide** (the gavel icon) in the **Overtime** block, or on the running period's card in the **Overtime decisions** panel when it is open. The **Decide** dialog opens with **Pay overtime** selected.
2. Choose an option:

   | Option | What happens |
   |---|---|
   | **Pay overtime** | The whole hours of **Overtime until yesterday** are paid. The leftover minutes go to your balance. |
   | **Add to balance** | Nothing is paid. All your overtime until yesterday goes to your balance. |
   | **Custom split** | You set **Hours to pay** in whole hours, up to **Overtime until yesterday** plus **Total balance**. Both show at the top of the dialog. |

3. Below the options, check **To pay**, the hours paid.
4. Select **Submit decision**. The dialog closes, and a **Decision** card in the **Overtime** block shows your choice.
5. Optional: To change your choice, select **Edit decision** on the **Decision** card.

Your decision covers the running period only, and your preference does not apply to it. A lock icon next to your choice means the decision is locked, and **Edit decision** is gone.

Related: [Set your overtime preference](#set-your-overtime-preference), [Decide is gray](#decide-is-gray).

## Set your overtime preference

Your preference applies at the end of each period, unless you decide yourself.

1. In the **Overtime** block, select the gray pencil icon in the **Preferred decision** line. The **Preferred overtime decision** dialog opens.
2. Choose a rule:

   | Rule | What happens |
   |---|---|
   | **Pay up to X hours** | Pays up to the hours you enter in **Hours**, every period. If your overtime is less, the difference comes out of your saved balance. Overtime above that stays in your balance. |
   | **Add to balance** | Saves all your overtime in your balance. Nothing is paid out. |
   | **Pay this period overtime** | Pays every full hour of this period's overtime, up to **Hours** if you set it. The rest goes to your balance, and your saved balance is never used. |

3. Select **Save preference**. The dialog closes, and **Preferred decision saved** shows.
4. Check the **Preferred decision** line. It names your rule.

Related: [Decide what happens to your overtime](#decide-what-happens-to-your-overtime).

## See your past decisions

1. If the **Overtime decisions** panel is not open right of the weeks list, select **Decisions** at the right of the bar above it.
2. Find the period's card. Cards are grouped by year and show **Overtime** and **Paid out**.
3. Optional: To see that period's weeks, select the period's dates on its card.
4. Optional: Select **Export**, at the top of the panel, then **Excel (CSV)** or **PDF**.
5. To close the panel, select **Decisions** again. It stays closed on your next visit.

Before your first decision, the panel holds the **Preference** block and only the running period's card, with **Decide**. With the panel closed, **Decide** sits in the **Overtime** block.

Related: [Look at another period](#look-at-another-period).

## Convert overtime to absence

1. In the **Overtime** block, select **Convert balance into absence**. It stays gray until your balance reaches one workday. A workday is the day length your work shift asks most often, or 8 hours.
2. In **Days to convert**, enter whole days, up to the maximum below the field.
3. Optional: In **Comment**, type a note.
4. Check **Remaining balance**. You cannot undo a conversion.
5. Select **Convert balance**. **Balance converted to absence** shows.

Voxbi adds the days to your absence rights and takes the same hours from your overtime balance at once. The conversion books no dates, so request the days off as usual.

Related: [Request time off](../calendar/request-time-off.md#ask-for-time-off).

## Troubleshooting

### Decide is gray

You are outside the dates for deciding on this period.

1. Point to **Decide**. The tooltip shows **Available from** with a date, or **Decision window is closed**.
2. If it shows **Available from**, select **Decide** on that date.

### Your period is missing from the list

The list shows an earlier period only after you made a decision for it.

1. In the bar above the weeks list, select the dates.
2. In **Your dates**, select the first and the last day of the period, then the **Show** button. The bar shows those dates.

### The Decide dialog stays open after Submit decision

Your decision was not saved. A message above the buttons shows only for a problem with **To pay**.

1. If a message shows, change the option or **Hours to pay**, then select **Submit decision** again.
2. If the dialog stays open, select **Cancel** and ask your administrator.

Related: [Check and fix your clock-ins](timepoints-and-corrections.md#see-your-clock-ins), [Request time off](../calendar/request-time-off.md#ask-for-time-off), [Find your shifts](../calendar/schedules.md#see-your-shifts-this-week).
