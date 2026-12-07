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

1. In the sidebar, select **History**.
2. Select the type filter, which reads **All calls**, and choose **Missed**, **Incoming** or **Outgoing**.
3. Select the period filter, which reads **Any time**, and choose **Last 2 days**, **Last week** or **Last month**.
4. Select **Clear filters** to reset both filters and the search box. The filters also reset each time you open History.

Check the result after step 3: the number of matching calls and **Clear filters** (1) are above the list.

![History filtered to Missed and Last week: two missed calls, the count 2 entries and the Clear filters button, numbered 1](images/browse-call-history-history-filtered.svg)

| Filter | Shows |
|---|---|
| Missed | Calls to you that you did not answer. |
| Incoming | Every call to you, the missed ones included. |
| Outgoing | Every call you made. A call nobody picked up has a red name, reads Outgoing · Not answered and is not under Missed. |
| Last 2 days | Today and yesterday. |
| Last week | Today and the 6 days before. |
| Last month | Today and the 30 days before. |

Related: [Search the call history](#search-the-call-history), [Open the details of a call](open-a-call.md#open-the-details-of-a-call).

## Search the call history

1. In the sidebar, select **History**.
2. Select the search box, **Filter call history...**.
3. Type part of a name or number.
4. Select the x in the search box to empty it.

After step 3, the count of matches shows above the list.

Search also reads the name and number after **Via** at the end of some calls' second line.

Type numbers without spaces or dashes, for example `0155` to find calls with Oliver Grant (`+44 20 7946 0155`).

Opened from a missed-call banner in the Mac app, History shows only that caller's calls until you select **Clear filters**.

Related: [Filter calls by type and period](#filter-calls-by-type-and-period), [Search does not find a name you see in the list](#search-does-not-find-a-name-you-see-in-the-list), [Respond to a missed-call notification](../main-interface/notifications-and-desktop-app.md#respond-to-a-missed-call-notification).

## Call back from the history

1. In the sidebar, select **History**.
2. Find the call: a missed call has a red name and reads Missed call below it. To see only missed calls, set the type filter above the list to **Missed**.
3. Move the pointer over the call.
4. Select the green call button (the phone icon) at the right of the call, where the time was.

A call card appears on the right of the window. There is no confirmation step.

To choose the number people see, see [Choose the line you call from](../main-interface/make-calls.md#choose-the-line-you-call-from).

Look for the green call button (4), below the search box (1) and the filters (2, 3).

![The History list: search box (1), type filter (2), period filter (3) and the green call button on the call under the pointer (4)](images/browse-call-history-history-list.svg)

Selecting the name opens the call's details instead of calling.

To [save a new number as a contact](../contacts/add-and-edit-contacts.md#save-a-number-as-a-contact), select the add-person icon left of the call button.

Related: [Open the details of a call](open-a-call.md#open-the-details-of-a-call), [Show your latest calls in the sidebar](../settings/phone.md#show-your-latest-calls-in-the-sidebar).

## Scroll back through older calls

1. In the sidebar, select **History**.
2. Scroll down the list. Older calls load as you go.
3. Select the up-arrow button in the bottom-right corner to go back up.

With no filter or search, the list groups calls under **Today**, **This week** (1 to 6 days ago), **Last month** (7 to 30 days ago) and **Earlier**.

Related: [Filter calls by type and period](#filter-calls-by-type-and-period), [You cannot find an older call](#you-cannot-find-an-older-call).

## Troubleshooting

### History says No calls match these filters, but no filter is on

Your calls have not loaded yet, or could not load.

1. Wait 1 minute.
2. Check your internet connection, then sign out and sign in again.
3. If the list is still empty, ask your administrator to check that your account has an extension number.

### You cannot find an older call

After you sign in, older calls keep loading in the background. Search and filters do not find them until they have loaded.

1. Select **Clear filters**.
2. Wait 1 minute and look again.

### Search does not find a name you see in the list

Search does not read names that come from your contacts, and the list does not mark them. Search the number on the call's second line instead, without spaces.

### The call button does nothing

The call has no number, for example a call shown as Unknown, or Voxbi Desktop has lost its connection for calls. For the notices that tell you so, see [Read connection and call quality notices](../main-interface/notifications-and-desktop-app.md#read-connection-and-call-quality-notices).

### Your sidebar has no History

Calling is off for your account. Ask your administrator to turn it on.
