---
title: Colleague actions
manual: voxbi-desktop
section: voxbi
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [call a colleague, video call, pick up a call, answer a colleague's phone, call pickup, notify when available, availability alert, invite to a meeting, start a conference, copy extension number]
legal: []
locale: en
---

## Call a colleague

1. In the sidebar, select **Voxbi** (the two-people icon).
2. Point to your colleague's card. A phone icon appears at its right edge.
3. Select the phone icon (1). Or right-click the card and select **Call** (2).

   Look for the phone icon at the card's right edge (1) and the menu below the card (2):

   ![Tom Reuter's card with the phone icon at its right edge marked 1 and the right-click menu open below it marked 2](images/colleague-actions-card-menu.svg)

A call card marked **Calling** appears at the top right of the window. Selecting your colleague's card does not start a call. If you are already on a call, Voxbi puts that call on hold first.

Related: [Start a video call with a colleague](#start-a-video-call-with-a-colleague), [Transfer a call now](../main-interface/transfer-a-call.md#transfer-a-call-now), [Nothing happens when you select Call](#nothing-happens-when-you-select-call).

## Start a video call with a colleague

To add video, use the menu: the phone icon on the card starts a call without video.

1. In the sidebar, select **Voxbi**.
2. Right-click your colleague's card.
3. Select **Video call**.
4. If asked for camera access, allow it. A call card marked **Calling** appears.

Related: [Call a colleague](#call-a-colleague), [Camera](../getting-started/permissions.md#camera), [Share your camera or screen](../main-interface/answer-and-manage-calls.md#share-your-camera-or-screen).

## Pick up a colleague's ringing call

1. In the sidebar, select **Voxbi**.
2. Find the card with a phone icon with an arrow at its right edge, visible before you point to the card. Colored [big cards](find-colleagues.md#change-how-the-list-is-displayed) also read **Ringing**.
3. Select that icon. Or right-click the card and select **Pick up the call ringing for Marc Schmidt** (with your colleague's name).

   Look for both signs while the call rings, the label (1) and the icon (2):

   ![Marc Schmidt's card reading Ringing, marked 1, with the pick-up icon at its right edge, marked 2](images/colleague-actions-pick-up.svg)

The call opens on your screen like a call you placed. Once the call stops ringing, the icon calls your colleague instead.

Related: [The pick-up button does not appear](#the-pick-up-button-does-not-appear), [Call a colleague](#call-a-colleague).

## Get notified when a colleague is available

1. In the sidebar, select **Voxbi**.
2. Right-click your colleague's card.
3. Select **Notify me when available**.
4. If your browser asks to show notifications, allow it.

A message confirms the alert, and a bell icon appears on the card.

When your colleague becomes available, a message with their name and "Now available" appears, with a desktop notification and a short sound. The message stays until you close it. Available means no call, ringing included, and a status your administrator counts as available (the card does not say which).

The alert goes off once, then turns itself off. To cancel it before then, right-click the card and select **Stop availability alert**.

Keep Voxbi open: the alert cannot go off while Voxbi is closed. Signing out turns it off.

Related: [Notify me when available is missing](#notify-me-when-available-is-missing), [Turn action sounds on or off](../settings/advanced.md#turn-action-sounds-on-or-off), [Notifications](../getting-started/permissions.md#notifications).

## Start a conference with a colleague

1. In the sidebar, select **Voxbi**.
2. Right-click your colleague's card.
3. Select **Start conference**.

Voxbi creates a private meeting room named after your colleague, such as "Conference (Marc Schmidt)", and invites them. Only people you invite see the room in their list. The **Conference** page opens with you in the meeting.

Related: [Invite a colleague to the meeting you are in](#invite-a-colleague-to-the-meeting-you-are-in), [Join from an invitation](../conference/conference-invitations.md#join-from-an-invitation), [Leave a meeting](../conference/in-a-meeting.md#leave-a-meeting).

## Invite a colleague to the meeting you are in

You must be in a Voxbi meeting you created, for example with **Start conference**, or be listed under **Admins** in the [room's details](../conference/manage-a-room.md#check-the-details-of-a-room). Otherwise the menu has no **Invite to meeting**.

1. While you are in the meeting, select **Voxbi** in the sidebar. The meeting stays open in a small window.
2. Right-click your colleague's card.
3. Select **Invite to meeting**.

A message tells you the result, for example "Invite sent to Marc Schmidt". It can also read "Already in the conference: Marc Schmidt" or "Not online right now: Marc Schmidt".

Related: [Start a conference with a colleague](#start-a-conference-with-a-colleague), [Add people to a room](../conference/manage-a-room.md#add-people-to-a-room), [Remove someone from a room](../conference/manage-a-room.md#remove-someone-from-a-room).

## Copy a colleague's number

1. In the sidebar, select **Voxbi**.
2. Right-click your colleague's card.
3. Select **Copy number**.
4. Paste the number where you need it. No message confirms the copy.

Voxbi copies the extension number, such as `102`.

Related: [Call a colleague](#call-a-colleague), [Search the list by name or extension](find-colleagues.md#search-the-list-by-name-or-extension).

## Troubleshooting

### Nothing happens when you select Call

Voxbi cannot place calls right now. After 6 seconds without a connection, a notice under the top bar says why.

1. If **Reconnecting…** shows next to the sidebar, wait until it disappears, then call again.
2. If **Phone connection unauthorized** shows there, or **Phone not set up** at the top right of the window, see the fix in [Read connection and call quality notices](../main-interface/notifications-and-desktop-app.md#read-connection-and-call-quality-notices).
3. If there is no notice and you did not close one with its X, wait 10 seconds, then point to a card. If no phone icon appears, ask your administrator whether calling is turned on for your account.

### The pick-up button does not appear

Pick-up works only for colleagues in your first group in Cockpit, if that group allows call pickups. Ask your administrator to check both.

### Notify me when available is missing

Your colleague counts as available already, or Voxbi does not know their status (the card then has no status icon beside its number or name). Call them instead.
