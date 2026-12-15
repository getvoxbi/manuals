---
title: Change a colleague's status
manual: voxbi-desktop
section: voxbi
roles: [validator]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [change status for someone else, set a colleague's status, correct a status, team lead, validator, status comment, Changing status]
legal: []
locale: en
---

> [!NOTE]
> By default, colleague cards have no **Change status** item. On the **Voxbi** page, it shows only for colleagues whose absences, home office or time corrections you approve. You approve them in **Management**, which needs **Tempus version** set to `v2`, as in [There is no Management in the sidebar](../management/team.md#there-is-no-management-in-the-sidebar). Queue managers can change a queue member's status on the **Queues** page, without a comment field.

## Set a new status for a colleague

1. In the sidebar, select **Voxbi** (the two-people icon). Colleague cards appear, without your own card.
2. Right-click the colleague's card. Its menu opens.
3. Select **Change status** (1). The **Changing status** dialog opens, with the colleague's **Current status** at the top if they have one.

   ![Tom Reuter's card menu as a person who approves his time corrections sees it, with Change status marked 1](images/change-colleague-status-card-menu.svg)

4. Select the new status. A border marks your choice.
5. If sub-status buttons appear, select one. Point to an icon to read its name.
6. Optional: If **Choose a location** shows, select it, then select a location for the colleague. It shows only when your company uses locations.
7. Optional: In **Add a comment**, type why you changed the status. Voxbi puts `Status changed by` and your name in front, even when you leave it empty.
8. Select **Apply**. **Status changed** shows under the comment field, and the dialog closes.

The new status starts now, and call queues and call flows use it. Your colleague reads your comment under the timepoint on their **Attendance** page, and you read it with **View employee** in their card menu, then **Attendance** in the page menu.

Related: [Nothing happens when you select Change status](#nothing-happens-when-you-select-change-status), [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status), [Ask for a correction](../attendance/timepoints-and-corrections.md#request-a-correction), [Review an employee's timepoints and hours](../management/team.md#check-their-clock-ins-and-hours).

## Troubleshooting

### You do not see Change status

On the **Voxbi** page, **Change status** shows only if you approve absences, home office or time corrections, and only for colleagues assigned to you. Ask your administrator to let you approve time corrections for this colleague.

### Failed to change status

Changing a status needs approval of this colleague's time corrections, and they must be set up for time and attendance. The message also shows while another change for them is running, or after 10 changes to the same status in a row.

1. Select **Apply** again.
2. If the message comes back, ask your administrator to let you approve time corrections for this colleague.

### Nothing happens when you select Change status

The dialog opens only on the **Voxbi** and **Queues** pages. From search results on other pages, nothing opens right away.

1. In the sidebar, select **Voxbi** (the two-people icon).
2. If the **Changing status** dialog from your earlier try opens, select **Cancel**.
3. Right-click the colleague's card. Its menu opens.
4. Select **Change status**. The dialog opens.
