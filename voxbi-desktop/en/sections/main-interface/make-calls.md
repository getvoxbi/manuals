---
title: Make calls
manual: voxbi-desktop
section: main-interface
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [make a call, dial a number, dialer, keypad, dialpad, outgoing number, call from another number, call back, redial, latest calls, call selected number]
legal: []
locale: en
---

## Dial a number

A typed number sits in the number field (1), above the **Dialpad** button (2) and the green call button with its phone icon (3).

![Top of the sidebar with a number typed: the number field, the Dialpad button and the green call button, numbered 1 to 3](images/make-calls-sidebar-dialer.svg)

1. In the sidebar, select the number field under the Voxbi logo.
2. Type a number, or 2 or more letters of a name.
3. Press Enter, or select the green call button under the field at the right. A call card marked **Calling**, with a **Cancel** button, appears at the top right under the top bar.
4. If your browser or macOS asks whether Voxbi may use your microphone, allow it.

When the other person answers, the tag changes to **Connected** and **Cancel** changes to **Hang up**.

| In the number field | Enter or the call button does this |
|---|---|
| A name that matches someone | Calls the first person in the list of **Recent calls**, **Extensions** and **Contacts** under the field. Select another person in the list to call them instead. |
| Nothing | Fills in the last number you called. Press Enter again to call it. |
| `###` | Pulls an active call from another device of yours to this one. |
| `*` and a colleague's extension number | Picks up that colleague's ringing call, if the colleague is in your group. |

Related: [Handle several calls at once](answer-and-manage-calls.md#handle-several-calls-at-once), [Control a call on your deskphone](answer-and-manage-calls.md#control-a-call-on-your-deskphone).

## Use the keypad

1. In the sidebar, select **Dialpad** (the keypad icon), left of the green call button. If the sidebar is a narrow strip of icons, select **Make a call** (the keypad icon) at its top.
2. On the keypad that opens, select the keys of the number. For `+`, hold `0` for half a second.
3. Optional: To delete the last digit, select the backspace button right of **Call**.
4. Select **Call**, at the bottom left of the keypad. A call card marked **Calling** appears at the top right under the top bar.
5. If your browser or macOS asks whether Voxbi may use your microphone, allow it.

The keypad stays open after the call starts. To close it, select anywhere outside it.

Related: [Send keypad tones during a call](answer-and-manage-calls.md#send-keypad-tones-during-a-call), [Collapse or expand the sidebar](get-around.md#collapse-or-expand-the-sidebar).

## Choose the line you call from

If your administrator gave you other work numbers, your name shows above the number field. In the open list, each company line shows its name and number, or only its number if it has no name (1).

![The open list above the number field: your name and extension first, then two company lines, with the main line marked 1](images/make-calls-identity-open.svg)

1. At the top of the sidebar, select your name above the number field. A list opens with your name and extension first, then your other lines.
2. Select the line whose number you want people outside the company to see. The list closes, and its name or number shows above the number field until you change it.
3. Optional: To call from your default number again, select the line above the number field, then select your name, the first entry in the list.

Related: [Dial a number](#dial-a-number), [Turn do not disturb on or off](status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off).

## Call a number you selected

This works in the Mac app only, not in a web browser.

1. In the top bar, select **Settings** (the gear icon at the right), then select **Shortcuts and automation**.
2. Under **Keyboard shortcuts**, if a box titled **Accessibility permission needed** shows, select **Open Accessibility settings** in it. System Settings opens.
3. In System Settings, enable Voxbi under Privacy & Security, then Accessibility. If Voxbi is missing there, add it with the `+` button.
4. In another app, select the number, or copy it.
5. Press `Cmd+Shift+F8`. Voxbi comes to the front and opens **Call number?** with the number.
6. Check the number, then select **Call**. A call card marked **Calling** appears at the top right under the top bar.

Related: [Set keyboard shortcuts](notifications-and-desktop-app.md#set-keyboard-shortcuts), [Open phone links in Voxbi](../settings/calling.md#open-phone-links-in-voxbi).

## Call back from your latest calls

1. In the top bar, select **Settings** (the gear icon at the right), then select **Calling**.
2. Turn on the **Latest calls in the sidebar** switch. Once your history has a call, **Latest calls** shows near the bottom of the sidebar, above the status changer.
3. In **Latest calls**, select the person. A menu opens.
4. Select **Call**. A call card marked **Calling** appears at the top right under the top bar.

With **Latest calls** turned on, the first call (1) has its menu open with **Call** (2).

![Latest calls at the bottom of the sidebar, with the menu of the first call open and Call marked 2](images/make-calls-latest-calls.svg)

Related: [Show your latest calls in the sidebar](../settings/calling.md#show-your-latest-calls-in-the-sidebar), [Call back from the history](../history/browse-call-history.md#call-back-from-the-history).

## Troubleshooting

### The number disappears, but no call starts

Voxbi has no connection to the phone system, and after 6 seconds a notice shows under the top bar.

1. If **Reconnecting…** shows at the top left, wait until it goes away, then call again.
2. If **Phone connection unauthorized** or **Phone not set up** shows, follow [Read connection and call quality notices](notifications-and-desktop-app.md#read-connection-and-call-quality-notices).
3. If **Microphone access is blocked** shows under the top bar, follow [Microphone](../getting-started/permissions.md#microphone).

### There is no number field

The sidebar is collapsed to a strip of icons, or calls are off for your account.

1. Right-click an empty part of the sidebar and select **Expand sidebar**. The number field comes back.
2. If **Expand sidebar** is missing, make the window wider.
3. If the sidebar has no **Make a call** keypad icon at its top, ask your administrator to turn on calls for your account.

### "No callable number found" appears

1. Check the spelling of the name, then select the person in the list.
2. If the person is missing, type their number.

### Dialing `###` or another code fails

| Message | What to do |
|---|---|
| `No call to pick up from another device` | Answer the call on your other device, then dial `###`. |
| `You cannot pick up calls for extension 104` | Ask your administrator to let you pick up this colleague's calls. |
| `Voxbi does not know the code ###123` | Dial `###` alone, with nothing after it. |

### `Cmd+Shift+F8` does not call the selected number

Without Accessibility permission, Voxbi offers the text you last copied, not your selection.

1. If **Accessibility permission needed** shows in **Settings** > **Shortcuts and automation**, select **Open Accessibility settings**. In System Settings, enable Voxbi under Privacy & Security, then Accessibility.
2. Select or copy the number again, then press `Cmd+Shift+F8`.

Related: [Copy a report for your administrator](../settings/diagnostics.md#copy-a-report-for-support), [A shortcut does nothing](notifications-and-desktop-app.md#a-shortcut-does-nothing).
