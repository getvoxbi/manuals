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

In Voxbi, a room is a video conference.

1. In the sidebar, select **Conference**, then select **Create** (the plus icon) at the top of the page.
2. Optional: In **Conference name**, type a name for the room. If you leave it empty, the room gets your name, the word Conference, and today's date and time.
3. Optional: Add colleagues in **Invite users** and mobile numbers in **Invite by SMS**. For details, see [Invite colleagues](#invite-colleagues) and [Invite people outside the company](#invite-people-outside-the-company).
4. Select **Next**.
5. On the second page, check the three settings, numbered in the figure:

   ![The second page of the Create window with Private conference, the expiry buttons, Join immediately and Create, numbered 1 to 4](images/create-a-conference-create-step2.svg)

   | Setting | When you open the window |
   |---|---|
   | **Private conference** (1) | On: only you and the people you invite see the room in their list. Turn it off to show the room to everyone in your company. |
   | Expiry buttons (2) | **24h**: the room lasts until 23:59 tomorrow. For another expiry, see [Set when a room expires](#set-when-a-room-expires). |
   | **Join immediately** (3) | On: Voxbi opens the room for you when you select Create. |

6. Optional: To create the room without entering it now, turn off **Join immediately** (3). Either way, the room keeps the expiry you picked.
7. Select **Create** (4).

The window closes. With **Join immediately** on, you enter the room. With it off, the room appears under **My conferences**, at the top of the **Conference** page.

Related: [Schedule a room for later](#schedule-a-room-for-later), [Join a room](find-and-join-rooms.md#join-a-room), [Check your camera and microphone before joining](in-a-meeting.md#check-your-camera-and-microphone-before-joining).

## Schedule a room for later

1. In the sidebar, select **Conference**, then **Create**.
2. Add a name and people as in steps 2 and 3 of [Create a room that starts now](#create-a-room-that-starts-now), then select **Next**.
3. Select **Schedule for later**. A **Start date** field and a time field appear below it, and **Join immediately** disappears: you join a scheduled room from its card.
4. In **Start date**, pick the day. Do this before you select Create, because a room with no start date starts at once.
5. In the time field next to the date, pick the start time in your computer's time zone. The field shows 09:00 at first and moves in 5-minute steps.
6. Select **Create**.

Your room card shows how long until the start, for example `Starts in 3d`. Its Join button stays unavailable until the start time. Invited colleagues see the same countdown in their list, wherever they are.

Related: [Set when a room expires](#set-when-a-room-expires), [Your scheduled room started at once](#your-scheduled-room-started-at-once).

## Invite colleagues

1. In the sidebar, select **Conference**, then **Create**.
2. Select the **Invite users** field and type part of a colleague's name.
3. Select the colleague in the list.
4. Repeat for each colleague. To remove someone, select the x next to their name.
5. Finish the room as in [Create a room that starts now](#create-a-room-that-starts-now), from **Next** to **Create**.

The room appears in your colleagues' Conference list, scheduled or not. When the room starts at once, colleagues who have Voxbi open also get an invitation on screen. To see who you invited, select the room's name at the top of its card: the details list them under **Invited users**.

Related: [Join from an invitation](conference-invitations.md#join-from-an-invitation), [Add people to a room](manage-a-room.md#add-people-to-a-room), [Check the details of a room](manage-a-room.md#check-the-details-of-a-room).

## Invite people outside the company

1. In the sidebar, select **Conference**, then **Create**.
2. In **Invite by SMS**, type the mobile number with its country code, for example `+442079460155`. Start with `+` or `00`.
3. Select **Add**, to the right of the field. The number appears below the field.
4. Repeat for each number.
5. Finish the room as in [Create a room that starts now](#create-a-room-that-starts-now), from **Next** to **Create**.

Each number gets one text message with a link to the room when you select Create. Voxbi does not tell you whether a text message arrived. If your guest gets none, copy the link from your room card as in [Copy an invitation link](find-and-join-rooms.md#copy-an-invitation-link) and send it by email.

For what the guest does next, see [Help a guest from outside the company join](conference-invitations.md#help-a-guest-from-outside-the-company-join). A guest who opens a scheduled room's link early sees "Conference not started yet" and the start time in their own time zone. The room opens by itself at the start time.

Related: [Invite colleagues](#invite-colleagues), [A guest says the invitation expired](#a-guest-says-the-invitation-expired).

## Choose who can see a room

1. In the sidebar, select **Conference**, then **Create**.
2. Select **Next**.
3. Optional: To show the room to everyone in your company, turn off **Private conference**.
4. Select **Create**.

The room card does not show whether a room is private. To check it later, select the three-dot button, the last button on your room card, then **Edit**: a private room has **Private conference** checked.

Related: [Edit a room](manage-a-room.md#edit-a-room), [Invite colleagues](#invite-colleagues), [Manage a room](manage-a-room.md).

## Set when a room expires

1. In the sidebar, select **Conference**, then **Create**.
2. Select **Next**.
3. Under **Expiration date**, select how long the room lasts:

   | Button | The room lasts until |
   |---|---|
   | **24h** (selected when you open the window) | 23:59 tomorrow |
   | **1 week** | 23:59, 7 days later |
   | **1 month** | 23:59, 30 days later |
   | **1 year** | 23:59, one year later |

   For a scheduled room, the days count from the start date.
4. Optional: To pick an exact date and time, select **Custom**, then pick a date and a time in the two fields that replace the buttons. To go back to the buttons, select the x to the right of the fields.
5. Select **Create**.

After the expiry time, the room leaves your list and its invitation links stop working. To see it again, select **Show expired**, next to **Create** at the top of the **Conference** page.

Related: [Renew an expired room](find-and-join-rooms.md#renew-an-expired-room), [Edit a room](manage-a-room.md#edit-a-room).

## Troubleshooting

### Your scheduled room started at once

The start date was empty or already past when you selected Create. The people you invited got an invitation for a room that is open now.

1. Delete the room that started. See [Delete a room](find-and-join-rooms.md#delete-a-room).
2. Create the room again with the same people and numbers, and pick a future start date and time before you select Create.
3. Check that the new room's card shows `Starts in` and the time left.

Your colleagues see the new room in their list, and each number gets a new text message.

### No room appears after you select Create

Voxbi shows no message when it cannot create a room.

1. Open **Conference** and look for the room under **My conferences**.
2. If it is not there, create the room again.

### A guest says the invitation expired

1. If the room has expired, renew it and send the new link. See [Renew an expired room](find-and-join-rooms.md#renew-an-expired-room).
2. If the room has not expired, send the link again. See [Copy an invitation link](find-and-join-rooms.md#copy-an-invitation-link).
