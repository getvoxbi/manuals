---
title: Manage a room
manual: voxbi-desktop
section: conference
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [edit a conference room, rename a room, change the expiration date, private conference, invite someone again, remove a participant, room details, share link]
legal: []
locale: en
---

## Edit a room

You can edit the rooms you created.

1. In the sidebar, select **Conference**.
2. Under **My conferences**, on the room's card, select the three-dot button (the last button on the card), then select **Edit**.
3. Optional: Change **Conference name**, up to 80 characters.
4. Optional: Change **Expiration date** and the time next to it.
5. Optional: If the form has **Start date** (only before the room starts), change it and the time next to it.
6. Optional: Below the dates, the **Private conference** checkbox shows the room's current setting. Select it to show the room only to you and the people listed in Manage users, or clear it to show it to everyone in your company.
7. Select **Save**. The form closes without a message: check the new name, expiration date or start line on the card.

To reopen an expired room, select **Renew** on its card instead of editing it.

In the figure, the three-dot button (1) opens a menu that includes Manage users (2) and Edit (3).

![A room card with its three-dot button and the open menu, with Manage users and Edit marked, numbered 1 to 3](images/manage-a-room-manage-menu.svg)

Related: [Choose who can see a room](create-a-conference.md#choose-who-can-see-a-room), [Schedule a room for later](create-a-conference.md#schedule-a-room-for-later), [Renew an expired room](find-and-join-rooms.md#renew-an-expired-room).

## Add people to a room

1. In **Conference**, on your room's card, select the three-dot button, then select **Manage users**.
2. Select **Invite more**.
3. In **Invite users**, type a colleague's name and select it. Repeat for each person.
4. Optional: Select **Keep as invited user** so they can rejoin later from their Conference page and you can invite them again from Manage users. Without it, they get the invitation card once.
5. Optional: In **Add a message... (optional)**, type a message of up to 200 characters.
6. Select **Invite**. The dialog closes.

Each signed-in colleague gets an invitation card at the top right of their window, with your name, the room name and your message.

A moment later, a message such as **Invite sent to Anna Becker** appears at the bottom right of your window for each result.

**Already in the conference: Marc Schmidt** means Marc is in the room, so he got no card. **Not online right now: Tom Reuter** means Tom got no card.

Once the room has started, select the bell icon on his row in Manage users, left of the trash icon, to invite Tom again. If he has no row, use Invite more.

In the figure, each row has a bell icon (1) and a trash icon (2), and Invite more (3) is at the bottom.

![The Manage users dialog with three people, the bell and trash icons on a row, and Invite more, numbered 1 to 3](images/manage-a-room-manage-users.svg)

Related: [Join from an invitation](conference-invitations.md#join-from-an-invitation), [Invite colleagues](create-a-conference.md#invite-colleagues).

## Remove someone from a room

Remove takes effect at once.

1. In **Conference**, on your room's card, select the three-dot button, then select **Manage users**.
2. Optional: To find the person, type their name or extension number in **Search**. The list shows the first 5 people: to see the rest, select **Show 2 more participants** below it.
3. On the person's row, select the trash icon at the right end.

The person's row leaves the list. If the row is still there, the removal did not go through: select the trash icon again.

In a private room, a person who is in the room through the Voxbi app sees it close on their screen.

A private room leaves the person's Conference page. If the room is not private, everyone in your company still sees it, including the person you removed. To hide it from them, make the room private in [Edit a room](#edit-a-room).

Related: [Add people to a room](#add-people-to-a-room).

## Check the details of a room

1. In **Conference**, select the room's name at the top of its card. On your own rooms, you can also select the three-dot button, then **Room info**.
2. Check what you need:

   | Row | What it tells you |
   |---|---|
   | **Expires on** | When the room expires, and the time left while it is open. |
   | **Starts on** | When the room starts or started. |
   | **Creator** | Who created the room, when it is not you. |
   | **Connected** | Who is in the room now. |
   | **Invited users** | Who is invited. |
   | **Admins** | Colleagues who can manage the room, other than its creator and you. |

3. Optional: To send the room's link to someone, select **Copy share link**. The **Copy link** button on the card copies the same link.
4. Select **Join** to enter the room, or **Cancel** to close the details.

Related: [Join a room](find-and-join-rooms.md#join-a-room), [See who is in the room](in-a-meeting.md#see-who-is-in-the-room).

## Troubleshooting

### You do not see the three-dot button on a room

The three-dot button is only on the cards of rooms you created, under **My conferences**.

### The card still shows the old name or date after you save

The change was not saved, and the app shows no error.

1. On the card, select the three-dot button, then select **Edit**.
2. Make the change again and select **Save**.

The card has the expiration date but not its time. To check a time or **Private conference**, open **Edit**.

Related: [Edit a room](#edit-a-room).
