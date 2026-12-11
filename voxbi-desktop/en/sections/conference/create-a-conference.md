---
title: Create a room
manual: voxbi-desktop
section: conference
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [video conference, video meeting, create a room, schedule a meeting, invite guests, invite by text message, private room, room expiry]
legal: []
locale: en
---

## Create a room that starts now

1. In the sidebar, select **Conference**, then **Create** (the plus icon) right of the filter field. A dialog opens with **Conference name** at the top.
2. Optional: In **Conference name**, type a name of up to 80 characters. An empty name becomes your name, `Conference` and the current date and time.
3. Optional: Add people in **Invite users** and **Invite by SMS**.
4. Select **Next**. The second page opens:

   ![The second page of the Create dialog with Private conference, the expiration buttons, Join immediately and Create, numbered 1 to 4](images/create-a-conference-step2-options.svg)

5. Optional: Clear **Private conference** (1) or select another button under **Expiration date** (2).
6. Optional: To create the room without joining it now, clear **Join immediately** (3). The room keeps the expiration you picked either way.
7. Select **Create** (4).

With **Join immediately** selected, the **Joining conference** screen opens for a camera and microphone check before **Join**. Otherwise, the room appears under **My conferences** on the **Conference** page.

Related: [Schedule a room for later](#schedule-a-room-for-later), [Join a room](find-and-join-rooms.md#join-a-room), [Check your camera and microphone before joining](in-a-meeting.md#check-your-camera-and-microphone-before-joining).

## Schedule a room for later

1. Follow steps 1 to 4 of [Create a room that starts now](#create-a-room-that-starts-now).
2. Select **Schedule for later**, below **Private conference**. A **Start date** row with red text appears below it, and **Join immediately** disappears.
3. In the **Start date** row, select the date field (the calendar icon) and pick a day from today on.
4. Select the time field (the clock icon) next to the date and pick the time under **Hours** and **Minutes**. The field starts at `09:00`, in your computer's time zone.
5. Check that the red text under **Start date** is gone.
6. Select **Create**.

The room appears under **My conferences**, and its card shows `Starts in` with the time left.

Related: [Set when a room expires](#set-when-a-room-expires), [Your scheduled room started at once](#your-scheduled-room-started-at-once), [The Join button stays off at the start time](#the-join-button-stays-off-at-the-start-time).

## Invite colleagues

The first page holds **Invite users** (1) and **Invite by SMS** (3).

![The first page of the Create dialog with the Invite users field, a colleague's name tag with its x, and the Invite by SMS field with Add, numbered 1 to 3](images/create-a-conference-step1-invite-fields.svg)

1. In the sidebar, select **Conference**, then **Create**.
2. Select **Invite users** (1) and type part of a name or an extension number. The list below the field narrows to matching colleagues.
3. Select a colleague in the list. A tag with their name appears below the list, and the list stays open.
4. Repeat for each colleague, then select outside the list to close it.
5. Optional: To remove a colleague, select the gray x (2) at the right end of their name tag.
6. Finish the room from **Next** on, as in [Create a room that starts now](#create-a-room-that-starts-now).

Invited colleagues see the room in their **Conference** list.

Related: [Join from an invitation](conference-invitations.md#join-from-an-invitation), [Add people to a room](manage-a-room.md#add-people-to-a-room), [Check the details of a room](manage-a-room.md#check-the-details-of-a-room).

## Invite people outside the company

For a room that starts now, send guests the link from **Copy link** on its card, not a text message.

1. In the sidebar, select **Conference**, then **Create**.
2. In **Invite by SMS**, below **Invite users**, type the mobile number with `+` or `00` and the country code, for example `+442079460155`.
3. Select **Add** right of the number. The number appears as a tag below the help text.
4. Repeat for each number, then select **Next**.
5. Finish the room as in steps 2 to 6 of [Schedule a room for later](#schedule-a-room-for-later).

When you select **Create**, Voxbi texts each number a link to the room and does not show whether the messages arrived.

Related: [Copy an invitation link](find-and-join-rooms.md#copy-an-invitation-link), [Help a guest from outside the company join](conference-invitations.md#help-a-guest-from-outside-the-company-join), [A guest says the invitation expired](#a-guest-says-the-invitation-expired).

## Choose who can see a room

1. Follow steps 1 to 4 of [Create a room that starts now](#create-a-room-that-starts-now).
2. Optional: To show the room to everyone in your company, clear **Private conference**. When it is selected, only you and the invited colleagues see the room in their **Conference** list.
3. Select **Create**.

To check a room later, select the three-dot button right of **Copy link** on its card, then **Edit**, and look at **Private conference**.

Related: [Edit a room](manage-a-room.md#edit-a-room), [Invite colleagues](#invite-colleagues).

## Set when a room expires

1. Follow steps 1 to 4 of [Create a room that starts now](#create-a-room-that-starts-now).
2. Under **Expiration date**, select **24h**, **1 week**, **1 month** or **1 year**. Each button sets the expiration to 23:59, counted from today or, for a scheduled room, from its start date.
3. Optional: For an exact end, select **Custom**, then pick a date and a time in the two fields that replace the buttons.
4. Optional: To go back to the buttons, select the outlined x at the right end of the fields. The expiration is **24h** again.
5. Select **Create**.

After the expiration time, the **Conference** page hides the room when it next loads. To see it again, select **Show expired**, which then appears right of **Create**.

Related: [Renew an expired room](find-and-join-rooms.md#renew-an-expired-room), [Edit a room](manage-a-room.md#edit-a-room).

## Troubleshooting

### Your scheduled room started at once

The start date was empty or in the past when you selected **Create**, so Voxbi made a room that starts now.

1. Delete the room, as in [Delete a room](find-and-join-rooms.md#delete-a-room).
2. Create the room again as in [Schedule a room for later](#schedule-a-room-for-later), with a future date and time.

### The Join button stays off at the start time

The room card does not update by itself when the start time comes.

1. In the sidebar, select another item, then **Conference** again.
2. On the room card, select **Join**.

### No room appears after you select Create

Voxbi shows no message when it cannot create a room.

1. In the sidebar, select another item, then **Conference** again, and look for the room.
2. If it is not there, create the room again.
3. If it fails again, ask your administrator whether your account has an extension.

### A guest says the invitation expired

The room expired, or the guest got a text message for a room that started at once.

1. If the room has not expired, send the guest the link from **Copy link** on its card.
2. If the room is not in your list, select **Show expired** right of **Create**.
3. On the expired room's card, select **Renew**, then send the new link. See [Renew an expired room](find-and-join-rooms.md#renew-an-expired-room).
4. If the card has no **Renew**, create a new room and invite the guest again.
