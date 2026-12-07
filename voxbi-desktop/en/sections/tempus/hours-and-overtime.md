---
title: Hours and overtime
manual: voxbi-desktop
section: tempus
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [hours worked, overtime, extra hours, overtime balance, pay overtime, leave balance, compensatory balance, convert overtime to leave]
legal: []
locale: en
---

## Check your worked hours

1. In the sidebar, select Tempus (the clock icon, above Conference), then the Overview tab (the grid icon) at the top.
2. In **Worked time**, find the week. Each row is named by the Monday that starts it.
3. Compare **Total**, the time you worked, with **Required**, the time your schedule asks for. A green bar at the start of the row means you reached Required, a red bar that you did not.
4. Read **Business overtime**, your time above or below Required on working days. **Non-working overtime** is the time you worked on days your schedule has no hours and on full-day holidays.
5. Optional: For other weeks, select the date button at the top of the card, then a start and an end date.
6. Optional: For your time per status, the one you set at the bottom of the sidebar, see **Time by status**, the card below.

Check the date button (1), Required (2), and the overtime in red or green (3):

![The Worked time card with five weeks, the date button, a red bar on the current week and negative business overtime, numbered 1 to 3](images/hours-and-overtime-worked-time.svg)

The current week can read short until today is over, because today's full required time already counts.

Related: [Check your overtime balance](#check-your-overtime-balance). For the hours of one day, see [Review your timepoints](timepoints-and-corrections.md#review-your-timepoints): Tempus records a timepoint each time you change your status. For where Required comes from, see [Find your shifts](schedules.md#find-your-shifts).

## Check your overtime balance

HR sets each overtime period. At its end, your overtime is paid or saved. Its dates are next to **Current period**.

1. In Tempus, select the Overtime tab (the rising-line icon).
2. Read **Compensatory balance**: the extra hours you saved in earlier periods.
3. Read **Accrued this period**: what you earned in the running period, up to and including yesterday. It reads below zero when you worked less than your schedule asks.
4. In **Current period**, read the line under the dates: what happens to your overtime when the period ends.
5. Read the sum under it: your balance, plus what you accrued, minus what that line would pay, gives **Projected new balance**.
6. Optional: For earlier periods, scroll to **Past decisions** at the bottom of the tab.

Check your two figures (1), your preference (2), the sum (3), and the button to decide (4):

![The Overtime tab: Compensatory balance and Accrued this period, the Current period card with its preference, sum and Decide button, numbered 1 to 4](images/hours-and-overtime-overtime-current-period.svg)

Related: [Decide what happens to your overtime](#decide-what-happens-to-your-overtime), [Check your worked hours](#check-your-worked-hours).

## Decide what happens to your overtime

Without a decision, your preference, a standing rule you set, applies at the end of the period. With no preference, HR's company default applies. With neither, your overtime goes into your balance.

1. In Tempus, select the Overtime tab (the rising-line icon).
2. In **Current period**, select **Decide**, or **Edit decision** to change your decision.
3. Choose an option.

   | Option | What happens |
   |---|---|
   | **Pay overtime** | The whole hours you earned until yesterday are paid. The leftover minutes go into your balance. |
   | **Add to balance** | Nothing is paid. Your overtime goes into your balance, not into your leave days. |
   | **Custom split** | You enter **Hours to pay** in whole hours, up to **Overtime until yesterday** plus **Total balance**, at the top of the dialog, so saved hours too. |

4. Below the options, check **To pay**, the hours paid, and **Credit**, the hours added to your balance. Custom split shows only To pay.
5. Select **Submit decision**. The dialog closes, the badge at the right of the **Current period** header shows your choice instead of **No decision yet**, and the sum shows **To be paid out**.

Your decision covers this period only. Overtime you earn from today on goes into your balance.

When the card shows **Locked**, payroll has processed the period and you cannot change the decision.

Related: [Set your overtime preference](#set-your-overtime-preference), [Decide or Edit decision is gray](#decide-or-edit-decision-is-grey).

## Set your overtime preference

1. In Tempus, select the Overtime tab (the rising-line icon).
2. In **Current period**, select **Set preference** or **Change preference**.
3. Choose a rule:

   | Rule | What happens at the end of each period |
   |---|---|
   | **Pay up to X hours** | You enter a number in **Hours**. Up to that many whole hours are paid. If you earned less overtime, the rest comes from your saved balance. |
   | **Add to balance** | Nothing is paid. Your overtime goes into your balance. |
   | **Pay this period overtime** | The whole hours you earned this period are paid. Your saved balance is never used. |

4. Select **Submit decision**. The message "Preferred decision saved" appears.

Your new rule also covers the current period if you do not decide. What it leaves over always goes into your balance.

Until you save a rule, the line under the dates shows HR's company default, if there is one. Yours replaces it.

Related: [Decide what happens to your overtime](#decide-what-happens-to-your-overtime).

## Check your leave balance

1. In Tempus, select the Overview tab (the grid icon).
2. In **Absence balance**, read **Remaining**: the leave days you have left this year. It reads below zero when you took more days than you are entitled to.
3. Read **Possible**: Remaining plus your saved overtime, what you could still take this year.
4. If you work part-time, go by the hours under each figure. The day count treats 8 hours as one day and rounds down.
5. Optional: For where your leave days come from, select **Year overview**, at the top right of the block.

Related: [Convert overtime to leave days](#convert-overtime-to-leave-days). To ask for time off, see [Ask for time off](request-time-off.md#ask-for-time-off).

## Convert overtime to leave days

1. In Tempus, select the Overtime tab (the rising-line icon).
2. Select **Convert to absence**, to the right of Compensatory balance. It stays gray until your compensatory balance covers one full workday.
3. In **Days to convert**, enter a number of whole days, up to the maximum under the field.
4. Optional: In **Comment**, type a note.
5. Check **Remaining balance**. The dialog asks for no confirmation, and you cannot undo a conversion.
6. Select **Convert balance**.

The hours leave your balance at once, the days join your leave days, and the conversion gets its own row in Past decisions.

Until the period ends, Total balance, in the last block of the Overview, still counts the converted hours. Go by Compensatory balance, which subtracts them.

Related: [Check your leave balance](#check-your-leave-balance). To book the days, see [Ask for time off](request-time-off.md#ask-for-time-off).

## Troubleshooting

### Decide or Edit decision is gray {#decide-or-edit-decision-is-grey}

You are outside the dates for deciding, the decision is locked, or no overtime period is running. Point to **Decide**: the tooltip says from which date you can decide, or that the window is closed. No dates on the Current period card means no period is running. HR sets these dates.

### The Overtime tab says No overtime decisions

Voxbi Desktop could not get your overtime figures.

1. Select another item in the sidebar, then select Tempus again to retry.
2. If the message stays, ask HR.

### The Decide dialog stays open after Submit decision

Your decision was not saved, and Voxbi Desktop shows no message. It happens when Pay overtime pays more hours than you have, for example a negative **To pay**.

1. Select **Cancel**.
2. Select **Decide**, select **Add to balance**, and submit.
3. If the dialog stays open again, ask HR.
