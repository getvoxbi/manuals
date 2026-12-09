---
title: About and feedback
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [version number, check for updates, release notes, what is new, open source licenses, report a bug, send feedback, support ticket]
legal: []
locale: en
---

> [!NOTE]
> Every topic here starts in Settings. Select the gear icon at the right end of the top bar. **About** and **Feedback** are near the bottom of the Settings sidebar, below **Advanced**.

## Check your version and updates

1. In the Settings sidebar, select **About**. The card at the top shows **Voxbi** and your version line.
2. Read the number after `v`, for example `v2.14.0 · macOS`. It is your Voxbi version, and Voxbi updates it by itself.
3. In the Mac app, read the middle part of the line, for example `macOS app 2.1.4`. It is the version of the Mac app on your computer.
4. Optional: In the Mac app, select **Check for updates** at the right end of the card. A message shows to the left of the button.

| Message | What to do |
|---|---|
| **You are on the latest version** | Nothing. Your Mac app is up to date. |
| `Version 2.1.5 is available` | In the **Update available** dialog that opens, select **Update now**. Voxbi installs the update and restarts, and the `macOS app` number in **About** is the new one. **Later** closes the dialog. |
| **Could not check for updates** | Check that your computer is online, then select **Check for updates** again. |

The Mac app also checks by itself at launch and every 30 minutes, and opens the **Update available** dialog when it finds an update.

In the Mac app, look for the version line (1), **Check for updates** (2) and the **Current version** mark (3).

![About in the Mac app: the version line, Check for updates at the right end of the card and the Current version mark, numbered 1 to 3](images/about-and-feedback-about-page.svg)

Related: [Update the desktop app](../main-interface/notifications-and-desktop-app.md#update-the-desktop-app), [The update could not be installed](#the-update-could-not-be-installed), [Open the user guide](../main-interface/get-around.md#open-the-user-guide), [Replay the tutorial](../main-interface/get-around.md#replay-the-tutorial).

## Read the release notes

1. In the Settings sidebar, select **About**. **Release notes**, the first tab below the top card, is open and shows one card per version with notes, or **No release notes yet.**
2. Find the card marked **Current version**, if one shows. It lists the changes in the version you run, and the cards above it are newer.
3. Read the tag in front of each change: **New**, **Improved** or **Fixed**.

In a web browser, a green notice at the top right, under the top bar, reads "Voxbi has been updated" after an update. Select "Show release notes" on it to reload the page with **About** open.

Related: [Check your version and updates](#check-your-version-and-updates), [The release notes do not load](#the-release-notes-do-not-load), [Open a page, a setting or an action from search](../main-interface/search-and-assistant.md#open-a-page-a-setting-or-an-action-from-search).

## Review open source licenses

1. In the Settings sidebar, select **About**, then **Open source**, the third tab below the top card. The **Open source packages** card lists each package with its version and license.
2. Optional: In **Search packages**, at the top of the card, type a package name or a license, for example `MIT`. The list shows only the packages that match.
3. Optional: To open a project's website in a new tab, select its package name. A name that is not a link has no website.
4. Optional: To read a license, select a license badge that shows a square with an arrow, such as **Custom licence**. The license text opens in a window.
5. Optional: To copy the whole list, select **Copy licence list** at the right of **Search packages**. The button reads **Copied** for 1.6 seconds.

Related: [Check your version and updates](#check-your-version-and-updates).

## Send feedback

1. In the Settings sidebar, select **Feedback**. The **Send feedback** card shows the form, and **Send** at its bottom right is off.
2. Optional: To keep the app in view, select **Open beside the page** at the top right of the card. Settings closes, and the form opens in a side panel at the right of the app.
3. Type a short title for the bug or idea in **Summary**, the first field of the form. **Send** turns on.
4. Optional: In **Details**, below **Summary**, write what happened and what you expected.
5. Optional: To add up to 3 screenshots, select **Add image** under **Screenshots**, drag images onto the form, or paste one. Each shows as a small picture under **Screenshots**.
6. Select **Send**. A banner above **Send** shows your ticket number for 5 seconds, for example `Ticket #4821 sent`, and the form clears.
7. Note the ticket number. No screen in Voxbi lists your tickets.

Look for **Open beside the page** (1), **Summary** (2) and **Add image** under **Screenshots** (3).

![The Send feedback card in Settings with Open beside the page, an empty Summary and Add image under Screenshots, numbered 1 to 3](images/about-and-feedback-feedback-form.svg)

Your summary and details stay in the form until you send them or sign out.

Related: [Voxbi says it isn't connected to its server](#voxbi-says-it-isnt-connected-to-its-server), [Your feedback could not be sent](#your-feedback-could-not-be-sent), [Copy a report for your administrator](diagnostics.md#copy-a-report-for-support).

## Troubleshooting

### Voxbi says it isn't connected to its server

Voxbi lost its live connection and did not send the ticket. What you wrote stays in the form.

1. Check that your computer is online.
2. In the Settings sidebar, select **Diagnostics**, then find the **Signalling** tile in the **Services** card.
3. When **Signalling** reads **Connected**, select **Feedback** in the Settings sidebar. If **Show on this page** shows at the top right of the card, select it to bring the form back.
4. Select **Send**. The banner with your ticket number shows above **Send**.
5. If **Signalling** stays **Disconnected**, see [Check the status of Voxbi services](diagnostics.md#check-the-status-of-voxbi-services).

### Your feedback could not be sent

A banner above **Send** gives the reason for 5 seconds. What you wrote stays in the form.

| Message | What to do |
|---|---|
| `Couldn't send your feedback. Please try again.` | Select **Send** again. If it fails again, select the X at the top right of each screenshot to remove it, then select **Send**. |
| `You just sent feedback. Please wait a moment before sending more.` | Wait 30 seconds, then select **Send**. |
| `Your ticket may already have been sent, but Voxbi didn't get a confirmation. Check your email before sending it again.` | Look for an email about the ticket. Select **Send** again only if none came. |

### A screenshot is not added

Voxbi adds PNG, JPEG, WebP and GIF images of up to 2 MB and skips other files with no message. For the problems below, a banner above **Send** gives the reason for 5 seconds.

| Message | What to do |
|---|---|
| `You can attach up to 3 images.` | Remove a screenshot with the X at its top right, then add the new one. |
| `That image is too large, even after resizing.` | Add a smaller image. |
| `That image couldn't be read.` | Take the screenshot again and add the new file. |

### The release notes do not load

**Release notes** shows **Could not load the release notes** and has no button to try again.

1. Select **Open source**, then **Release notes** again. The tab loads the notes again.
2. If the message stays, close Settings with the X at its top right, then open **About** again.

### The update could not be installed

In the Mac app, the **Update available** dialog shows `The update could not be installed. Try again from Settings → About.` when the download or install fails, or while you are on a call.

1. If you are on a call, end it.
2. Select **Update now** again. If you closed the dialog, select **Check for updates** in **About** instead.

Voxbi restarts, and the `macOS app` number in **About** is the new one.
