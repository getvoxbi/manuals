---
title: Create a room
manual: voxbi-desktop
section: conference
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [video conference, video meeting, create a room, meet now, schedule a meeting, invite guests, invite by text message, private room, room expiry, co-host, waiting room]
legal: []
locale: en
---

## Start a meeting now {#create-a-room-that-starts-now}

1. In the sidebar, select **Conference**, then **Meet now** in the toolbar. The **Joining conference** screen opens.
2. Select **Join**, as in [Check your camera and microphone before joining](in-a-meeting.md#check-your-camera-and-microphone-before-joining). A dialog with the meeting link and an **Invite** button opens over the meeting.
3. Optional: Add people, as in [Invite people during a meeting](manage-a-room.md#invite-people-during-a-meeting), from step 2.

Meet now makes a private room named after you, and it expires after 24 hours. In its details, **After the meeting** reads **The room is deleted**.

Related: [Schedule a meeting](#schedule-a-room-for-later), [Join a room](find-and-join-rooms.md#join-a-room), [Check the details of a room](manage-a-room.md#check-the-details-of-a-room).

## Schedule a meeting {#schedule-a-room-for-later}

1. In the sidebar, select **Conference**, then **Schedule** in the toolbar. A dialog opens with **Conference name** at the top.
2. Optional: In **Conference name** (1), type a name of up to 80 characters. An empty name becomes your name followed by `'s meeting`.
3. Under **When** (2), pick the date, the start time and the duration. The form starts at the next half hour with `30 min`, in your computer's time zone.
4. Optional: To set the duration yourself, select **Custom** in the duration list and type 5 to 1440 minutes in **Duration in minutes**.
5. Check that no red text shows under **When**. **Create** stays off while it does.
6. Select **Create** (4).

The dialog closes and **Meeting created** appears with **Copy link**. The room shows under **My conferences**, and its card shows `Starts in` with the time left.

![The Schedule dialog with More options open: Conference name (1), When fields (2), privacy and keep-room options (3) and Create (4).](images/create-a-conference-schedule-options.svg)

Related: [Set how long a room lasts](#set-when-a-room-expires), [The Join button stays off at the start time](#the-join-button-stays-off-at-the-start-time), [Invite colleagues](#invite-colleagues).

## Invite colleagues

1. In the sidebar, select **Conference**, then **Schedule**.
2. Select **Participants** (1) and type part of a name or an extension number. The list below the field narrows to matching colleagues.
3. Select a colleague in the list. A tag (2) with their name appears below the field, and the list stays open.
4. Repeat for each colleague, then select outside the list to close it.
5. Optional: To remove a colleague, select the x at the right end of their tag (2).
6. Finish the room as in [Schedule a meeting](#schedule-a-room-for-later), from step 3.

Under **Suggested** (4), select a name to add it in one click. Invited colleagues see the room in their **Conference** list.

![The Participants field (1) in Schedule with a colleague tag (2), a phone number tag with a message icon (3) and the Suggested list (4).](images/create-a-conference-schedule-participants.svg)

Related: [Join from an invitation](conference-invitations.md#join-from-an-invitation), [Add people to a room](manage-a-room.md#add-people-to-a-room), [Check the details of a room](manage-a-room.md#check-the-details-of-a-room).

## Invite people outside the company {#invite-people-outside-the-company}

For a meeting that starts now, send guests the link from **Copy link** on the room's card, not a text message.

1. In the sidebar, select **Conference**, then **Schedule**.
2. In **Participants**, type the mobile number with `+` or `00` and the country code, for example `+442079460155`, and press Enter. The number appears as a tag below the field.
3. Repeat for each number. If a number is not valid, a red line names it and it stays in the field.
4. Finish the dialog as in [Schedule a meeting](#schedule-a-room-for-later), from step 3, and select **Create**. Voxbi texts each number a link to the room.

If a text fails, a warning names the number and offers **Copy link**.

Related: [Copy an invitation link](find-and-join-rooms.md#copy-an-invitation-link), [Help a guest from outside the company join](conference-invitations.md#help-a-guest-from-outside-the-company-join), [A guest says the invitation expired](#a-guest-says-the-invitation-expired).

## Choose who can see a room {#choose-who-can-see-a-room}

1. In the sidebar, select **Conference**, then **Schedule**.
2. Select **More options**.
3. Optional: To show the room to everyone in your company, clear **Private conference**. When it is selected, only you, the invited colleagues and the co-hosts see the room in their **Conference** list.
4. Finish the room as in [Schedule a meeting](#schedule-a-room-for-later), from step 3.

To check a room later, select the pencil icon (**Edit**) on its card, and look at **Private conference**.

Related: [Edit a room](manage-a-room.md#edit-a-room), [Invite colleagues](#invite-colleagues).

## Add co-hosts and let guests wait

1. In the sidebar, select **Conference**, then **Schedule**, then **More options**.
2. Optional: Select **Guests wait until you let them in**.
3. Optional: Select **Co-hosts**, type a colleague's name, and select it. A tag appears below the field.
4. Finish the room as in [Schedule a meeting](#schedule-a-room-for-later), from step 3.

In the meeting, you see waiting guests under **Waiting to join** in the **People** panel.

Related: [See who is in the room](in-a-meeting.md#see-who-is-in-the-room), [Check the details of a room](manage-a-room.md#check-the-details-of-a-room).

## Set how long a room lasts {#set-when-a-room-expires}

1. In the sidebar, select **Conference**, then **Schedule**, then **More options**.
2. Under **Keep room**, select **Until the meeting ends** or **Permanent**. The first expires the room when the **When** duration is over, and the second expires it 5 years after the start.
3. Finish the room as in [Schedule a meeting](#schedule-a-room-for-later), from step 3.

After the expiration time, the **Conference** page hides the room when it next loads. For 30 days, you can see it again: select **Show expired**, right of **Schedule**.

Related: [Renew an expired room](find-and-join-rooms.md#renew-an-expired-room), [Edit a room](manage-a-room.md#edit-a-room).

## Troubleshooting

### The Join button stays off at the start time

The room card does not update by itself when the start time comes.

1. In the sidebar, select another item, then **Conference** again.
2. On the room card, select **Join**.

### The dialog says "Could not create the meeting"

Voxbi shows "Could not create the meeting" above **Cancel** and **Create**.

1. Select **Create** again.
2. If it fails again, ask your administrator whether your account has an extension.

### A guest says the invitation expired

The room expired or was deleted.

1. If the room has not expired, send the guest the link from **Copy link** on its card.
2. If the room is not in your list, select **Show expired** right of **Schedule**.
3. On the expired room's card, select **Renew**, then send the new link. See [Renew an expired room](find-and-join-rooms.md#renew-an-expired-room).
4. If the room is not there, it was deleted, expired over 30 days ago or was created by someone else. Create a new room and invite the guest again.
