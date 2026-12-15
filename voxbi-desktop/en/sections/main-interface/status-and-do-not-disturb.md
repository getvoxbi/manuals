---
title: Status and do not disturb
manual: voxbi-desktop
section: main-interface
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [set status, availability, sub-status, status comment, work location, hours worked today, do not disturb, DND, stop phones ringing]
legal: []
locale: en
---

## Set your status

1. At the bottom of the sidebar, find the status changer above your extension and status. If the sidebar shows icons without page names, select instead the colored square with your status icon at the very bottom.
2. Select a status. Point to a button to read its name.
3. Check your status at the bottom of the sidebar, for example `103 · Lunch`. With only icons in the sidebar, check the icon in that square instead.

Some statuses open a second row of smaller buttons, called sub-statuses, for more detail. The status changer holds the status buttons (1), sub-statuses (2), your work time (3) and the location menu (4).

![The status changer: status buttons, sub-status row below them, work time and location menu, numbered 1 to 4](images/status-and-do-not-disturb-status-changer.svg)

Your status tells your team what you are doing. To stop your phones ringing, turn on do not disturb.

If there is no status changer at the bottom of the sidebar, your administrator has not turned it on for you.

Related: [Turn do not disturb on or off](#turn-do-not-disturb-on-or-off), [Choose a sub-status](#choose-a-sub-status).

## Turn do not disturb on or off

1. At the left of the top bar, find the do not disturb button. It has no text: a moon on a Mac, a circle with a line on other computers.
2. Select it. Point to it first to read what it does: "Enable Do Not Disturb" or "Disable Do Not Disturb".
3. Check the button: red means do not disturb is on.

The do not disturb button (1) in the top bar, turned on.

![The top bar with the do not disturb button turned on, shown red and numbered 1](images/status-and-do-not-disturb-dnd-button.svg)

Do not disturb stays on until you turn it off. Your status stays as it is, and colleagues see a do not disturb mark next to your name.

When someone calls your extension or one of your work numbers, none of your phones rings. A forward labeled Always or On DND in [Call forwards](../settings/call-forwards.md) still sends the call on, except to voicemail.

Otherwise a colleague hears a message that you are on do not disturb, and an outside caller is cut off with no message. Call handling set up by your administrator overrides this.

The button silences your extension and all your work numbers. To silence one work number only, see [Choose the line you call from](make-calls.md#choose-the-line-you-call-from).

You can also turn it on or off from these places:

| Where | What to do |
|---|---|
| [Menu bar icon](notifications-and-desktop-app.md#use-the-menu-bar-icon-and-quit) (desktop app) | Open its menu and select **Do not disturb**. A check mark means on. |
| [Search](search-and-assistant.md#open-a-page-a-setting-or-an-action-from-search) | Type `do not disturb` and select **Toggle do not disturb**. It runs at once. |
| [Voxbi assistant](search-and-assistant.md#ask-the-assistant-a-question) | Type `Turn on do not disturb` or `Turn off do not disturb`. To change it back, select **Undo** on the card. |

If there is no do not disturb button, your administrator has not allowed it for you.

Related: [Set your status](#set-your-status), [Do not disturb switches itself off](#do-not-disturb-switches-itself-off).

## Choose a sub-status

Some statuses have sub-statuses: in the figure, Meeting has two (2). Your administrator decides which statuses have them.

1. Select the status. A row of sub-status buttons opens below all the status buttons.
2. Select a sub-status: it gets a border and the others dim. If "Please select a substatus" shows under the status buttons, your status changes only after this step.
3. Optional: Select another sub-status. If both keep a border, the status allows more than one; select one again to remove it.

Related: [Set your status](#set-your-status), [Add a comment to your status](#add-a-comment-to-your-status).

## Add a comment to your status

A comment works only on a status with no sub-statuses. If a row of sub-status buttons shows after you select **Confirm**, the comment is lost.

1. In the status changer, right-click the status you want, for example Lunch. On a Mac trackpad, click with two fingers.
2. In **Add a comment**, type your comment, for example `Back at 14:00`.
3. Select **Confirm**, or press Enter. To close without saving, select **Cancel**.

Your status changes, and the comment is saved with it. To see it, select **Attendance** in the sidebar: the comment shows under the row of that status. **Attendance** needs **Tempus version** set to `v2` and time and attendance set up for you, see [See your clock-ins](../attendance/timepoints-and-corrections.md#see-your-clock-ins).

Related: [Set your status](#set-your-status), [Set your location](#set-your-location).

## Set your location

1. In the status changer, open the location menu. It reads **Choose a location**, or the name of the place you chose last.
2. Select where you work, for example Office or Warehouse.
3. Optional: To clear the location, select the x next to it.

Your location is saved with your current status, and every later status change keeps it.

If there is no location menu, your administrator has not set up locations.

Related: [Set your status](#set-your-status), [Check your work time](#check-your-work-time).

## Check your work time

1. In the status changer, find the line of icons with times, below the status buttons.
2. Point to a time to read its name.
3. Optional: To see **Month** as well, select the info icon at the right end of the line. A box titled **Work time details** opens with every value named.

| Value | Icon | What it shows |
|---|---|---|
| **Today** | Clock | Time you worked today, for example `2h30`. |
| **Lunch** | Fork and knife | Your lunch break today, for example `45min`. |
| **Week** | Calendar | Time worked this week minus the time required for the whole week, days still to come included: `-2h30` still to work this week, `+1h20` over. |
| **Month** | | The same, for the current month or the period your company counts overtime over. |

Green means you have reached the required time. Orange (Today) or red (Week, Month) means you are below it. If every value reads `0 min`, ask your administrator to set up your working hours.

Related: [Set your status](#set-your-status), [Pin the status changer](#pin-the-status-changer).

## Pin the status changer

1. At the bottom of the sidebar, right-click your extension and status. If the sidebar shows icons without page names, select the colored square at the very bottom instead.
2. Select **Pin status changer** to keep it open, or **Unpin status changer** to open it only while you point to your extension and status.
3. Pop it out instead with only icons: select the icon of a small box inside a larger one, top right in the status changer. It becomes a panel you can drag and close with its X.

Related: [Set your status](#set-your-status), [Collapse or expand the sidebar](get-around.md#collapse-or-expand-the-sidebar).

## Troubleshooting

### The status buttons are grayed out and "Geolocation is required" shows

Your administrator requires your location with each status change, and Voxbi is not allowed to use it.

1. Allow location for Voxbi in your browser or system settings.
2. Close Voxbi and open it again.

### Do not disturb switches itself off

Voxbi could not save the change.

1. Check your internet connection.
2. Turn do not disturb on again.
3. After 10 seconds, check that the button is still red. If it is not, tell your administrator.

### "Failed to change status" shows

The change was not saved, and your previous status is back.

1. Select the status again.
2. If the message shows again, tell your administrator.
