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

1. In the sidebar, select **Contacts**.
2. In **Filter contacts...**, type part of a name or company, such as `harbor`.
3. In the list, select the contact. Its details open on the right.

Search covers first names, last names, companies and phone numbers, not email addresses.

Related: [Filter contacts by type](#filter-contacts-by-type), [Call a contact](#call-a-contact), [Search for a colleague, contact or call](../main-interface/search-and-assistant.md#search-for-a-colleague-contact-or-call).

## Filter contacts by type

1. On the Contacts page, select the type list, the second box above the list. It shows **All** when the page opens.
2. Select a type.

| Type | Shows |
|---|---|
| **Favorites** | The contacts you marked as a favorite. |
| **Private** | Contacts only you can see. |
| **Global** | Contacts the whole company shares and, in the Mac app, your Mac's contacts. |
| **Local** | Only your Mac's contacts, labeled **Personal**. In the Mac app, not in a browser. |
| **Odoo**, **Microsoft** | Contacts from your company's Odoo business software or Microsoft 365 account. Shown only if your company connected it. If one is missing, ask your administrator. |

Contacts your administrator shares with you and selected colleagues are labeled **Group**. There is no Group type: find them under **All**.

Related: [Search your contacts](#search-your-contacts), [Mark a contact as a favorite](#mark-a-contact-as-a-favorite), [Add a contact](add-and-edit-contacts.md#add-a-contact).

## Sort contacts and jump to a letter

Find the name order list (3), sort direction (4) and letter bar (5) above the list.

![The Contacts toolbar with the search box, type list, name order list, sort direction and letter bar, numbered 1 to 5](images/find-contacts-contacts-toolbar.svg)

1. On the Contacts page, select the name order list (3).
2. Select **First name** or **Last name**. With Last name, the list shows Keller Martin and sorts by Keller.
3. Optional: To sort from Z to A, select the sort direction (4).
4. In the letter bar (5), select the first letter of the name as the list shows it. With Last name selected, that is the last name.

The list scrolls to the first contact with that letter. Gray letters have no contacts.

Related: [Search your contacts](#search-your-contacts), [Filter contacts by type](#filter-contacts-by-type).

## Call a contact

1. On the Contacts page, select the contact in the list.
2. In the **Phone** section, find the number you want to call.
3. Select the green call button at the end of that number's row (2), not the trash icon left of it.

   ![The detail panel for Martin Keller, with Add Favorite (1) and the call button on a phone number (2) marked](images/find-contacts-contacts-detail.svg)

A card marked **Calling** appears at once at the top right of the window. A call you were on goes on hold.

The person you call sees your line, the work number at the top of the sidebar: see [Choose the line you call from](../main-interface/make-calls.md#choose-the-line-you-call-from). With deskphone calls on (the deskphone icon, left in the top bar), your deskphone rings instead.

Under **Recent calls**, a row's green button calls back.

Related: [Mark a contact as a favorite](#mark-a-contact-as-a-favorite), [Open the details of a call](../history/open-a-call.md#open-the-details-of-a-call).

## Mark a contact as a favorite

1. On the Contacts page, select the contact in the list.
2. In the contact's panel, select **Add Favorite** (1 in the figure above).
3. Check that a star shows right after the contact's name in the list. No message appears.

To see only your favorites, select **Favorites** in the type list. To remove the star, select the contact, then select **Remove favorite**.

Related: [Filter contacts by type](#filter-contacts-by-type), [Call a contact](#call-a-contact).

## Troubleshooting

### The list shows only some of your contacts

The search box keeps your last search, even after you leave Contacts.

1. Clear the search box.
2. In the type list, select **All**.

### A contact is missing

The list loads when Voxbi Desktop starts. Restarting it picks up a colleague's new contact. Another person's **Private** contacts never show.

1. Clear the search box and select **All** in the type list.
2. Quit the Mac app from its menu bar icon and open it again. In a browser, reload the page.
3. If the contact is still missing, add it yourself. See [Add a contact](add-and-edit-contacts.md#add-a-contact).

### Nothing happens when you select the call button

Voxbi lost its phone connection. Look for a notice at the top of the window. If it is **Reconnecting…**, call again once it goes away. For other notices, see [The number disappears, but no call starts](../main-interface/make-calls.md#the-number-disappears-but-no-call-starts).
