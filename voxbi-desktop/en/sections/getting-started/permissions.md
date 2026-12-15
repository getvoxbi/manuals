---
title: Permissions
manual: voxbi-desktop
section: getting-started
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [microphone access, camera access, screen recording, allow notifications, blocked microphone, privacy settings, call banners, site settings, mac contacts, accessibility access]
legal: []
locale: en
topic_titles: names
---

## Microphone

Voxbi needs your microphone for calls on this computer. Without it, no call connects, so nobody hears you: a call you place ends at once, and a call you answer disappears. Calls on your deskphone (the phone on your desk) still work.

On the Mac app, the Mac asks the first time you open Voxbi.

To allow it after you blocked it:

1. On the Mac app, select **Open microphone settings** (1) on the **Microphone access is blocked** banner under the top bar. In a browser, select the icon left of the address bar.

   ![The Microphone access is blocked banner in the Mac app, with the Open microphone settings button marked 1](images/permissions-mic-banner.svg)

2. On the Mac app, in System Settings > Privacy & Security > Microphone, switch Voxbi on. In a browser, allow the microphone for this site.
3. Select the gear icon at the right of the top bar, then **Diagnostics**, then **Run tests**. The microphone row reads `Microphone access is allowed and an input device works.` when it is fixed.

If the row says access is blocked, select **Open system settings** on it (Mac app) or repeat step 2. If it says no working microphone was found, connect one and select **Run again**.

Related: [Dial a number](../main-interface/make-calls.md#dial-a-number), [Answer or reject an incoming call](../main-interface/answer-and-manage-calls.md#answer-or-reject-an-incoming-call), [Test your microphone and speakers](../settings/audio-and-devices.md#test-your-microphone-and-speakers), [Run the diagnostic tests](../settings/diagnostics.md#run-the-diagnostic-tests).

## Camera

Voxbi uses your camera to send your video in a call with a colleague and in a meeting. Without camera access, you still place and answer calls and see the others in a call or a meeting, but they do not see you.

In a call with a colleague, Voxbi asks for the camera when you select the camera button, the first button in the call's button row. A meeting's join screen asks as soon as it opens.

1. If the Mac or the browser asks whether Voxbi may use the camera, allow it.
2. If you blocked it earlier: on the Mac app, open System Settings > Privacy & Security > Camera and switch Voxbi on. In a browser, allow the camera for this site from the icon left of the address bar.

When the camera works, a meeting's join screen shows your video instead of your picture. In a call, a small picture of you shows over your colleague's video once both cameras are on.

To start a video call, select **Voxbi** in the sidebar to see your colleagues, right-click one and select **Video call**. If nothing happens, allow the camera and try again.

On a meeting's join screen, a blocked camera also switches off the microphone. You can still join: turn the microphone back on with the first button at the bottom left of the preview, a crossed-out microphone while off.

Related: [Start a video call with a colleague](../voxbi/colleague-actions.md#start-a-video-call-with-a-colleague), [Share your camera or screen](../main-interface/answer-and-manage-calls.md#share-your-camera-or-screen), [Check your camera and microphone before joining](../conference/in-a-meeting.md#check-your-camera-and-microphone-before-joining).

## Screen sharing

Voxbi uses screen sharing to show your screen in a call with a colleague or in a meeting.

You allow it each time you share:

1. In a call with a colleague, select the screen-share button in the call's button row, between the camera and microphone buttons. In a meeting, select the screen-share button (a screen with an up arrow) in the row of buttons under the video.
2. In the browser's or the Mac's picker, choose the screen or window to share.

If you cancel the picker, or the browser or the Mac refuses, nothing happens and no message shows. Select the button again and choose a screen or window.

When the share starts, a meeting shows **You are sharing your screen** with **Stop sharing**. In a call, the screen-share button's tooltip reads `Stop sharing your screen`.

Related: [Share your camera or screen](../main-interface/answer-and-manage-calls.md#share-your-camera-or-screen), [Share your screen](../conference/in-a-meeting.md#share-your-screen).

## Notifications

Voxbi uses notifications to tell you about a call while Voxbi is in the background and about new chat messages.

Without notifications, calls still ring in Voxbi, but you lose the call banner (on the Mac app, with Accept and Decline).

The Mac or the browser asks right after you sign in.

In a browser, if you blocked notifications, the browser does not ask again. Open this site's settings from the icon left of the address bar, set Notifications to Allow, then reload Voxbi.

On the Mac app, to allow them after you blocked them:

1. Select **Open notification settings** on the **Call banners are not being shown** banner, or from the gear icon > **Alerts and sounds** > **Incoming call banner** (1). That row is there only while the Mac blocks Voxbi banners.

   ![The Calls group in Alerts and sounds on Mac with the Incoming call banner row and Open notification settings button marked 1.](images/permissions-incoming-call-banner.svg)

2. In System Settings > Notifications, select Voxbi and switch on Allow notifications.
3. Choose Banners or Alerts. Alerts stay on screen until you answer.

When you return to Voxbi, the **Incoming call banner** row is gone. If banners still do not show, check that Focus and Do Not Disturb are off on your Mac.

Related: [Incoming or missed calls show no banner](../main-interface/notifications-and-desktop-app.md#incoming-or-missed-calls-show-no-banner), [Get notified when a colleague is available](../voxbi/colleague-actions.md#get-notified-when-a-colleague-is-available), [Set meeting reminders](../calendar/meetings-and-reminders.md#set-meeting-reminders).

## Contacts, calendars and accessibility (Mac)

The Mac app can also ask for your contacts, your calendars and accessibility access. Calls work without any of them.

- Contacts: the Mac asks right after you sign in. Voxbi uses your Mac contacts to name callers and shows them in Contacts and search. If you decline, your Mac contacts do not appear in Voxbi.
- Calendars: the Mac asks only when you select **Allow access** in **Calendar** (in the sidebar) > the + button (**Add calendar** when no calendar is listed) > **From this Mac**.
- Accessibility: the Mac setting in System Settings > Privacy & Security > Accessibility that lets Voxbi copy text you selected in another app.

Only the **Call selected number** shortcut needs accessibility (`Cmd+Shift+F8` by default). The first time you use it, Voxbi shows **Accessibility permission needed**: select **Open Accessibility settings** and switch Voxbi on.

Related: [Add your Mac calendars](../calendar/add-calendars.md#add-your-mac-calendars), [Call a number you selected](../main-interface/make-calls.md#call-a-number-you-selected).
