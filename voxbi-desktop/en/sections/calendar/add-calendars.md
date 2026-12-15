---
title: Add calendars
manual: voxbi-desktop
section: calendar
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [subscribe to a calendar, calendar link, ics, webcal, holiday calendar, shift schedule, Mac calendars, calendar color]
legal: []
locale: en
---

## Add a calendar from a link

The plus icon (1) and **Add calendar** (2) in the **Calendars** list:

![The Calendars list of a new account, with the plus icon marked 1 and the Add calendar link under the list marked 2](images/add-calendars-calendars-list-add.svg)

1. In the sidebar on the left, select **Calendar**.
2. Optional: If no **Calendars** list shows, select the calendar icon with a check mark. It is in the narrow bar left of the calendar, or above the dates if that bar is missing.
3. Select the plus icon (1) at the right of the **Calendars** heading, or **Add calendar** (2) under the list if it shows. The **Add calendar** dialog opens, in the Mac app on the **From a link** tab.
4. Copy the calendar's address, which ends in `.ics`, from its sharing settings in Google Calendar or Outlook, or ask the calendar's owner for the link. Paste it into **Calendar link**. The link must start with `https://` or `webcal://`.
5. Press Tab to check the link now, and wait for a green check mark and `Calendar found:` below the field. If an error message shows instead, see [Troubleshooting](#troubleshooting).
6. Optional: In **Name**, change the name that Voxbi filled in.
7. Select **Add calendar** at the bottom of the dialog. The calendar shows under **Subscribed**.

Only you see the calendar, on every device where you use Voxbi.

Related: [Show or hide a calendar](view-your-calendar.md#show-or-hide-a-calendar), [Remove a calendar](#remove-a-calendar).

## Add your Mac calendars

1. Open the **Add calendar** dialog as in steps 1 to 3 of [Add a calendar from a link](#add-a-calendar-from-a-link).
2. Select the **From this Mac** tab at the top. The first time, it shows **Allow access**.
3. Select **Allow access**, and allow it when macOS asks whether Voxbi may use your calendars. The tab lists the calendars on your Mac by account.
4. Select each calendar you want to show.
5. Select **Show calendars** at the bottom. The calendars show under **On this Mac** in the **Calendars** list.

This works in the Mac app only, not in a web browser. After you sign out, or on another Mac, select your Mac calendars again.

Related: [Contacts, calendars and accessibility (Mac)](../getting-started/permissions.md#contacts-calendars-and-accessibility-mac), [Show or hide a calendar](view-your-calendar.md#show-or-hide-a-calendar).

## Change a calendar's color

The three-dot button (1) at the right of a calendar's row opens its menu with **Color** (2):

![A calendar under Subscribed with its menu open, the three-dot button marked 1 and Color marked 2](images/add-calendars-calendar-row-menu.svg)

1. In **Calendars**, point at a calendar under **Subscribed** or **On this Mac**, and select the three-dot button (1) at the right of its row.
2. In the menu, select **Color** (2). A panel with **Random** and 14 color circles opens at the right of the row.
3. Select a color circle, or **Random**. Selecting a circle with a dot shows a warning that another calendar uses the color, and the color still applies.
4. Press Escape to close the panel. The color box at the left of the calendar's name shows the new color.

Related: [Show or hide a calendar](view-your-calendar.md#show-or-hide-a-calendar), [Rename a calendar](#rename-a-calendar).

## Rename a calendar

1. In **Calendars**, point at a calendar under **Subscribed** or **On this Mac**, and select the three-dot button at the right of its row.
2. In the menu, select **Rename**, or **Rename in Voxbi** for a calendar under **On this Mac**. The name turns into a text field.
3. Type the new name and press Enter. The row shows the new name.

A calendar from a link gets the new name on every device where you use Voxbi. A Mac calendar gets it in Voxbi on that Mac only.

Related: [Change a calendar's color](#change-a-calendars-color), [Add your Mac calendars](#add-your-mac-calendars).

## Refresh your calendars

Calendars from a link refresh on their own, and Mac calendars refresh when macOS Calendar changes. To refresh all calendars from links at once, type `refresh` in the search field in the middle of the top bar and select **Refresh calendars**.

1. In **Calendars**, point at a calendar under **Subscribed**, and select the three-dot button at the right of its row.
2. In the menu, select **Refresh now**. The line under the calendar's name reads `Refreshing…`, then `Updated just now`.

Related: [Open a page, a setting or an action from search](../main-interface/search-and-assistant.md#open-a-page-a-setting-or-an-action-from-search), [Remove a calendar](#remove-a-calendar).

## Remove a calendar

1. In **Calendars**, point at a calendar under **Subscribed** or **On this Mac**, and select the three-dot button at the right of its row.
2. In the menu, select **Remove calendar**, or **Stop showing in Voxbi** for a calendar under **On this Mac**. A Mac calendar leaves the list at once and stays in macOS Calendar.
3. Select **Remove calendar** in the dialog that opens for a calendar from a link. The calendar leaves the list.

A calendar from a link leaves every device where you use Voxbi, and you can add its link again later.

Related: [Add a calendar from a link](#add-a-calendar-from-a-link), [Show or hide a calendar](view-your-calendar.md#show-or-hide-a-calendar).

## Troubleshooting

### "This doesn't look like a calendar link"

The link does not start as the message asks, holds a user name or password, or works only inside your company.

1. Copy the link again, and check that it starts with `https://` or `webcal://`.
2. If it still fails, ask the calendar's owner for its public address.

### "This calendar needs a sign-in"

The link opens only after a sign-in.

1. Ask the calendar's owner for a link that opens without a sign-in.
2. Add the calendar again with that address.

### "We couldn't reach this calendar", "it isn't a calendar file we can read" or "This calendar is too large to add"

The link is mistyped or no longer works, or the file is not a calendar or is too large.

1. Copy the link again, and add it again.
2. If it still fails, ask the calendar's owner to check the link.

### "You can subscribe to up to 20 calendars" or "You're already subscribed to this calendar"

You have 20 calendars from links. The other message means the link is already under **Subscribed**.

1. [Remove a calendar](#remove-a-calendar) you no longer need.
2. Add the new link again.

### "Too many attempts in a short time" or "Voxbi couldn't check this link right now"

Your link was not saved.

1. Wait one minute.
2. Select **Add calendar** again.

### A clock icon shows after a calendar's name

The last refresh failed, or the calendar has not refreshed in 12 hours.

1. In the calendar's menu, select **Refresh now**.
2. If the icon stays, ask the calendar's owner whether the link still works.

### "Voxbi can't read your Mac calendars"

Calendar access for Voxbi is off in macOS.

1. Select **Open System Settings** under **On this Mac**.
2. In the Calendars pane that opens, allow Voxbi.

### Your added calendars are missing

While you view a colleague's or the company calendar, **Subscribed** and **On this Mac** are hidden.

1. For a colleague's calendar, select the cross icon above the menu in the calendar sidebar.
2. For the company calendar, select **My calendar**, left of **Company**.

Related: [Add a calendar from a link](#add-a-calendar-from-a-link), [View a colleague's calendar](view-your-calendar.md#view-a-colleagues-calendar), [See who is off or working from home](view-your-calendar.md#see-who-is-off-or-working-from-home).
