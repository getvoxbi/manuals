---
title: Add calendars
manual: voxbi-desktop
section: calendar
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [subscribe to a calendar, calendar link, ics, webcal, holiday calendar, team schedule, Mac calendars, calendar color]
legal: []
locale: en
---

## Add a calendar from a link

Use this for a calendar shared as a link, such as a team schedule or public holidays. The link must open without a sign-in: step 4 checks that for you.

1. In the sidebar, select **Calendar**. If the **Calendars** list is not at the left of the calendar, select the calendar icon at its left or above it.
2. Select the plus button next to **Calendars**, or the **Add calendar** link under the list (until you add one from a link or your Mac).

   Look for the plus button (1) next to the list title, and the **Add calendar** link:

   ![The Calendars list with the plus button marked 1 and the Add calendar link under the list](images/add-calendars-list-add.svg)

3. Paste the link into **Calendar link**, then press Tab to start the check. If the window has tabs, the field is on the **From a link** tab, already selected.
4. Wait until "Checking the link…" changes to "Calendar found" and an event count; 0 is fine, as it counts only the next 30 days. If a message appears instead, see [Troubleshooting](#troubleshooting).
5. Optional: Change **Name**, which Voxbi fills in with the calendar's own name.
6. Optional: Under **Color**, select a color circle.
7. Select **Add calendar**.

The calendar appears under **Subscribed**, and its events show in your calendar. Only you see it, on every device where you use Voxbi. Events from added calendars are read-only in Voxbi.

Related: [Show or hide a calendar](view-your-calendar.md#show-or-hide-a-calendar), [Remove a calendar](#remove-a-calendar).

## Add your Mac calendars

This works only in the Mac app. In a browser, the **Add calendar** window has no **From this Mac** tab. For what Voxbi does with access to your calendars, see [Contacts, calendars and accessibility (Mac)](../getting-started/permissions.md#contacts-calendars-and-accessibility-mac).

1. In the sidebar, select **Calendar**, then select the plus button next to **Calendars**.
2. Select **From this Mac**.
3. Select **Allow access** if it appears, then allow access in the macOS prompt. If you see **Open System Settings** instead, select it, turn on Voxbi on the page that opens, then start again at step 1.
4. Select the calendars you want to show.
5. Select **Show calendars**.

The calendars appear under **On this Mac**. After you sign out, or on another Mac, choose them again.

Related: [Show or hide a calendar](view-your-calendar.md#show-or-hide-a-calendar), [Remove a calendar](#remove-a-calendar).

## Change a calendar's color

1. In the **Calendars** list, point at the calendar's row, then select the three-dot button at its right.
2. Select **Color**.
3. Select a color circle, or **Random** to let Voxbi choose. You can pick a color another calendar uses: the warning under the circles needs no action.

The colored square at the left of the calendar's name changes to the new color.

The three-dot button (1) opens the menu with **Color** (2):

![A calendar's menu open from its three-dot button, with the button marked 1 and Color marked 2](images/add-calendars-row-menu.svg)

Related: [Show or hide a calendar](view-your-calendar.md#show-or-hide-a-calendar).

## Rename a calendar

1. In the **Calendars** list, point at the calendar's row, then select the three-dot button at its right.
2. Select **Rename**, or **Rename in Voxbi** for a Mac calendar. The name turns into a text field.
3. Type the new name and press Enter.

A calendar from a link gets the new name on every device where you use Voxbi. A Mac calendar gets it in Voxbi on this Mac only.

Related: [Change a calendar's color](#change-a-calendars-color), [Add your Mac calendars](#add-your-mac-calendars).

## Refresh your calendars

Calendars from a link update on their own. To get the latest events of one calendar now:

1. In the **Calendars** list, point at the calendar's row, then select the three-dot button at its right.
2. Select **Refresh now**.

The line under the calendar's name reads "Refreshing…", then the time of the last update.

To refresh all your calendars from links at once, select the search box in the top bar, type `refresh`, and select **Refresh calendars**. Each row changes the same way.

A clock icon with a curved arrow right after a calendar's name means it might be outdated. If you see it, select **Refresh now**, and wait one minute before you try again. If the icon stays, ask whoever shared the link whether it still works.

Related: [Open a page, a setting or an action from search](../main-interface/search-and-assistant.md#open-a-page-a-setting-or-an-action-from-search), [Remove a calendar](#remove-a-calendar).

## Remove a calendar

1. In the **Calendars** list, point at the calendar's row, then select the three-dot button at its right.
2. Select **Remove calendar**, or **Stop showing in Voxbi** for a Mac calendar.
3. Confirm with **Remove calendar** when asked.

A calendar from a link leaves every device where you use Voxbi, and you can add the link again later. To change a calendar's link, remove the calendar and add the new link.

Related: [Add a calendar from a link](#add-a-calendar-from-a-link), [Show or hide a calendar](view-your-calendar.md#show-or-hide-a-calendar).

## Troubleshooting

### "This doesn't look like a calendar link"

The link's first characters are not `https://` or `webcal://`, or it has a user name or password in it.

1. Copy the link again from where it was shared, and check its first characters.
2. If it still fails, ask the calendar's owner for its public address.

### "This calendar needs a sign-in"

The link only opens for someone who is signed in.

1. Ask the calendar's owner for a second link to the same calendar that opens without a sign-in. Many calendar apps call it the public or secret address.
2. Add the calendar again with that address.

### "We couldn't reach this calendar" or "it isn't a calendar file we can read"

The link is mistyped, no longer works, or opens a web page instead of a calendar file.

1. Copy the link again from where it was shared, and add it again.
2. If it still fails, ask the calendar's owner whether they still share the calendar at that address. Ask for the link to the calendar file itself, which ends in `.ics` or starts with `webcal://`.

### "Too many attempts in a short time" or "Voxbi couldn't check this link right now"

Your link was not saved.

1. Wait one minute.
2. Select **Add calendar** again.

### You don't see the plus button

You can add calendars only to your own calendar. If you are viewing a colleague's or the company calendar, go back to your own first. For the company calendar, step 4 of [See who is off or working from home](view-your-calendar.md#see-who-is-off-or-working-from-home) shows how.

Related: [Add a calendar from a link](#add-a-calendar-from-a-link).
