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

The sidebar top holds the work number you call from (1), the number field (2), the keypad button (3) and the green call button (4).

![Top of the sidebar: the work number you call from, the number field, the keypad button and the green call button, numbered 1 to 4](images/make-calls-sidebar-dialer.svg)

1. In the sidebar, select the number field.
2. Type or paste a number, or type part of a name.
3. Press Enter or select the call button. If you typed a name, select the person in the list under the field instead.

A call card with the tag **Calling** appears at the top right of the window, under the top bar. You can drag it. If you were already on a call, that call goes on hold.

With a name, Enter calls the first person in the list. To call your last number again, press Enter twice in the empty field.

The field also takes `###`, to take over your call from another device, and `*` plus an extension, to pick up a colleague's ringing call.

Related: [Handle several calls at once](answer-and-manage-calls.md#handle-several-calls-at-once).

## Use the keypad

1. In the sidebar, select the keypad button, left of the call button. If the sidebar is a narrow strip of icons, select the keypad icon at its top.
2. Select the keys of the number. For `+`, hold `0` for half a second.
3. Optional: To fix a mistake, select the backspace key right of **Call**. To start again, select the x at the right end of the number, at the top of the keypad.
4. Select **Call**. A call card marked **Calling** appears at the top right of the window.

The keypad stays open. To close it, select anywhere outside it. Drag its background to move it.

During a connected call, the keys send tones to the other side instead, for menus such as "press 1 for sales".

Related: [Send keypad tones during a call](answer-and-manage-calls.md#send-keypad-tones-during-a-call).

## Choose the line you call from

A line is one of your work numbers: your own, your team's or the company's. It decides which number people see when you call them.

1. At the top of the sidebar, select the name or number above the number field.
2. Select a line. The top of the sidebar now shows that line.

In the open list, the company's main line is marked 1.

![The list of lines open at the top of the sidebar, with the company's main line marked 1](images/make-calls-identity-open.svg)

The first entry, your name and extension, calls from the number your administrator set as your default.

Your choice applies to every call you start, from any screen, until you change it, even after a restart. Choose before you call: a call keeps the line it started with.

People outside the company see the number of that line with your name. Colleagues see your extension.

To silence one line with do not disturb, select the icon at its right end in the open list. It is a moon on a Mac, a circle with a minus sign elsewhere; no icon means your account has no do not disturb.

If there is no name or number above the number field, you always call from your one line. To get another number, ask your administrator.

Related: [Dial a number](#dial-a-number).

## Call a number you selected

Use this for a number in an email or a web page, in the Mac app. If **Settings** > **Phone** has no **Keyboard shortcuts** block, you are in a browser, where this task does not work.

1. Before your first call this way, open **Settings** (the gear icon in the top bar) > **Phone**. Later calls start at step 3.
2. If it shows **Accessibility permission needed**, select **Open Accessibility settings** and turn on Voxbi in the list. Accessibility is the Mac permission that lets Voxbi copy text from other apps.
3. Select the number. If you cannot select it, copy it.
4. Press `Cmd+Shift+F8`.
5. In **Call number?**, check that the text is the number you want, then select **Call**, or **Cancel** to stop. A call card marked **Calling** appears at the top right of the window.

Related: [Set keyboard shortcuts](notifications-and-desktop-app.md#set-keyboard-shortcuts), [Open phone links in Voxbi](../settings/phone.md#open-phone-links-in-voxbi).

## Call back from your latest calls

1. If **Latest calls** is not at the bottom of the sidebar, turn on its switch in **Settings** (the gear icon in the top bar) > **Phone**.
2. In **Latest calls**, select the person.
3. In the menu that opens, select **Call**. A call card marked **Calling** appears at the top right of the window.

To see the call in your history instead, select **Open call detail** in that menu.

The list shows your 3 most recent calls: made, received and missed.

The list hides when the sidebar is collapsed or the window is too short. Expand the sidebar or make the window taller.

Related: [Call back from the history](../history/browse-call-history.md#call-back-from-the-history).

## Troubleshooting

### The number disappears, but no call starts

Look for one of these notices. **Reconnecting…** and **Phone connection unauthorized** show as a bar across the window under the top bar. **Phone not set up** shows as a notice at the top right.

| Notice | Do this |
|---|---|
| **Reconnecting…** | Wait until the notice goes away, then call again. |
| **Phone connection unauthorized** | See [Read connection and call quality notices](notifications-and-desktop-app.md#read-connection-and-call-quality-notices). |
| **Phone not set up** | Open **Settings** > **Diagnostics**, run the tests and send the report to your administrator. |

For the report, see [Copy a report for your administrator](../settings/diagnostics.md#copy-a-report-for-support).

If **Microphone access is blocked** shows under the top bar, allow the microphone: see [Microphone](../getting-started/permissions.md#microphone). If there is no notice at all, call again.

### There is no number field or keypad

Your sidebar is collapsed, or calling is off for your account. A collapsed sidebar is a narrow strip of icons. It collapses by itself when the window is narrow.

1. If the sidebar has a keypad icon, select it to dial.
2. Right-click an empty part of the sidebar and choose **Expand sidebar** to get the number field back. If that choice is missing, make the window wider.
3. If the sidebar has no keypad icon, ask your administrator to turn on calling for your account.

### The message "No callable number found" appears

No one in the list matches the name you typed.

1. Check the spelling, or type more of the name, and select the person in the list.
2. If the person is not listed, type their number instead.
