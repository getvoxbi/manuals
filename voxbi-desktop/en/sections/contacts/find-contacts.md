---
title: Find and call contacts
manual: voxbi-desktop
section: contacts
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [contacts, address book, find a contact, search contacts, call a contact, favorite contacts, phone book, customer number]
legal: []
locale: en
---

## Search your contacts

1. In the sidebar, select **Contacts**. Above your contacts are the search field (1), the type list (2), the sort buttons (3) and the letter bar (4).

   ![The Contacts toolbar numbered 1 to 4: search field, type list, sort buttons, letter bar. The figure leaves blank the details of the first contact](images/find-contacts-contacts-toolbar.svg)

2. In **Filter contacts...** (1), type part of a name, company or phone number, such as `harbor`, to list only the contacts that match. If no contact matches, the list is empty and the details show **No contacts**.
3. In the list, select the contact. Its details open to the right of the list.

Search ignores capitals and accents. For a phone number, type digits from its middle or end without spaces, such as `7946`.

Related: [Filter contacts by type](#filter-contacts-by-type), [Call a contact](#call-a-contact), [Search for a colleague, contact or call](../main-interface/search-and-assistant.md#search-for-a-colleague-contact-or-call).

## Filter contacts by type

1. Select the type list (2), right of the search field. A list of types opens below it.
2. Select a type. The type list shows its name, and the contact list shows only that type.

| Type | Shows |
|---|---|
| **Favorites** | The contacts you marked as a favorite. |
| **Private** | Contacts only you can see. |
| **Blocked** | Contacts marked as blocked. Select **Block** in a contact's details to mark one, and **Unblock** to undo it. |
| **Global** | Contacts your whole company shares. In the Mac app, also your Mac's contacts. |
| **Local** | Mac app only: your Mac's contacts, labeled **Personal**. |
| **Odoo** | Only if your company connected Odoo: contacts from Odoo. |
| **Microsoft** | Only if your company connected Microsoft 365: contacts from Microsoft 365. |

There is no type for contacts labeled **Group**, so find them under **All**. A type with no contacts, such as **Favorites** before your first star, leaves the list empty and shows **No contacts**.

Related: [Search your contacts](#search-your-contacts), [Mark a contact as a favorite](#mark-a-contact-as-a-favorite), [Add a contact](add-and-edit-contacts.md#add-a-contact).

## Sort contacts and jump to a letter

1. Select the gray A to Z icon (3), right of the type list. A list of name orders opens below it.
2. Select **First name** or **Last name**. With **Last name**, the list shows and sorts names last name first, such as `Keller Martin`.
3. Optional: To sort from Z to A, select the gray up arrow at the right end of the sort buttons (3). The arrow then points down.
4. In the letter bar (4), select a letter. The list scrolls to the first name that starts with it.

Gray letters have no contacts in the list. Voxbi saves your name order and sort direction to your account.

Related: [Search your contacts](#search-your-contacts), [Filter contacts by type](#filter-contacts-by-type).

## Call a contact

In a contact's details, the green button at the end of each number row calls that number.

1. In the list, select the contact. Its details open to the right of the list.
2. Under **Phone numbers** (1), select the green call button at the right end of the number's row. On a contact you can edit with two or more numbers, the gray trash icon left of it removes the number instead.
3. Allow Voxbi to use your microphone when your browser asks on your first call, or macOS asks as the Mac app starts.

A card labeled **Calling** opens at the top right, below the top bar, and a call you were on goes on hold.

![Contact details for Martin Keller: Phone numbers (1), the Block button (2) and Recent calls (3).](images/find-contacts-detail-panel.svg)

Related: [See a contact's recent calls](#see-a-contacts-recent-calls), [Mark a contact as a favorite](#mark-a-contact-as-a-favorite), [Choose the line you call from](../main-interface/make-calls.md#choose-the-line-you-call-from), [Control a call on your deskphone](../main-interface/answer-and-manage-calls.md#control-a-call-on-your-deskphone).

## See a contact's recent calls

1. In the list, select the contact. Its details open to the right of the list.
2. Find **Recent calls** below the contact's details, or in a column right of them in a wide window. It shows only when you have calls with the contact's numbers.
3. Select a call. Its details open in a dialog.

Related: [Open the details of a call](../history/open-a-call.md#open-the-details-of-a-call), [Call a contact](#call-a-contact).

## Mark a contact as a favorite

1. In the list, select the contact. Its details open to the right of the list.
2. Select **Add Favorite**, below the contact's name. A gold star appears after the name in the list, and the button changes to **Remove favorite**.

Your colleagues do not see your stars. To remove a star, select **Remove favorite**.

Related: [Filter contacts by type](#filter-contacts-by-type), [Call a contact](#call-a-contact).

## Troubleshooting

### The list shows only some of your contacts

The search field keeps your last search, even after you leave Contacts or reload Voxbi. The type list shows **All** again each time you open Contacts.

1. In the search field, select the gray close icon at its right end. The full list returns.
2. In the type list, select **All**.

### A contact is missing

Voxbi loads your contacts when it starts, and another person's private contacts never show.

1. Clear the search and the type as in [The list shows only some of your contacts](#the-list-shows-only-some-of-your-contacts).
2. In the Mac app, if your Mac's contacts are missing, open the privacy settings of your Mac and allow Voxbi to use your contacts. See [Contacts, calendars and accessibility (Mac)](../getting-started/permissions.md#contacts-calendars-and-accessibility-mac).
3. In a browser, reload the page. In the Mac app, select **Quit** in its menu bar icon's menu, then open the app again.
4. If the contact is still missing, add it yourself as in [Add a contact](add-and-edit-contacts.md#add-a-contact).

### A star disappears

Voxbi keeps stars only on contacts saved in Voxbi, not on contacts labeled **Personal**, **Odoo** or **Microsoft**.

To keep a star, add the person as your own contact, as in [Add a contact](add-and-edit-contacts.md#add-a-contact), and mark that contact.

### Nothing happens when you select the call button

Voxbi has lost its phone connection, and after 6 seconds shows a notice, unless you closed that notice earlier.

1. Under the top bar, look for **Reconnecting…** or **Phone connection unauthorized**. At the top right, look for **Phone not set up**.
2. Follow the notice as [Read connection and call quality notices](../main-interface/notifications-and-desktop-app.md#read-connection-and-call-quality-notices) describes.
