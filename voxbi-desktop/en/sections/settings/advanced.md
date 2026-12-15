---
title: Advanced
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [start at login, open Voxbi at startup, microphone detection, on a call label, action sounds, automation links, Shortcuts and Siri, Spotlight search]
legal: []
locale: en
---

## Start Voxbi when you sign in to your computer

This option is on from the Mac app's first start.

1. Select the gear icon at the right end of the top bar, then **Advanced** in the menu on the left.
2. Turn **Start at login** (1) off or on. It applies at once, with no Save button.

The switch is the first one on the page:

![The Advanced page in the desktop app, with the Start at login switch marked 1](images/advanced-page.svg)

While on, Voxbi starts hidden at sign-in, and calls still ring. Only its icon shows, at the top right of the menu bar: a slanted bar with no text. To open Voxbi, select the icon, then **Open**.

Related: [Use the menu bar icon and quit](../main-interface/notifications-and-desktop-app.md#use-the-menu-bar-icon-and-quit), [An option on this page is missing](#an-option-on-this-page-is-missing).

## Choose how Voxbi reacts when another app uses your microphone

When an app such as Zoom uses your microphone, the desktop app asks whether to set your status to in a call. Colleagues then see **On a call** on your card on the **Voxbi** page. Callers still reach you.

![The question Voxbi shows when Zoom uses the microphone, with the buttons Yes, Yes, always and Never](images/advanced-mic-prompt.svg)

The question appears in the Voxbi window, or in its own small window when Voxbi is closed. Select an answer:

| Answer | What Voxbi does |
|---|---|
| **Yes** | Shows you as on a call this time. Asks again the next time this app uses the microphone. |
| **Yes, always** | Saves **Always set in a call** for this app, and shows you as on a call whenever it uses the microphone. |
| **Never** | Saves **Never ask** for this app. Stops asking and never shows you as on a call for it. |
| Close the question | Asks again the next time this app starts using the microphone. |

To change a saved answer:

1. Select the gear icon at the right end of the top bar, then **Advanced** in the menu on the left.
2. Under **Microphone detection**, find the app. The box appears after your first **Yes, always** or **Never**.
3. Select the X at the right of its row. The app leaves the list; the box disappears when the list is empty.
4. Start a new call in that app. Within 10 seconds, Voxbi asks again.

Related: [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status), [Find colleagues](../voxbi/find-colleagues.md), [Microphone](../getting-started/permissions.md#microphone), [Voxbi never asks about an app](#voxbi-never-asks-about-an-app).

## Turn action sounds on or off

Voxbi plays a short chime when:

- You send a time off or home office request.
- You create a calendar event.
- You approve or decline a colleague's request.
- A colleague you are waiting for becomes available.

Ringtones and call sounds do not change.

1. Select the gear icon at the right end of the top bar, then **Advanced** in the menu on the left.
2. Turn **Action sounds** off or on.

It follows your account to other computers and the web app.

Related: [Change how incoming calls sound](phone.md#change-how-incoming-calls-sound), [Ask for time off](../calendar/request-time-off.md#ask-for-time-off), [Get notified when a colleague is available](../voxbi/colleague-actions.md#get-notified-when-a-colleague-is-available).

## Control Voxbi from Shortcuts and other apps

In the desktop app on a Mac, **Shortcuts and automation** lists links for the Shortcuts app, Siri or any app that opens links. Each makes Voxbi do one thing.

1. Select the gear icon at the right end of the top bar, then **Advanced** in the menu on the left.
2. Under **Shortcuts and automation**, select the copy icon at the right end of your action's row, such as **Call a number**.
3. In the Shortcuts app or another tool, add its step that opens a URL, and paste the link.
4. If you copied **Call a number**, replace all of `+352123456` with the number. Write a leading `+` as `%2B`: Voxbi drops a plain `+`.
5. If you copied **Set your presence status**, replace `(your status)` with a status name from your status changer.
6. Optional: add `&substatus=` or `&location=` and a sub-status or location from the status changer, as in `voxbi://status?status=Meeting&substatus=Client&location=Office`.
7. Run the shortcut: Voxbi does what the table says. If a status or mute link fails while its window shows, a yellow message says why.

| Link | What it does |
|---|---|
| `voxbi://call?number=%2B442079460155` | Brings Voxbi to the front and calls the number. |
| `voxbi://answer` | Answers the ringing call. |
| `voxbi://hangup` | Ends your call. Does nothing while you have 2 or more calls. |
| `voxbi://mute?enabled=toggle` | Mutes or unmutes your call. Use `true` or `false` instead of `toggle` to set it. |
| `voxbi://dnd?enabled=toggle` | Turns do not disturb on or off. If nothing happens, do not disturb is not available on your account. |
| `voxbi://status?status=Available` | Sets your status. |
| `voxbi://search` | Opens the search window. |

Related: [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status), [Choose a sub-status](../main-interface/status-and-do-not-disturb.md#choose-a-sub-status), [Turn do not disturb on or off](../main-interface/status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off), [Open phone links in Voxbi](phone.md#open-phone-links-in-voxbi).

## Turn Spotlight search on or off {#turn-on-spotlight-search}

In the Mac app, Spotlight can find your contacts, colleagues, recent calls, and Voxbi pages and settings.

1. Select the gear icon at the right end of the top bar, then **Advanced** in the menu on the left.
2. Turn on **Find Voxbi in Spotlight**.
3. Press Command-Space and type a name. People appear by name; pages and settings start with "Voxbi".

A result opens Voxbi on that person, page or form. Turn the switch off to remove everything Voxbi added. Signing out does the same.

Related: [Search for a colleague, contact or call](../main-interface/search-and-assistant.md#search-for-a-colleague-contact-or-call).

## Troubleshooting

### Voxbi never asks about an app

Only the desktop app asks, and never about itself, macOS settings, or some audio and recording apps, such as Krisp, OBS and Loom.

If the app is listed under **Microphone detection**, select the X at the right of its row to be asked again.

### An option on this page is missing

| Option | Shows |
|---|---|
| Start at login, Shortcuts and automation | In the desktop app on a Mac |
| Find Voxbi in Spotlight | In the desktop app on a Mac, if you make calls in Voxbi |
| Microphone detection | In the desktop app, after you first answer **Yes, always** or **Never** |
| Action sounds | Everywhere |

1. If the page has no **Start at login**, you are in a web browser. Open the Mac app instead.
2. If **Find Voxbi in Spotlight** is missing and you make no calls in Voxbi, ask your administrator to turn on calls for you (Allow telephony).
3. If **Event Notifications** is missing, ask your administrator to turn on "Microsoft Teams Direct Routing". For its settings, see [Set meeting reminders](../calendar/meetings-and-reminders.md#set-meeting-reminders).
