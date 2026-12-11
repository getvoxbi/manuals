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

> [!NOTE]
> Meetings and meeting reminders need the Microsoft Teams integration of your company. If you do not have it, ask your administrator.

## Create a Teams meeting

1. In the sidebar, select **Calendar**.
2. Select **New Request** above the calendar or at the top of the calendar sidebar, then **Meeting** at the top of the dialog. The meeting form shows.
3. In **Add a meeting title** (1), type a title. If you leave it empty, Voxbi names the meeting after you and its date.
4. Under the title, select the date field and pick the day, then pick the start and end times. For whole days, select **All day** and pick the first and last day instead.
5. Optional: Select **Teams conference** (2) for a Teams link, **Voxbi conference** for a Voxbi conference link, or both.
6. In **Attendees** (3), search for each colleague by name or extension number and select them. You can add colleagues only, not email addresses.
7. Optional: To make a colleague optional, select **Required** (4) next to their name. It changes to **Optional**.
8. At the bottom right of the form, select **Create**. The form closes, the meeting shows in your calendar, and a green message confirms it for 3 seconds.

In the **Week** view, a click or a drag on a free time in a day column opens the same form at that time. The figure shows a filled form, with **Free** or **Busy** under each colleague when Voxbi could check their calendar.

![The new meeting form with a title, Teams conference selected and two colleagues, numbered 1 to 4](images/meetings-and-reminders-meeting-form.svg)

Related: [Answer or join a meeting](#answer-or-join-a-meeting), [Switch between week, month and year](view-your-calendar.md#switch-between-week-month-and-year).

## Answer or join a meeting

1. In the **Month** or **Week** view, select a meeting. Its details card opens beside it.
2. If you are invited, under **Attend meeting?** (1), select **Yes**, **Maybe** or **No**. The card closes and a green message confirms your answer for 3 seconds.
3. Optional: To change your answer, open the meeting again, select **Change decision** next to your answer, then select a new one.
4. Select **Join** (2) to join a Teams meeting, or **Join Voxbi conference** to join a Voxbi conference. If the Voxbi conference is not open, a message under the button says why.
5. Optional: To share the link, select the white copy icon at the right end of that button. The icon turns into a check mark for 2 seconds.
6. Optional: Under the guest count (3), read who is invited and who answered.
7. Optional: If you organized the meeting, select the purple pencil icon at the top right of the card, change the form, then select **Save**. A green message confirms the change for 3 seconds.
8. Optional: If you organized the meeting, select the purple trash icon at the top right of the card, then **Delete** in **Delete event?**. The meeting disappears from your calendar.

An event from a calendar you added opens read-only, without answer, join, edit or delete buttons. The figure shows the card of a meeting you are invited to.

![The details card of a Teams meeting, with the answer buttons, Join and its copy icon, and the guest list, numbered 1 to 3](images/meetings-and-reminders-event-details-card.svg)

Related: [Create a Teams meeting](#create-a-teams-meeting), [Add a calendar from a link](add-calendars.md#add-a-calendar-from-a-link).

## Set meeting reminders

1. At the right end of the top bar, select the gray gear icon. The settings dialog opens.
2. In the list on the left, select **Advanced** (1). In a window narrower than 1050 px, the list shows only icons, and **Advanced** is the gear icon.
3. In **Event Notifications**, check that **Calendar Notifications** (2) is on. When it is off, the settings under it are hidden.
4. In **Reminder Time** (3), choose how many minutes before the start you want the reminder.
5. Optional: To stop the reminder message inside Voxbi, turn off **In-App Notifications**.
6. In a browser, if a message shows under **Reminder Time**, open your browser's settings for this site and allow notifications. In most browsers, the icon at the left end of the address bar opens them.

The figure shows the default settings in a narrow window, and its message names an "Enable Notifications" button the card lacks. While the calendar screen is open, a message such as "Upcoming Event in 5 minutes" shows at the bottom right of Voxbi for 4 seconds.

![The Event Notifications card in Settings, Advanced, with all switches on and Reminder Time at 5 minutes, numbered 1 to 3](images/meetings-and-reminders-reminder-settings.svg)

Related: [Notifications](../getting-started/permissions.md#notifications), [You get no reminder](#you-get-no-reminder).

## Troubleshooting

### There is no Meeting button or Event Notifications card

Your company does not have the Microsoft Teams integration. Ask your administrator to set it up.

### You get no reminder

Voxbi reminds you only while the calendar screen is open, and only of meetings.

1. In the sidebar, select **Calendar** and keep it open until the reminder time.
2. Select the gray gear icon at the right end of the top bar, then **Advanced**, and check that **Calendar Notifications** is on.
3. If your browser blocked notifications, open your browser's settings for this site and allow notifications. In most browsers, the icon at the left end of the address bar opens them.
4. In a browser, reload Voxbi, then select **Calendar** in the sidebar.
5. Check that the event is a meeting, not an event from a calendar you added. Those get no reminder.

### Your meeting is not created

The form shows a red message: "End must be after the start" under the date, or an error above **Create** for 3 seconds. After an error, the meeting can still be in your calendar.

1. If the message is "End must be after the start", pick an end time later than the start time.
2. Select **Cancel** for any other message, and look for the meeting in your calendar before you create it again.

### Your meeting has no Voxbi conference link

Voxbi could not create the conference and saved the meeting without it. The fix works only for a meeting you organized that has not ended.

1. In the **Month** or **Week** view, select the meeting.
2. Select **Add Voxbi conference** below the date and time. A green message confirms it for 3 seconds.
