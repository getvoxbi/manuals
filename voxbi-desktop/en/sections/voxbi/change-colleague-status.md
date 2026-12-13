---
title: Change a colleague's status
manual: voxbi-desktop
section: voxbi
roles: [manager who validates]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [change status for someone else, set a colleague's status, correct a status, team lead, validator, status comment, Changing status]
legal: []
locale: en
---

> [!NOTE]
> By default, colleague cards have no **Change status** item. On the Voxbi page, it works only for colleagues whose time corrections you approve in Tempus. Queue managers can change a queue member's status on the **Queues** page, without a comment field.

## Set a new status for a colleague

1. In the sidebar, select **Voxbi** (the two-people icon). Colleague cards appear, without your own card.
2. Right-click the colleague's card. Its menu opens.
3. Select **Change status** (1). The **Changing status** dialog opens, with the colleague's **Current status** at the top if they have one.

   ![Tom Reuter's card menu as a person who approves his time corrections sees it, with Change status marked 1](images/change-colleague-status-card-menu.svg)

4. Select the new status. A border marks your choice.
5. If sub-status buttons appear, select one. Point to an icon to read its name.
6. Optional: In **Add a comment**, type why you changed the status. Voxbi puts `Status changed by` and your name in front, even when you leave it empty.
7. Select **Apply**. **Status changed** shows under the comment field, and the dialog closes.

The new status starts now in Tempus, and call queues and call flows use it. Your colleague reads your comment in **Tempus** > **Timepoints**, and you read it with **View employee** in their card menu.

Related: [Nothing happens when you select Change status](#nothing-happens-when-you-select-change-status), [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status), [Ask for a correction](../tempus/timepoints-and-corrections.md#ask-for-a-correction), [Review an employee's timepoints and hours](../tempus/team.md#review-an-employees-timepoints-and-hours).

## Troubleshooting

### You do not see Change status

On the Voxbi page, **Change status** shows only if you approve Tempus absences, home office or time corrections, and only for colleagues assigned to you. Ask your administrator to let you approve time corrections for this colleague.

### Failed to change status

Changing a status needs approval of this colleague's time corrections and a Tempus record for them. The message also shows while another change for them is running, or after 10 changes to the same status in a row.

1. Select **Apply** again.
2. If the message comes back, ask your administrator to let you approve time corrections for this colleague.

### Nothing happens when you select Change status

The dialog opens only on the Voxbi and **Queues** pages. From search results on other pages, nothing opens right away.

1. In the sidebar, select **Voxbi** (the two-people icon).
2. If the **Changing status** dialog from your earlier try opens, select **Cancel**.
3. Right-click the colleague's card. Its menu opens.
4. Select **Change status**. The dialog opens.
