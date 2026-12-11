---
title: Add and edit contacts
manual: voxbi-desktop
section: contacts
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [add contact, new contact, edit contact, delete contact, save caller number, remove phone number, address book, phone book]
legal: []
locale: en
---

## Add a contact

From any page, you can also type `new contact` in the search field in the middle of the top bar and select **New contact**. The figure, for an account without **Group** or **Global** rights, shows the names (1), a number and type (2), **Visibility** (3) and **Create contact** (4).

![The Add Contact dialog filled in for Hannah Weiss, with Private selected, numbered 1 to 4](images/add-and-edit-contacts-contacts-add-form.svg)

1. In the sidebar, select **Contacts**.
2. In the toolbar at the top of the content area, select **Add contact**. The **Add Contact** dialog opens.
3. Type the **First name** and **Last name** (1), 3 to 50 characters each.
4. In **Phone numbers** (2), type the number without spaces or hyphens. Use 9 to 15 digits, such as `02079460921`, or + and the international number, such as `+442079460921`.
5. In the drop-down right of the number, choose the type. **Mobile** is selected when the row opens.
6. Optional: To add another number, select **Add phone** at the right of **Phone numbers**. A new empty row appears, up to 6 rows.
7. Optional: Fill in **Email**, **Company** and **Job title**.
8. Optional: Under **Visibility** (3), select who sees the contact. **Private** is selected, and **Group** and **Global** show beside it only if your administrator allows them.
9. Select **Create contact** (4) at the bottom right. The dialog closes, **Contact added** appears, and the contact is in the list.

Related: [Settings on this form](#settings-on-this-form), [Save a number as a contact](#save-a-number-as-a-contact), [Create contact stays grayed out](#create-contact-stays-grayed-out).

## Edit a contact

1. In the sidebar, select **Contacts**.
2. In the list on the left of the content area, select the contact. Its details open right of the list, and a contact you can change has **Edit** and **Delete** below the name.
3. Select **Edit**. A dialog opens with the contact's details in the form.
4. Change the fields you need.
5. Optional: To remove a number, select the X at the right end of its row. The X shows when the form has 2 or more number rows.
6. Select **Update contact** at the bottom right. The dialog closes and the details show your changes, except **Job title**.

To remove one of 2 or more numbers without the form, select the gray trash icon left of its call button, then **Remove**. **Number removed** appears.

Related: [Edit and Delete are missing](#edit-and-delete-are-missing), [Delete a contact](#delete-a-contact).

## Delete a contact

Deleting a **Group** or **Global** contact deletes it for everyone who sees it. You cannot undo a delete.

1. In the sidebar, select **Contacts**.
2. In the list on the left of the content area, select the contact.
3. Select **Delete**, in red below the contact's name. The **Delete Contact** dialog opens.
4. Select **Delete Contact**. The dialog closes and the contact leaves the list.

Related: [Edit and Delete are missing](#edit-and-delete-are-missing).

## Save a number as a contact

Voxbi offers the save button only for a number that is not a colleague's and not in your contacts. On a call card, the person-plus icon (1) opens the two choices (2).

![A connected call card with the person-plus icon and the Save number choices, numbered 1 to 2](images/add-and-edit-contacts-save-number-popover.svg)

| Where | What to select |
|---|---|
| Your call card, once the call is connected or on hold | The person-plus icon in the card's top strip, left of the call quality bars while the call is connected |
| A call's row in **History**, in the sidebar | The person-plus icon left of the call button, shown when you point at the row |
| A call's details: in **History**, select the row but not its number | **Save number** at the top right of the dialog |

1. Select the person-plus icon or **Save number**. A box titled **Save number** shows the number and two choices.
2. Select a choice:

   | Choice | Then |
   |---|---|
   | **Create new contact** | The **Add Contact** dialog opens with the number. If the call showed a name, its first word fills **First name** and the rest **Last name**. Fill in any empty name, then select **Create contact**. **Contact added** appears. |
   | **Add to an existing contact** | Choose the **Number type**, type part of a name in **Search contacts**, then select the contact. The list shows only contacts you can edit. The box closes and **Number added** appears. |

Related: [Save number is missing](#save-number-is-missing), [Open the details of a call](../history/open-a-call.md#open-the-details-of-a-call).

## Settings on this form

| Field | What to know |
|---|---|
| **First name**, **Last name** | Required. 3 to 50 characters each. |
| **Phone numbers** | At least 1 and up to 6 numbers. Digits only: 9 to 15 digits, or + and the international number. An extension such as `103` is not accepted. |
| Number type | **Mobile**, **Fax** and **Other** are kept. **Home** is saved as Other. **Work** shows as Business. When you edit the contact, choose **Work** again, or the type becomes Other. Removing a number with the trash icon or adding one with **Add to an existing contact** turns the Business numbers already on the contact into Other. |
| **Email** | Optional. Up to 50 characters. |
| **Company** | Optional. 2 to 64 characters. |
| **Job title** | Optional. 3 to 32 characters. The details on the Contacts page do not show it. |
| **Shortcut** | Not saved. Leave it empty. |
| **Private** | Only you see the contact. |
| **Group** | Colleagues with access to the selected groups see the contact. With 1 group, a line names it. With 2 or more, choose them in **Select groups**. |
| **Global** | Everyone in your company sees the contact. |

## Troubleshooting

### Create contact stays grayed out

A required field is empty, or a value is not in a format the form accepts.

1. Fill in **First name**, **Last name** and every phone row.
2. Check each number: 9 to 15 digits, or + and the international number. An extension such as `103` is not accepted.
3. Remove an empty phone row with the X at the right end of the row.
4. Check that the email address is complete.

### The contact is not saved or deleted

You see **Operation failed** after **Create contact**, or the dialog stays open after **Update contact** or **Delete Contact**.

1. Remove spaces, hyphens and brackets from each phone number.
2. Check that each name has 3 to 50 characters, the company 2 to 64 and the job title 3 to 32.
3. Select the button again. **Retry** on the message does not save.
4. If it fails again, check your internet connection, then ask your administrator.

### Edit and Delete are missing

You can change your own **Private** contacts, the contacts of your group or groups you manage, and **Global** contacts if your administrator allows it. Contacts labeled **Personal**, **Odoo** or **Microsoft** come from other address books, and you cannot change them.

1. In a window 640 pixels wide or less, select the three-dot button at the right end of the name row, then **Edit** or **Delete**.
2. Ask your administrator to change a shared contact you cannot edit.

### Save number is missing

The number belongs to a colleague or is already in your contacts. On a call card, the button shows once the call is connected or on hold, and never on a conference call.
