---
title: Browse call history
manual: voxbi-desktop
section: history
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [call history, call log, missed calls, recent calls, call back, redial, find a call, older calls]
legal: []
locale: en
---

## Filter calls by type and period

1. In the sidebar, select **History**. The toolbar at the top of the content area shows the search field, **All calls** and **Any time**.
2. To filter by type, select **All calls**, right of the search field, then **Missed**, **Incoming** or **Outgoing**. The button shows your choice, and a bar with the count and **Clear filters** (1) appears above the list.
3. To filter by period, select **Any time**, right of the type filter, then **Last 2 days**, **Last week** or **Last month**. The button shows your choice, and the list shows only the calls that match both filters.
4. Optional: To see all calls again, select **Clear filters** at the right end of the bar. The buttons read **All calls** and **Any time** again.

With **Missed** and **Last week** selected, the bar shows the count and **Clear filters** (1). The filters reset when you leave **History**.

![History filtered to Missed and Last week: two missed calls, the count 2 entries and Clear filters, numbered 1](images/browse-call-history-history-filtered.svg)

| Filter | Shows |
|---|---|
| **Missed** | Calls to you that nobody answered. |
| **Incoming** | Calls to you, the missed ones included. |
| **Outgoing** | Calls you made. A call nobody answered has a red name and reads **Outgoing** · **Not answered**. It is not under **Missed**. |
| **Last 2 days** | Today and yesterday. |
| **Last week** | Today and the 6 days before. |
| **Last month** | Today and the 30 days before. |

Related: [Search the call history](#search-the-call-history), [Open the details of a call](open-a-call.md#open-the-details-of-a-call).

## Search the call history

1. In the sidebar, select **History**.
2. Select the search field, **Filter call history...**, at the left of the toolbar.
3. Type part of a name or a number. The list shows only the calls that match, and the bar above it shows their count.
4. Optional: To empty the search field, select the x icon at its right end. The type and period filters keep their choice.

Search also reads your contacts' names, and the name or number after **Via** that some calls show on their second line. In a number, spaces, dashes and a leading `+` or `00` do not change the result.

Related: [Filter calls by type and period](#filter-calls-by-type-and-period), [Search for a colleague, contact or call](../main-interface/search-and-assistant.md#search-for-a-colleague-contact-or-call), [Respond to a missed-call notification](../main-interface/notifications-and-desktop-app.md#respond-to-a-missed-call-notification).

## Call back from the history

1. In the sidebar, select **History**.
2. Find the call. A missed call has a red name and reads **Missed call** on its second line.
3. Point at the call. The green call button (the phone icon) replaces the time at the right end of the row.
4. Select the green call button. A call card marked **Calling** appears at the top right, under the top bar.
5. On your first call, your browser asks whether Voxbi may use your microphone. Allow it.

macOS asks whether Voxbi may use the microphone as the Mac app starts. The green call button (4) shows on the row under the pointer, below the search field (1) and the filters (2, 3).

![The History list: search field (1), type filter (2), period filter (3) and the green call button on the row under the pointer (4)](images/browse-call-history-history-list.svg)

| On a row | What it does |
|---|---|
| Green call button, at the right end | Calls the number at once. On a call with no number, it does nothing. |
| Number on the second line | Calls the number at once. |
| Name or an empty part of the row | Opens the call's details. |
| Person icon with a plus, left of the call button | Saves the number in a new or existing contact. It shows only for a number that is not a colleague's or a saved contact's. |
| Right-click anywhere on the row | For a call with a number, opens a menu with **Call**, **Video call** and **Copy number**. During a call, the menu also has **Transfer call**. A call with no number has only **Copy name**. |

Related: [Open the details of a call](open-a-call.md#open-the-details-of-a-call), [Save a number as a contact](../contacts/add-and-edit-contacts.md#save-a-number-as-a-contact), [Show your latest calls in the sidebar](../settings/calling.md#show-your-latest-calls-in-the-sidebar).

## Scroll back through older calls

1. In the sidebar, select **History**. With no filter or search on, calls show newest first, under the date headings in the table below.
2. Scroll down the list. Older calls show 50 at a time as you near the end.
3. Optional: Select the purple up-arrow button at the bottom right of the content area, which shows once you scroll down. The newest calls are back at the top.

A heading with no calls is left out. While **Loading older calls…** shows above the list, Voxbi is still downloading older calls.

| Heading | Calls from |
|---|---|
| **Today** | Since midnight |
| **This week** | 1 to 6 days ago |
| **Last month** | 7 to 30 days ago |
| **Earlier** | 31 or more days ago, or with no date |

Related: [Filter calls by type and period](#filter-calls-by-type-and-period), [Change your date format](../settings/general.md#change-your-date-format), [You cannot find an older call](#you-cannot-find-an-older-call).

## Troubleshooting

### History shows "Could not load call history"

The connection failed, or your account has no extension.

1. Check your internet connection, then select **Try again** at the right of the notice. The notice goes away and your calls show.
2. If the notice comes back, ask your administrator to check that your account has an extension.

### History shows "Session expired"

Your sign-in is no longer valid, so Voxbi stops loading calls and shows no **Try again**.

1. [Sign out](../getting-started/sign-in.md#sign-out), then sign in again.
2. In the sidebar, select **History**. Your calls show in the list.

### History shows "No calls match these filters" with no filter on

With no filter or search on, this message means your account has no calls yet.

### You cannot find an older call

Search and filters read only the calls Voxbi has downloaded, and older calls download in the background after you sign in.

1. Wait until **Loading older calls…** or **Older calls are still loading. More matches may appear.** is gone from above the list.
2. If a filter is on, select **Clear filters** at the right of the bar above the list. The list shows your calls under date headings again.

### The call button does nothing

A call with no number, such as a call shown as `Unknown`, cannot be called back. If the call has a number, Voxbi has no phone connection.

1. If **Reconnecting…**, **Phone connection unauthorized** or **Phone not set up** shows, follow [Read connection and call quality notices](../main-interface/notifications-and-desktop-app.md#read-connection-and-call-quality-notices).
2. When the notice is gone, select the green call button again. A call card marked **Calling** appears.

### Your sidebar has no History

**History** shows only when calls are on for your account. Ask your administrator to turn on calls for your account.
