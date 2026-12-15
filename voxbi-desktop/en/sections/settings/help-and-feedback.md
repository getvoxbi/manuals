---
title: Help and feedback
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [help, user guide, tutorial, diagnostics, version number, check for updates, release notes, what is new, open source licenses, report a bug, send feedback, support ticket]
legal: []
locale: en
---

## Get help with a problem

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Help and feedback**.
2. Under **Get help**, select the button for what you need.

| Button | What it does |
|---|---|
| **Open the user guide** | Closes Settings and opens the user guide beside the page. |
| **Replay tutorial** | Closes Settings and starts the one-minute tour of the main pages. |
| **Open diagnostics** | Opens **Diagnostics**, which checks your connection, devices and call path. |

Related: [Open the user guide](../main-interface/get-around.md#open-the-user-guide), [Replay the tutorial](../main-interface/get-around.md#replay-the-tutorial), [Check the status of Voxbi services](diagnostics.md#check-the-status-of-voxbi-services).

## Send feedback

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Help and feedback**.
2. In the **Send feedback** row under **Tell us**, select **Write**. The form opens below the row, and it is already open if you left a draft.
3. Optional: To keep the app in view, select **Open in side panel** (1). Settings closes, and the form opens in a side panel.
4. Type a short title for the bug or idea in **Summary** (2), the first field of the form. **Send** turns on.
5. Optional: In **Details**, below **Summary**, write what happened and what you expected.
6. Optional: To add up to 3 screenshots, select **Add image** (3) under **Screenshots**, drag images onto the form, or paste one.
7. Select **Send**. A banner above **Send** shows your ticket number for 5 seconds, for example `Ticket #4821 sent`, and the form clears.

Below **Screenshots**, the form names the email address that gets updates about the ticket. Your summary and details stay in the form until you send them or sign out.

![Send feedback open under Tell us: Hide and Open in side panel (1), empty Summary (2), Details, and Add image under Screenshots (3).](images/help-and-feedback-feedback-form.svg)

Related: [Your feedback could not be sent](#your-feedback-could-not-be-sent), [Get help with a problem](#get-help-with-a-problem).

## Read the release notes

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Help and feedback**.
2. Under **What's new**, read the notes of the current release. Its header shows the version number, and **Current version** when it is the version you run.
3. Read the tag in front of each change: **New**, **Improved** or **Fixed**.
4. Optional: To read older releases, select **All release notes** below the current release. **Hide older releases** hides them again.

Related: [Check your version and updates](#check-your-version-and-updates), [The release notes do not load](#the-release-notes-do-not-load), [Open a page, a setting or an action from search](../main-interface/search-and-assistant.md#open-a-page-a-setting-or-an-action-from-search).

## Check your version and updates

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Help and feedback**.
2. At the top right, read the line that starts with `Voxbi` (1), for example `Voxbi v2.14.0 · macOS`. The number after `v` is your Voxbi version.
3. In the Mac app, read the middle part of the line (1), for example `macOS app 2.1.4`. It is the version of the Mac app on your computer.
4. Optional: In the Mac app, select **Check for updates** (2) in the **Updates** row under **About**. A message shows in the row.

| Message | What to do |
|---|---|
| **You are on the latest version** | Nothing. Your Mac app is up to date. |
| `Version 2.1.5 is available` | In the **Update available** dialog that opens, select **Update now**. Voxbi installs the update and restarts. **Later** closes the dialog. |
| **Could not check for updates** | Check that your computer is online, then select **Check for updates** again. |

The Mac app also opens the **Update available** dialog when it finds an update by itself.

![Help and feedback in the Mac app: version line in the header (1) and the About group with Updates and Check for updates (2).](images/help-and-feedback-about.svg)

Related: [Update the desktop app](../main-interface/notifications-and-desktop-app.md#update-the-desktop-app), [The update could not be installed](#the-update-could-not-be-installed).

## Review open source licenses

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Help and feedback**.
2. In the **Open source** row under **About**, select **Show**. The list shows each package with its version and license.
3. Optional: In **Search packages**, type a package name or a license name. The list shows only the packages that match.
4. Optional: To open a project's website in a new tab, select its package name. A name that is not a link has no website.
5. Optional: To read a license, select a license badge that shows a square with an arrow, such as **Custom license**. The license text opens in a window.
6. Optional: To copy the whole list, select **Copy license list**. The button reads **Copied** for 1.6 seconds.

Related: [Check your version and updates](#check-your-version-and-updates).

## Troubleshooting

### Voxbi says it isn't connected to its server

Voxbi lost its live connection and did not send the ticket. What you wrote stays in the form.

1. Check that your computer is online.
2. In the list on the left of Settings, select **Diagnostics**, then find the **Signaling** tile under **Services**.
3. When **Signaling** reads **Connected**, select **Send** again.
4. If **Signaling** stays **Disconnected**, see [Check the status of Voxbi services](diagnostics.md#check-the-status-of-voxbi-services).

### Your feedback could not be sent

A banner above **Send** gives the reason for 5 seconds. What you wrote stays in the form.

| Message | What to do |
|---|---|
| `Couldn't send your feedback. Please try again.` | Select **Send** again. If it fails again, remove the screenshots with the X on each, then select **Send**. |
| `You just sent feedback. Please wait a moment before sending more.` | Wait a moment, then select **Send** again. |
| `Your ticket may already have been sent, but Voxbi didn't get a confirmation. Check your email before sending it again.` | Look for an email about the ticket. Send again only if none came. |

### A screenshot is not added

Voxbi adds PNG, JPEG, WebP and GIF images and skips other files with no message. For the problems below, a banner above **Send** gives the reason for 5 seconds.

| Message | What to do |
|---|---|
| `You can attach up to 3 images.` | Remove a screenshot with its X, then add the new one. |
| `That image is too large, even after resizing.` | Add a smaller image. |
| `That image couldn't be read.` | Take the screenshot again and add the new file. |

### The release notes do not load

**What's new** shows **Could not load the release notes** and has no button to try again. In the list on the left, select another entry, then **Help and feedback** again, and Voxbi tries again.

### The update could not be installed

In the Mac app, the **Update available** dialog shows `The update could not be installed. Try again from Settings → Help and about.` when the download or install fails. Select **Update now** again, or **Check for updates** in **Help and feedback** if you closed the dialog.
