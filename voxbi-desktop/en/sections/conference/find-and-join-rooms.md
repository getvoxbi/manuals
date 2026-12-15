---
title: Find and join rooms
manual: voxbi-desktop
section: conference
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [video meeting, conference room, join a meeting, meeting link, invitation link, expired room, renew a room, delete a room]
legal: []
locale: en
---

## Find a room

1. In the sidebar, select **Conference**. After "Loading conferences...", the content area shows a toolbar and room cards, or "No conferences available" if there are none.
2. Optional: At the left of the toolbar, type part of the room's name in **Filter conferences...** (1).
   Only the cards whose name contains it stay, under **My conferences** and **Other conferences**.
3. On the room's card, read the line under its name (2).

| On the card | What it means |
|---|---|
| A date, such as `2026-12-18` | The day the room expires. |
| `Starts in 2h` | The room starts in 2 hours. Until then, **Join** does not work. |
| Avatars and `2 connected` | 2 people are in the room now. Point to it to see their names. |

Rooms with people in them come first in their list. Select a room's name to open its details.

![The Conference page toolbar and room cards: Filter conferences (1), room expiry and connected count (2), Join (3) and Copy link (4).](images/find-and-join-rooms-toolbar-cards.svg)

Related: [Join a room](#join-a-room), [Start a meeting now](create-a-conference.md#create-a-room-that-starts-now), [Check the details of a room](manage-a-room.md#check-the-details-of-a-room).

## Join a room

1. In the sidebar, select **Conference**.
2. On the room's card, select **Join**, at the card's bottom left. The **Joining conference** screen opens in the content area.
3. If your browser or macOS asks whether Voxbi may use your camera and microphone, allow it.
4. Select **Join**, at the screen's bottom right. Voxbi shows "Joining" and the room's name, then the meeting with its toolbar at the bottom.

To turn your camera or microphone off before you enter, see [Check your camera and microphone before joining](in-a-meeting.md#check-your-camera-and-microphone-before-joining).

Related: [Join from an invitation](conference-invitations.md#join-from-an-invitation), [Copy an invitation link](#copy-an-invitation-link), [Join does not work](#join-does-not-work).

## Copy an invitation link

1. In the sidebar, select **Conference**.
2. On the room's card, select **Copy link**, right of **Join**. The button reads **Copied!** for 2 seconds.

Paste the link into an email or a chat message. Anyone who has it can open it in a web browser until the room expires.

Related: [Help a guest from outside the company join](conference-invitations.md#help-a-guest-from-outside-the-company-join), [Invite people outside the company](create-a-conference.md#invite-people-outside-the-company), [Renew an expired room](#renew-an-expired-room).

## Renew an expired room

**Show expired** is there only when you created a room that expired in the last 30 days.

1. In the sidebar, select **Conference**.
2. In the toolbar, right of **Schedule**, select **Show expired**. The button reads **Hide expired** (1), and your expired rooms appear under **My conferences** with **Expired** on their cards.
3. On the expired card, select **Renew** (2), at the card's bottom left. A new room with the same name replaces it and expires 24 hours later.
4. If the button still reads **Hide expired**, select it. On the new card, select **Copy link** and send the new link to everyone you sent the old one to.

![An expired room card with Hide expired active (1), Renew (2) and the Delete trash icon (3).](images/find-and-join-rooms-expired-release.svg)

Related: [Delete a room](#delete-a-room), [Set how long a room lasts](create-a-conference.md#set-when-a-room-expires).

## Delete a room

> [!WARNING]
> You cannot undo a delete. The room leaves everyone's list, and Voxbi closes the meeting for colleagues inside it.

1. In the sidebar, select **Conference**.
2. Optional: To delete an expired room, select **Show expired**, right of **Schedule**.
3. Under **My conferences**, on the room's card, select the trash icon (**Delete**) at the card's bottom right. On a narrow card the icon is hidden: select the room's name, then **Delete**.
4. In the dialog, select the red **Delete** at the bottom right. The card disappears from the list.

Related: [Renew an expired room](#renew-an-expired-room), [Edit a room](manage-a-room.md#edit-a-room).

## Troubleshooting

### Your rooms do not load

Above your rooms or "No conferences available", the content area shows "Couldn't load your conferences. Check your connection and try again."

1. Check your internet connection.
2. Select **Try again**, below the message. The message goes away and your rooms appear.

### A room is missing from your list

A private room shows only to its creator, the people invited and the room's admins. An expired room shows only to its creator, after **Show expired**, for 30 days.

1. If **Filter conferences...** has text, select the x at its right end. The field empties.
2. If **My conferences** or **Other conferences** has a right-pointing arrow, select that heading. Its cards open below it.
3. Ask the room's creator to invite you or to send you the link.

### Join does not work

The page does not update by itself when a room starts or ends.

1. If the card shows `Starts in`, wait until that time.
2. Select another item in the sidebar, then **Conference** again. **Join** turns on for a room that has started.
3. If the room is no longer in the list, ask its creator for a new link.

### An expired room has no Renew

Only the creator of a room sees **Renew**. If you did not create the room, ask its creator to renew it.

### You see an error on the join screen or in the room

For camera, microphone and connection errors, a locked room, or a host who did not let you in, see [Troubleshooting](in-a-meeting.md#troubleshooting) in In a meeting.
