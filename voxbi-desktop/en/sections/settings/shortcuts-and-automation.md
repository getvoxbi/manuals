---
title: Shortcuts and automation
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [keyboard shortcuts, global shortcuts, change a shortcut, meeting shortcuts, single-key shortcuts, automation links, Shortcuts and Siri, read your status, Spotlight search]
legal: []
locale: en
---

## Change a keyboard shortcut

The entry **Shortcuts and automation** is in the desktop app only, not in a web browser.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Shortcuts and automation**.
2. Under **Keyboard shortcuts**, select the key button (1) at the right of the shortcut. It reads **Press a key**.
3. Press the new combination, or Escape to cancel. A function key such as F8 works alone; any other key needs Command, Control, Alt or Shift.
4. If **Not available** appears next to the key button, read the message under the row, then select a key under **Try one of these**.

If **Accessibility permission needed** shows, select **Open Accessibility settings** and turn Voxbi on, so shortcuts can call text selected in other apps.

![Shortcuts and automation in the Mac app: Reject call key button (1), In a meeting shortcuts, Call a number copy icon (2) and Spotlight switch (3).](images/shortcuts-and-automation-overview.svg)

Related: [Set keyboard shortcuts](../main-interface/notifications-and-desktop-app.md#set-keyboard-shortcuts), [Turn single-key meeting shortcuts off or on](#turn-single-key-meeting-shortcuts-off-or-on).

## Turn single-key meeting shortcuts off or on

In a meeting, you hold Space to talk while muted, and press ? to show the list of meeting shortcuts.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Shortcuts and automation**.
2. Under **In a meeting**, turn **Single-key shortcuts** off or on. It is on by default.

Related: [Turn your camera and microphone on or off](../conference/in-a-meeting.md#turn-your-camera-and-microphone-on-or-off), [Change a keyboard shortcut](#change-a-keyboard-shortcut).

## Control Voxbi from Shortcuts and other apps

**Automation links** lists links for the Shortcuts app, Siri or any app that opens links, each for one action.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Shortcuts and automation**.
2. Under **Automation links**, select the copy icon (2) at the right end of your action's row, such as **Call a number**.
3. In the Shortcuts app or another tool, add a step that opens a link, and paste it.
4. If you copied **Call a number**, replace all of `+352123456` with the number. Write a leading `+` as `%2B`, because Voxbi drops a plain `+`.
5. If you copied **Set your presence status**, replace `(your status)` with a status name from your status changer.
6. Optional: add a sub-status or location, as in `voxbi://status?status=Meeting&substatus=Client&location=Office`.
7. Run the shortcut. If a status or mute link fails, a yellow message says why.

| Link | What it does |
|---|---|
| `voxbi://call?number=%2B442079460155` | Brings Voxbi to the front and calls the number. |
| `voxbi://answer` | Answers the ringing call. |
| `voxbi://hangup` | Ends your call. Does nothing while you have 2 or more calls. |
| `voxbi://mute?enabled=toggle` | Mutes or unmutes your call. `true` or `false` instead of `toggle` sets it. |
| `voxbi://dnd?enabled=toggle` | Turns do not disturb on or off, if your account has it. |
| `voxbi://status?status=Available` | Sets your status. |
| `voxbi://search` | Opens the search window. |
| **Read your status and availability** | Copies a command, not a link, that returns your status and availability while Voxbi is open and the local server is on. |

> [!WARNING]
> The command of the last row carries your access token, so treat it like a password.

Related: [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status), [Choose a sub-status](../main-interface/status-and-do-not-disturb.md#choose-a-sub-status), [Turn do not disturb on or off](../main-interface/status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off).

## Turn Spotlight search on or off {#turn-on-spotlight-search}

In the Mac app, Spotlight can find your contacts, colleagues, recent calls, and Voxbi pages and settings.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Shortcuts and automation**.
2. Turn **Find Voxbi in Spotlight** (3) off or on. It is on by default, and turning it off or signing out removes everything Voxbi added.
3. Press Command-Space and type a name. People appear by name; pages and settings start with "Voxbi".

A result opens Voxbi on that person, page or form.

Related: [Search for a colleague, contact or call](../main-interface/search-and-assistant.md#search-for-a-colleague-contact-or-call).

## Troubleshooting

### Shortcuts and automation is missing from Settings

You are in a web browser. Open the Mac app instead.

### Keyboard shortcuts or Find Voxbi in Spotlight is missing

Both show only if you make calls in Voxbi. Ask your administrator to turn on calls for you (Allow telephony).
