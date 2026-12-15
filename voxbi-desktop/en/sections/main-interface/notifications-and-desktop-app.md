---
title: Notifications and the desktop app
manual: voxbi-desktop
section: main-interface
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [menu bar icon, tray, call popup, missed call, notification banner, keyboard shortcut, hotkey, update Voxbi, reconnecting, poor connection]
legal: []
locale: en
---

## Read connection and call quality notices

When Voxbi loses its connection to the phone system for more than 6 seconds, a notice appears under the top bar. **Reconnecting…** and **Phone connection unauthorized** show at the left of the page, **Phone not set up** at the top right.

| Notice | What it means | What you do |
|---|---|---|
| **Reconnecting…** | Voxbi is reconnecting. You cannot make or take calls. | Wait. The notice goes away when the connection is back. |
| **Phone connection unauthorized** | The phone system refuses Voxbi's connection. | Sign out of Voxbi and sign in again. If the notice comes back, ask your administrator, who manages Voxbi for your company. |
| **Phone not set up** | Your extension has no working phone setup. | In **Settings** (the gear icon) > **Diagnostics**, run the tests and send the report to your administrator. |

During a call, a notice next to the timer, such as **Reconnecting call…**, means the call has a problem. If Voxbi cannot fix it, the call ends with **Call ended: the connection could not be restored**: call the person back.

Related: [Run the diagnostic tests](../settings/diagnostics.md#run-the-diagnostic-tests), [Copy a report for your administrator](../settings/diagnostics.md#copy-a-report-for-support).

## Answer from the call popup

> [!NOTE]
> The rest of this chapter is about the Voxbi app for Mac. You have it if you installed Voxbi on a Mac: its icon then sits in the menu bar, at the top right of the screen. Voxbi in a browser tab has none of these features.

When a call comes in while the Voxbi window is closed or minimized, a call popup opens at the bottom right of your screen.

Look for **Answer** and **Reject** (1) and **Open app** (2).

![The call popup for an incoming call from Tom Reuter, with Answer, Reject and Open app.](images/notifications-and-desktop-app-call-popup-incoming.svg)

1. In the call popup, select **Answer** or **Reject**.
2. After you answer, the popup shows **Mute**, **Hold** and **Hang up** in place of **Answer** and **Reject**.
3. Optional: To go back to the Voxbi window, for example to manage several calls, select **Open app**.

To stop the popup from opening, in the top bar select **Settings** (the gear icon) > **Alerts and sounds**. Turn off the **Open the call popup automatically** switch, which is on by default. It stays off after a restart, and calls still ring in Voxbi.

Related: [Answer or reject an incoming call](answer-and-manage-calls.md#answer-or-reject-an-incoming-call), [Hold, mute and end a call](answer-and-manage-calls.md#hold-mute-and-end-a-call), [Handle several calls at once](answer-and-manage-calls.md#handle-several-calls-at-once), [The call popup does not open](#the-call-popup-does-not-open).

## Respond to a missed-call notification

If you miss a call while the Voxbi window is closed or minimized (behind other windows is not enough), macOS shows a **Missed call** banner.

On the banner, select **Call back** to call the number at once, without confirming. The Voxbi window comes to the front with the call. If it shows "Couldn't place the call to", Voxbi is not connected yet: try again in a moment from History, in the sidebar.

To see the call first, select **Open history** on the banner, or the banner itself: History opens, filtered to that number. If the banner is gone, call back from History.

Related: [Call back from the history](../history/browse-call-history.md#call-back-from-the-history), [Incoming or missed calls show no banner](#incoming-or-missed-calls-show-no-banner).

## Use the menu bar icon and quit

Closing the Voxbi window does not quit Voxbi. The Voxbi icon stays in the macOS menu bar, and your calls still ring.

1. In the menu bar at the top right of the screen, select the Voxbi icon, a slanted bar like a slash.
2. Select an item:

   | Item | What it does |
   |---|---|
   | **Open** | Brings back the Voxbi window. Double-clicking the icon does the same. |
   | **Search** | Opens search, to find colleagues, contacts and calls. |
   | **Make call** | Opens a small window where you dial a number. |
   | **Record a voice memo** | Starts a recording. If a submenu opens, select an entry in it. Shown only when voice memos are on for you. |
   | **Answer call** | Answers the ringing call. Shown while a call rings. |
   | **Hang up** | Ends your call. Shown while you are on one call. |
   | Your status, or **No status set** | Opens your statuses. Select one to set it. |
   | **Status changer** | Shows or hides your statuses in a small window of their own. |
   | **Do not disturb** | Turns do not disturb on or off. |
   | **Quit** | Quits Voxbi. During a call, **Quit Voxbi?** opens: select **Stay** to keep the call or **Quit anyway** to end it. |

If your status, **Status changer** or **Do not disturb** is missing, your administrator has not turned it on for you.

Related: [Set your status](status-and-do-not-disturb.md#set-your-status), [Turn do not disturb on or off](status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off), [Pin the status changer](status-and-do-not-disturb.md#pin-the-status-changer).

## Set keyboard shortcuts

The shortcuts work while Voxbi is in the background or its window is closed.

| Shortcut | Default | What it does |
|---|---|---|
| **Call selected number** | `⌘⇧F8` | Calls the number in your selection or on the clipboard. Asks you first. |
| **Accept call / Call selection** | `⌘⇧F9` | Answers the first ringing call. With no call, asks to call text selected in the Voxbi window. |
| **Reject call** | `⌘⇧F10` | Rejects the first ringing call. |

Or select a number in any app, then in the menu bar choose that app's name > Services > Call with Voxbi. Voxbi calls it at once, without asking.

To change a key, use the key button of the shortcut.

1. In the top bar, select **Settings** (the gear icon), then select **Shortcuts and automation**.
2. Scroll to **Keyboard shortcuts**.
3. Select the key button (1) of the shortcut. It reads **Press a key**.
4. Press the new combination, or Escape to cancel. F1 to F12 work alone; a letter or number needs Command, Control, Option or Shift.
5. If **Not available** appears next to the key button, read the message under the row, then select a key under **Try one of these**.
6. Optional: Under **In a meeting**, turn **Single-key shortcuts** (2) off or on. They are Space to talk and `?` to show the list of meeting shortcuts.

The key button now shows your new combination, and it works at once.

![Keyboard shortcuts in Settings: shortcut key button (1) and the Single-key shortcuts switch under In a meeting (2).](images/notifications-and-desktop-app-shortcuts-settings.svg)

Related: [Call a number you selected](make-calls.md#call-a-number-you-selected), [Answer or reject an incoming call](answer-and-manage-calls.md#answer-or-reject-an-incoming-call).

## Update the desktop app

Voxbi checks for a new version at launch and every 30 minutes until it finds one, then opens **Update available**. After **Later**, it opens again only after a restart or when you check yourself:

1. Finish any call you are on.
2. In the top bar, select **Settings** (the gear icon) > **Help and feedback**, then select **Check for updates**.
3. When **Update available** opens, select **Update now**. Voxbi installs the update and restarts.

To confirm, find the version **Update available** named in the version line at the top of **Settings** > **Help and feedback**.

Related: [Read the release notes](../settings/help-and-feedback.md#read-the-release-notes), [Check your version and updates](../settings/help-and-feedback.md#check-your-version-and-updates), [The update does not install](#the-update-does-not-install).

## Troubleshooting

### The call popup does not open

The Voxbi window is open, or the popup is turned off.

1. Close or minimize the Voxbi window, even if it is behind other windows.
2. In **Settings** (the gear icon) > **Alerts and sounds**, turn on **Open the call popup automatically**.

### Incoming or missed calls show no banner

macOS is blocking notifications from Voxbi.

1. In the top bar, select **Settings** (the gear icon), then select **Alerts and sounds**.
2. In **Incoming call banner**, select **Open notification settings**. The Notifications page of macOS System Settings opens.
3. In its list of apps, select Voxbi.
4. Allow notifications, and set the alert style to Banners or Alerts, not None.
5. Go back to Voxbi. **Incoming call banner** disappears when banners work again.

If the text under **Incoming call banner** says your organization turned notifications off, ask your administrator.

### A shortcut does nothing

Another app holds the key, or macOS does not let Voxbi read your selection.

1. In **Settings** > **Shortcuts and automation** > **Keyboard shortcuts**, look for **Not available** on the shortcut.
2. If it is there, select the key button and press another combination.
3. If **Open Accessibility settings** shows above the shortcuts, select it and turn Voxbi on. This lets Voxbi read text you select in other apps.

### The update does not install

During a call, **Update now** fails with "The update could not be installed."

1. Finish your call.
2. Select **Update now** again, or **Check for updates** in **Settings** > **Help and feedback**.
