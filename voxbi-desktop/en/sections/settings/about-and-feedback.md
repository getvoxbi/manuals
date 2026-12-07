---
title: About and feedback
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [version number, check for updates, release notes, what is new, open source licenses, licences, report a bug, send feedback, support ticket]
legal: []
locale: en
---

> [!NOTE]
> Every topic here starts in the Settings window: select the gear icon at the right end of the top bar. **About** and **Feedback** are in the menu on the left side of the window, below **Advanced**.

## Check your version and updates

1. Open **About**.
2. Read the version line next to the Voxbi name, at the top of About. The number after `v` is your Voxbi version, for example `v2.14.0`.
3. At the right end of the same row, select **Check for updates** and read the message next to the button. If there is no button, you use Voxbi in a web browser, which updates itself.

In the Mac app, the version line has three parts, for example `v2.14.0 · macOS app 2.1.4 · macOS`. They are your Voxbi version, the installed Mac app's version and where Voxbi runs. **Check for updates** compares the Mac app version, not the `v` number, which updates by itself.

| Message | What to do |
|---|---|
| **You are on the latest version** | Nothing. |
| **Version 2.1.5 is available** | In the **Update available** window, select **Update now** or **Later**. **Update now** installs the update and restarts Voxbi; no message confirms it. It never installs during a call. |
| **Could not check for updates** | Check that your computer is online, then try again. |

After the restart, the `macOS app` number in About is the new one.

In the desktop app, look for the version line (1), **Check for updates** (2) and the **Current version** mark (3).

![About in the desktop app: the version line beside the Voxbi name, Check for updates at the top right, and the Current version mark](images/about-and-feedback-about-page.svg)

Related: [Update the desktop app](../main-interface/notifications-and-desktop-app.md#update-the-desktop-app), [The update could not be installed](#the-update-could-not-be-installed), [Open the user guide](../main-interface/get-around.md#open-the-user-guide), [Replay the tutorial](../main-interface/get-around.md#replay-the-tutorial).

## Read the release notes

1. Open **About**. **Release notes**, the first tab below the version line, opens first.
2. Find the card marked **Current version**, which lists the changes in the version you run. Cards above it are newer.
3. Read the tag in front of each change: **New**, **Improved** or **Fixed**.

If the page says **Could not load the release notes**, close Settings and open About again.

After an update in a web browser, select "Show release notes" on the green "Voxbi has been updated" banner. The page reloads on About.

Related: [Check your version and updates](#check-your-version-and-updates), [Open a page, a setting or an action from search](../main-interface/search-and-assistant.md#open-a-page-a-setting-or-an-action-from-search).

## Review open source licenses

1. Open **About**, then select **Open source**, the third tab below the version line. It lists the software packages built into Voxbi, each with its version and license.
2. Optional: In **Search packages**, type a package name or a license, for example `MIT`.
3. In a package's row, select the license to read its full text in a window. To open the project's website in a new tab, select the package name.
4. Optional: To copy the list, select **Copy licence list**.

Related: [Check your version and updates](#check-your-version-and-updates).

## Send feedback

Report a bug or suggest an idea. Each message becomes a ticket for the support team.

1. Open **Feedback**.
2. Optional: To keep the problem in view while you write, select **Open beside the page**, at the top right of the form. The form moves to a panel next to the app.
3. Type a short title for the problem or idea in **Summary**.
4. Optional: In **Details**, write what happened, what you expected and the steps that lead to it.
5. Optional: Add up to 3 screenshots. Under **Screenshots**, select **Add image**, drag a picture onto the form, or paste one (Cmd+V on a Mac, Ctrl+V on Windows).
6. Select **Send**.

A banner above **Send** shows your ticket number, for example `Ticket #4821 sent`, and closes after 5 seconds. Note the number: no screen in Voxbi lists your tickets. Under **Screenshots**, the form names the email address, if any, that gets updates about the ticket.

If you leave before you send, your summary and details stay until you send or sign out. To bring the form back from the side panel, open **Feedback** and select **Show on this page**.

Related: [Voxbi says it isn't connected to its server](#voxbi-says-it-isnt-connected-to-its-server), [Your feedback could not be sent](#your-feedback-could-not-be-sent).

## Troubleshooting

### Voxbi says it isn't connected to its server

Voxbi has lost its connection to its server and cannot send the ticket. What you wrote stays in the form.

1. Check that your computer is online.
2. Select **Send** again.
3. If the message comes back, open **Diagnostics** in the Settings menu and find **Signalling**, the tile for Voxbi's live connection, under **Services**. When it says **Connected**, select **Send** again.
4. If it stays **Disconnected**, see [Check the status of Voxbi services](diagnostics.md#check-the-status-of-voxbi-services).

### Your feedback could not be sent

The message reads **Couldn't send your feedback. Please try again.** What you wrote stays in the form.

1. Select **Send** again.
2. If it fails again and you added screenshots, select the X on each screenshot to remove it, then select **Send**.

### The update could not be installed

The **Update available** window reads "The update could not be installed." when the download or install fails, or when you are on a call.

1. If you are on a call, end it.
2. Select **Update now** again. If you closed the window, open **About** and select **Check for updates**.
