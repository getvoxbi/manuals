---
title: Colleague actions
manual: voxbi-desktop
section: voxbi
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [call a colleague, video call, call pickup, pick up a call, notify when available, start a conference, invite to a meeting, copy extension number]
legal: []
locale: en
---

## Call a colleague

1. In the sidebar, select **Voxbi** (the two-people icon).
2. Point to your colleague's card. A phone icon appears at its right edge.
3. Select the phone icon (1) or right-click the card and select **Call** (2).

   The menu opens at the pointer (2):

   ![Tom Reuter's card with the phone icon at its right edge marked 1 and the open right-click menu marked 2](images/colleague-actions-card-menu.svg)

A call card marked **Calling** appears at the top right, under the top bar. Selecting the card itself does not start a call.

Related: [Start a video call with a colleague](#start-a-video-call-with-a-colleague), [Transfer a call now](../main-interface/transfer-a-call.md#transfer-a-call-now), [Nothing happens when you select Call or Video call](#nothing-happens-when-you-select-call-or-video-call).

## Start a video call with a colleague

The phone icon on the card starts a call without video.

1. In the sidebar, select **Voxbi**.
2. Right-click your colleague's card.
3. Select **Video call**.
4. Optional: On first use in a browser, your browser asks whether Voxbi may use your camera. Allow it.
5. Optional: On first use in the Mac app, macOS asks whether Voxbi may use the camera. Allow it.

A call card marked **Calling** opens at the top right with your camera preview.

Related: [Call a colleague](#call-a-colleague), [Camera](../getting-started/permissions.md#camera), [Share your camera or screen](../main-interface/answer-and-manage-calls.md#share-your-camera-or-screen).

## Pick up a colleague's ringing call

This works only if your administrator turned on call pickup for your group.

1. In the sidebar, select **Voxbi**.
2. Find the card with a pulsing phone icon with an arrow at its right edge (2).

   In the [**Big cards**](find-colleagues.md#change-how-the-list-is-displayed) view, a colored card also blinks and reads **Ringing** (1):

   ![Marc Schmidt's card reading Ringing, marked 1, with the pickup icon at its right edge, marked 2](images/colleague-actions-pick-up.svg)

3. Select that icon (2) or right-click the card and select **Pick up the call ringing for Marc Schmidt** (with your colleague's name). The call moves from your colleague's phone to a call card at the top right.

If the call stops ringing as you select the icon, Voxbi calls your colleague instead.

Related: [The pickup icon does not appear](#the-pickup-icon-does-not-appear), [Call a colleague](#call-a-colleague), [Change how the list is displayed](find-colleagues.md#change-how-the-list-is-displayed).

## Get notified when a colleague is available

1. In the sidebar, select **Voxbi**.
2. Right-click the card of a colleague who is not available.
3. Select **Notify me when available**. A bell icon appears on the card.
4. Optional: On first use in a browser, your browser asks whether Voxbi may use notifications. Allow it.
5. Optional: To cancel, right-click the card and select **Stop availability alert**. The bell icon disappears.

When your colleague has no call and an available status, Voxbi chimes and shows **Now available** at the bottom right. The alert goes off once and turns off when you sign out.

Related: [Notify me when available is missing](#notify-me-when-available-is-missing), [Turn action sounds on or off](../settings/alerts-and-sounds.md#turn-action-sounds-on-or-off), [Notifications](../getting-started/permissions.md#notifications).

## Start a conference with a colleague

1. In the sidebar, select **Voxbi**.
2. Right-click your colleague's card.
3. Select **Start conference**. **Joining conference** opens.
4. Optional: On first use, your browser or macOS asks whether Voxbi may use your camera and microphone. Allow it.
5. Below the preview, select **Join**. The meeting opens.

Voxbi invites your colleague to a private room, such as `Conference (Marc Schmidt)`, that only you, its admins and invited colleagues see in **Conference**. If your colleague declines or ignores the invite, a notice appears at the top right for 15 seconds.

Related: [Invite a colleague to the meeting you are in](#invite-a-colleague-to-the-meeting-you-are-in), [Join from an invitation](../conference/conference-invitations.md#join-from-an-invitation), [Leave a meeting](../conference/in-a-meeting.md#leave-a-meeting).

## Invite a colleague to the meeting you are in

**Invite to meeting** shows only in a Voxbi room you created or whose [details](../conference/manage-a-room.md#check-the-details-of-a-room) list you under **Admins**.

1. While in the meeting, select **Voxbi** in the sidebar. The meeting shrinks to a small window at the bottom right.
2. Right-click your colleague's card.
3. Select **Invite to meeting**. A message at the bottom right reads "Invite sent to Marc Schmidt", "Already in the conference: Marc Schmidt" or "Not online right now: Marc Schmidt".

Your colleague then also sees the room in **Conference**.

Related: [Start a conference with a colleague](#start-a-conference-with-a-colleague), [Keep a meeting open in a small window](../conference/in-a-meeting.md#keep-a-meeting-open-in-a-small-window), [Add people to a room](../conference/manage-a-room.md#add-people-to-a-room).

## Copy a colleague's number

1. In the sidebar, select **Voxbi**.
2. Right-click your colleague's card.
3. Select **Copy number**. Voxbi copies the extension number, such as `102`, without a message.
4. Paste the number where you need it.

Related: [Call a colleague](#call-a-colleague), [Search the list by name or extension](find-colleagues.md#search-the-list-by-name-or-extension).

## Troubleshooting

### Nothing happens when you select Call or Video call

Your phone connection is down, calling is off on your account, or **Video call** has no camera access.

1. Wait 6 seconds, then check under the top bar. If **Reconnecting…** shows at the top left of the content area, wait until it clears and call again.
2. If **Phone connection unauthorized** shows at the top left or **Phone not set up** at the top right, see [Read connection and call quality notices](../main-interface/notifications-and-desktop-app.md#read-connection-and-call-quality-notices).
3. Point to a card. If no phone icon appears at its right edge, ask your administrator whether calling is turned on for your account.
4. For **Video call** in a browser, open your browser's settings for this site and allow the camera. In most browsers, the icon at the left end of the address bar opens them.
5. For **Video call** in the Mac app, open the privacy settings of your Mac and allow Voxbi to use the camera.
6. If you have no camera, select **Call** instead.

### The pickup icon does not appear

The pickup icon shows only for colleagues in your group in Cockpit, and only if that group allows call pickups.

1. Check that you are not calling that colleague yourself.
2. Ask your administrator whether your group in Cockpit allows call pickups and includes your colleague.

### Notify me when available is missing

Your colleague already has an available status with no call, or Voxbi has no status for them. Call them instead.

### Could not start the conference

Voxbi could not create the room. Check your connection and select **Start conference** again.
