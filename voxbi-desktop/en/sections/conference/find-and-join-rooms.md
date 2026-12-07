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

1. In the sidebar, select **Conference**.
2. Find the room in the list. Rooms you created are under **My conferences**.
3. Optional: To find a room by name, type part of the name in **Filter conferences...**.

Other conferences holds rooms you are invited to and rooms that everyone in your company can see. Rooms that have expired are hidden. To see yours, see [Renew an expired room](#renew-an-expired-room).

A green dot with **2 connected** means 2 people are in the room now. Point to it to see their names.

On each card, the date is the day the room expires. A room that has not started reads, for example, **Starts in 2h**.

![The Conference page: the filter field (1), Show expired (2), a section heading (3), and Join (4) and Copy link (5) on a card](images/find-and-join-rooms-rooms-list.svg)

Related: [Join a room](#join-a-room), [Create a room that starts now](create-a-conference.md#create-a-room-that-starts-now), [Choose who can see a room](create-a-conference.md#choose-who-can-see-a-room), [Check the details of a room](manage-a-room.md#check-the-details-of-a-room).

## Join a room

1. In the sidebar, select **Conference**.
2. On the room's card, select **Join**. You can also select the room's name, then **Join** in the window that opens.
3. On the join screen, select **Join** to enter the meeting, or **Cancel** to go back to the list. To turn your camera or microphone off before you enter, see [Check your camera and microphone before joining](in-a-meeting.md#check-your-camera-and-microphone-before-joining).

While the meeting connects, you see a spinner and "Joining" followed by the room's name. Then the meeting replaces the join screen, with everyone's video and the toolbar at the bottom.

The app calls a room a conference in the list and on the join screen, and a meeting once you are inside.

**Join** stays grayed out until the room's start time. If it is still grayed out after that, select another item in the sidebar, then select **Conference** again.

Related: [Join from an invitation](conference-invitations.md#join-from-an-invitation), [Copy an invitation link](#copy-an-invitation-link).

## Copy an invitation link

1. In the sidebar, select **Conference**.
2. On the room's card, select **Copy link**, or select the room's name, then **Copy share link** in the window that opens. The button reads **Copied!** for 2 seconds.
3. Paste the link into an email or a chat message and send it.

A colleague who opens the link in a browser where they are signed in to Voxbi goes straight to the join screen. Someone without Voxbi opens the link in a browser and types their name before joining.

Anyone who has the link, invited or not, can use it until the room expires. After that, the link stops working and the person has to ask you for a new link. On an expired room, **Copy link** is grayed out.

If the window from step 2 also shows **Copy host link**, do not send that link. Anyone who opens it gets host controls, such as ending the meeting for everyone.

Related: [Invite people outside the company](create-a-conference.md#invite-people-outside-the-company), [Renew an expired room](#renew-an-expired-room).

## Renew an expired room

1. In the sidebar, select **Conference**.
2. Next to **Create**, select **Show expired**. Its crossed-out eye icon turns into an open eye.
3. On the expired card, select **Renew**. The expired card goes away, and a new card with the same name appears under **My conferences**.
4. On the new card, select **Copy link**, and send the new link to everyone you invited.

A scheduled room nobody joined has no **Renew**. Create a new room.

**Show expired** appears only when a room you created has expired, and adds only your own expired rooms to the list. To hide them again, select it again.

The new room keeps the invited people and the settings. You can join it at once. It expires 24 hours after you select **Renew**, and the old link stops working.

If you see "Could not renew the conference. Please try again.", select **Renew** again.

Related: [Copy an invitation link](#copy-an-invitation-link), [Set when a room expires](create-a-conference.md#set-when-a-room-expires).

## Delete a room

Deleting a room removes it from the list of everyone invited. You cannot undo this.

1. In the sidebar, select **Conference**.
2. Optional: To delete an expired room, select **Show expired**.
3. Under **My conferences**, on the room's card, select the three-dot button (three vertical dots, at the bottom right of the card), then **Delete**.
4. In the confirmation, select **Delete**. The card disappears from the list.

Here is the three-dot button on an expired room, with its menu open:

![An expired room with Renew (1), the three-dot button (2), and its menu open on Delete (3)](images/find-and-join-rooms-expired-card.svg)

Related: [Renew an expired room](#renew-an-expired-room), [Edit a room](manage-a-room.md#edit-a-room).

## Troubleshooting

### Your rooms do not load

The page reads "Couldn't load your conferences" when the list does not arrive.

1. Check your internet connection.
2. Select **Try again**.

### A room is missing from your list

A private room shows only to its creator, the people invited and the admins. See [Choose who can see a room](create-a-conference.md#choose-who-can-see-a-room). An expired room shows only to its creator.

1. Select **Show expired** if the room is yours and has expired.
2. Ask the creator of any other room to invite you or to send you the link.

### You see an error on the join screen or in the room

For camera, microphone and connection errors, a locked room, or a host who did not let you in, see [Troubleshooting](in-a-meeting.md#troubleshooting) in In a meeting.
