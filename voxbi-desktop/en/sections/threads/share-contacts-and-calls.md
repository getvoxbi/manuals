---
title: Share contacts and calls
manual: voxbi-desktop
section: threads
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [share a call, share a contact, send a call to a colleague, send a contact to a colleague, threads, shared call, shared contact, remove from thread, caller not shared]
legal: []
locale: en
---

> [!NOTE]
> **Share** and **Threads** show only if your company uses Threads. If **Threads** is missing from the sidebar, ask your administrator. Only the members of the [thread](start-a-thread.md#create-a-thread) see a shared call or contact, and members can add more people later.

## Share a call

1. In the sidebar, select **History**, then select the call's row. Its details open in a panel right of the list, or in a dialog over the list when the window is narrow.
2. In the button row under the caller's name, select **Share** (1 in the first picture), one button that also reads **with Threads**. A dialog titled **Share in a new thread** opens.
3. Optional: Change the name under **Thread name** (1 in the second picture). It starts as `Call with` and the caller's name.
4. Under **Invite** (2), select colleagues in the **Suggested** list, or find them in the search field above it.
5. Optional: Under **Include** (3), where every detail starts selected, clear the ones you want to keep back. See [Choose which details to share](#choose-which-details-to-share).
6. Select **Share and start thread** (4). The dialog closes, and Voxbi shows no message.
7. To check, select **Threads** in the sidebar, then the new thread. It holds the call.

![The call details of Oliver Grant: the Share with Threads button, numbered 1, next to Save number.](images/share-contacts-and-calls-call-details-share.svg)

![The Share in a new thread dialog: Thread name (1), Invite (2), the five Include details (3) and Share and start thread (4).](images/share-contacts-and-calls-share-dialog-call.svg)

Sharing from History or Contacts always starts a new thread.

Related: [Choose which details to share](#choose-which-details-to-share), [Open the details of a call](../history/open-a-call.md#open-the-details-of-a-call), [Start a thread](start-a-thread.md#create-a-thread).

## Share a contact

1. In the sidebar, select **Contacts**, then select the contact. Its details open right of the list.
2. In the button row under the contact's name, select **Share**. A dialog titled **Share in a new thread** opens, with the company, numbers and email your colleagues get under **What you share**.
3. Follow steps 3, 4 and 6 of [Share a call](#share-a-call). The name starts as `About` and the contact's name.
4. To check, select **Threads** in the sidebar, then the new thread. It holds the contact.

Contacts labeled **Personal** or **Microsoft** next to their name have no **Share** button. With your company's Odoo integration, a contact labeled **Odoo** and linked to an Odoo record has **Share** too, and colleagues get its Odoo record as an **Odoo customer** card with **Open in Odoo**.

Related: [Share a call](#share-a-call), [Call a contact](../contacts/find-contacts.md#call-a-contact).

## Choose which details to share

1. Open the share dialog from a call. Under **Include**, every detail is selected.
2. Clear each detail you want to keep back, and select it again to add it back. **How others will see it** shows the call as your colleagues will get it.
3. Select **Share and start thread**. In the thread, a shared call lists the details it carries after `Shared:`.

From a call, each detail adds this to what your colleagues see:

| Detail | Your colleagues see |
|---|---|
| **Caller name and number** | The other person's name and number, where the call has them. Cleared, the name reads **Caller not shared**. |
| **Call flow** | A **Timeline** section that lists who answered and each step of the call. |
| **Transcript** | A **Transcript** section, if the call has a transcript. |
| **AI summary and insights** | A section of that name, if the call has a summary or a topic. |
| **Notes** | A **Notes** section with the call's notes, or **No notes**. |

Related: [Share a call](#share-a-call), [Share a contact](#share-a-contact).

## Read a shared call or contact

1. In the sidebar, select **Threads**, then the thread. When threads have unread messages, a number beside **Threads** counts those threads.
2. On a shared call, read the name at the top, then the direction, date, time and length.
3. Optional: Select **Hide details** on the call to fold its sections, and **Show details** to open them again. The button shows when more than the caller is shared.
4. Optional: Select **Open in call history** to open the call's details in a dialog. It shows only when the call is in your own call history.
5. On a shared contact with numbers, select the green **Call** button at the right of a number. The call starts at once.
6. Optional: Select **Open contact** to open the contact in a dialog. It shows only when the contact is in your own contacts.

When a colleague shares something while you are on another page, a **Threads** card shows over the right end of the top bar. Its **Open thread** button opens the thread, and the card leaves after 8 seconds.

Related: [Open the details of a call](../history/open-a-call.md#open-the-details-of-a-call), [Start a thread](start-a-thread.md#create-a-thread).

## Remove a shared call or contact

1. In the sidebar, select **Threads**, then the thread.
2. On the call or contact you shared, select **Remove from thread**. For every member, it changes to **No longer shared**.

Only the person who shared it and the thread's creator see **Remove from thread**. Voxbi removes it at once, without asking.

Related: [Read a shared call or contact](#read-a-shared-call-or-contact), [Share a call](#share-a-call).

## Troubleshooting

### There is no Share button

Threads is off for your company, or the contact comes from Microsoft 365 or your Mac.

1. Check the sidebar for **Threads**. If it is missing, ask your administrator about Threads.
2. On a contact, check the label next to its name. Contacts labeled **Personal** or **Microsoft** cannot be shared.

### Share and start thread stays gray

When you share a call, **Share and start thread** needs at least one selected detail under **Include**.

1. Under **Include**, select at least one detail.

### Sharing fails

The dialog stays open with **Could not start the thread**, or with **The thread was created, but sharing failed. Try again to share it there.**

1. Select **Share and start thread** again. If the thread was created, Voxbi uses it and posts the call or contact only once.
