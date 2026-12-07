---
title: Meetings and reminders
manual: voxbi-desktop
section: calendar
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [Teams meeting, schedule a meeting, invite colleagues, join a meeting, accept a meeting, meeting invitation, meeting reminder, event notifications]
legal: []
locale: en
---

## Create a Teams meeting

Meetings and reminders need the Microsoft Teams integration. Without it, there is no **Meeting** button: ask your administrator.

1. In the sidebar, select **Calendar** (a calendar icon if the sidebar is collapsed).
2. At the top of the panel left of the calendar, select **New Request** (a plus icon if that panel is collapsed), then **Meeting**. Or, in the **Week** view, drag over a time in a day column: the form opens at that time.
3. In **Add a meeting title** (1), type a title, or leave it empty: Voxbi then names the meeting after you and the date.
4. Under the title, set the date and the start and end times (2). For whole days, select **All day** and set the first and last day.
5. Select **Teams conference** (3) to turn it on: it gets a colored outline. Only if you also want a Voxbi video room, select **Voxbi conference**.
6. In **Attendees** (4), search for each colleague by name or extension number and select them. The field says "Select or add attendees...", but you can only pick colleagues from the list, not email addresses.
7. Optional: Under each name, **Free** or **Busy** shows whether that person has time. To make someone optional, select **Required** (5) next to their name: it changes to **Optional**.
8. Select **Create** (6).

   ![The meeting form with a title, Wednesday 14:00 to 14:30, Teams conference selected and two attendees, numbered 1 to 6](images/meetings-and-reminders-meeting-form.svg)

The form closes and the meeting appears in your calendar.

Related: [Open the details of an event](#open-the-details-of-an-event), [Switch between week, month and year](view-your-calendar.md#switch-between-week-month-and-year).

## Open the details of an event

1. On the Calendar screen, select the meeting to open its details card.
2. If you are invited, under **Attend meeting?**, select **Yes**, **Maybe** or **No**. To answer again later, select **Change decision**.
3. Below the date and time, select **Join** (with the Teams logo for a Teams meeting), or **Join Voxbi conference** for a Voxbi room. If the room is not open yet, **The conference has not started yet** shows under the button: try again later.
4. Optional: To share the meeting link, select the copy icon next to the button.
5. Optional: Under the guest count, such as "3 Guests", see who is invited.

If you organized the meeting, use the icons at the top right of the card. To change it, select the pencil icon, change the form, then select **Save**. To delete it, select the trash icon, then **Delete** in **Delete event?**.

Related: [Create a Teams meeting](#create-a-teams-meeting), [Add a calendar from a link](add-calendars.md#add-a-calendar-from-a-link).

## Set meeting reminders

Voxbi reminds you of meetings you organize or are invited to, only while the Calendar screen is open. On any other screen, or with Voxbi closed, you get no reminder.

1. Select the gear icon at the right end of the top bar.
2. In the list on the left, select **Advanced** (1). In a narrow window, the list shows only icons: **Advanced** is the gear in that list.
3. In **Event Notifications**, check that **Calendar Notifications** is on (2). If that card is missing, see [There is no Meeting button or Event Notifications card](#there-is-no-meeting-button-or-event-notifications-card).

   ![The Event Notifications card in Settings, Advanced, with all switches on and Reminder Time at 5 minutes, numbered 1 to 3](images/meetings-and-reminders-reminder-settings.svg)

4. In **Reminder Time**, choose how long before the start you want the reminder: 1, 5, 10, 15 or 30 minutes (3).
5. Optional: To silence reminders, turn off **Sound**.
6. Optional: To stop the reminder message inside Voxbi, turn off **In-App Notifications**.

Changes apply at once, in this browser or on this computer only. At your reminder time, a message such as "Upcoming Event in 5 minutes" shows in Voxbi for 10 seconds, with a system notification and sound. A reminder has a **Join** button only for a Voxbi room: otherwise open the meeting and select **Join**.

In a browser, allow notifications when Voxbi asks on the Calendar screen. Without that, no reminder shows, not even inside Voxbi.

In the Mac app, the macOS banner also needs Voxbi allowed in macOS. To change either, see [Notifications](../getting-started/permissions.md#notifications).

Related: [Open the details of an event](#open-the-details-of-an-event), [You get no reminder](#you-get-no-reminder).

## Troubleshooting

### There is no Meeting button or Event Notifications card

Your account does not have the Microsoft Teams integration. Ask your administrator to set it up.

### You get no reminder

Try these in order:

1. In the sidebar, select **Calendar** and stay on that screen until the reminder time.
2. Select the gear icon in the top bar, then **Advanced**, and turn on **Calendar Notifications**.
3. In a browser, allow notifications for Voxbi, then open the Calendar screen again.
4. In the Mac app, for the macOS banner, allow notifications for Voxbi in macOS. See [Notifications](../getting-started/permissions.md#notifications).
5. Check that it is a meeting, not an event from a calendar you added: those get no reminder. See [Add calendars](add-calendars.md).

### Your meeting is not created

The form stays open and a red message shows for 3 seconds: Voxbi could not save the meeting.

1. Select **Cancel**.
2. Check your calendar for the meeting before you create it again.

### Your meeting has no Voxbi conference link

Voxbi could not create the room and saved the meeting without it.

1. Open the meeting.
2. Below the date and time, select **Add Voxbi conference**.
