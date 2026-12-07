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

After a call, [Save a number as a contact](#save-a-number-as-a-contact) fills in the number for you.

1. In the sidebar, select **Contacts**, then select **Add contact** at the top of the page. From any page, you can also type `new contact` in the search box in the middle of the top bar and select **New contact**.
2. Type the **First name** and **Last name**, each at least 3 characters.
3. In **Phone numbers**, type digits only: 9 to 15, such as `02079460921`, or + and the international number, such as `+442079460921`. In the drop-down to its right, choose the type.
4. Optional: To add another number, select **Add phone**. A contact holds up to 6 numbers.
5. Optional: Fill in **Email**, **Company** and **Job title**. Leave **Shortcut** empty: it is not saved.
6. Optional: In **Visibility**, choose who sees the contact: **Private** (only you, the default), **Group** (the colleagues in your group) or **Global** (everyone in your company). With Group, a line under the cards names the group. If a drop-down shows there instead, a group is already selected, and you can add others. If you see only Private, your administrator (the person who manages Voxbi for your company) has not allowed the other two.
7. Check the names (1), each number and its type (2), and the visibility (3), then select **Create contact** (4).

   ![The Add Contact dialog filled in for Hannah Weiss of Blue Harbor Shipping, with Private selected, numbered 1 to 4](images/add-and-edit-contacts-contacts-add-form.svg)

The dialog closes, **Contact added** appears, and the contact is in your Contacts list.

Related: [Settings on this form](#settings-on-this-form), [Create contact stays grayed out](#create-contact-stays-greyed-out).

## Edit a contact

Saving removes the contact's speed dial codes, the short codes starting with `*#` that call it. A contact has one when its details show **Speed dial** under a number.

1. In the sidebar, select **Contacts**, then select the contact in the list.

   In the details, **Edit** (1) and **Delete** (2) are at the top, and a trash icon (3) is next to each number's call button.

   ![A contact's details with Edit, Delete and the trash icon on a number row, numbered 1 to 3](images/add-and-edit-contacts-contacts-detail-actions.svg)

2. Select **Edit**.
3. Change the fields you need. To remove a number, select the X at the end of its row (each row has one when the contact has 2 or more numbers).
4. Select **Update contact**. The dialog closes and the details show your changes.

To remove one number without opening the form, select the trash icon next to its call button, then select **Remove**. **Number removed** appears. The icon shows when the contact has 2 or more numbers, and removing a number also removes the speed dial codes.

Related: [Edit and Delete are missing](#edit-and-delete-are-missing).

## Delete a contact

Deleting a contact labeled Group or Global deletes it for everyone. You cannot undo a delete.

1. In the sidebar, select **Contacts**, then select the contact in the list.
2. In the contact's details, select **Delete**.
3. In the confirmation, select **Delete Contact**. The contact leaves the list.

## Save a number as a contact

Use this after a call with someone who is not in your contacts yet. The save button is a person icon with a plus sign:

| Where | What to select |
|---|---|
| Your call's card, on the right of the window | The icon in the card's top bar, left of the quality icon |
| A call's row in **History**, in the sidebar | The icon at the end of the row, shown when you point at the row |
| A call's details (in **History**, select the caller's name) | **Save number**, at the top |

1. Select the save button for the call.
2. Select what to do with the number:

   | Choice | Then |
   |---|---|
   | **Create new contact** | The form opens with the number. If the call showed a name, its first word fills **First name** and the rest **Last name**. Fill in any empty name, then select **Create contact**. |
   | **Add to an existing contact** | First choose the **Number type**. Then type part of the name in the search box and select the contact. The list shows only contacts you can edit. |

A message confirms the contact or the number was added.

## Settings on this form

| Field | What to know |
|---|---|
| **First name**, **Last name** | Required. 3 to 50 characters each. |
| **Email** | Up to 50 characters. |
| **Company** | 2 to 64 characters. |
| **Job title** | 3 to 32 characters. |

## Troubleshooting

### Create contact stays grayed out {#create-contact-stays-greyed-out}

A required field is empty, or a value is not in a format the form accepts.

1. Fill in both names and at least one phone number.
2. Check each number: 9 to 15 digits, or + and the international number. An extension such as `103` is not accepted.
3. Remove any empty phone row with the X at the end of the row.
4. Check that the email address is complete.

### The contact is not saved or deleted

You see **Operation failed** after you select **Create contact**, or the dialog stays open after you select **Update contact** or **Delete Contact**.

1. Remove spaces, hyphens and brackets from each phone number.
2. Check that each name has at least 3 characters, the company at least 2, and the job title 3 to 32.
3. Select the button again. **Retry** on the message does not save.
4. If it fails again, check your internet connection, then ask your administrator.

### Edit and Delete are missing

You can change your private contacts, the contacts of your groups, and global contacts if your administrator allows it. For any other shared contact, ask your administrator. Contacts from other address books cannot be changed here. Their label reads Personal (your computer's address book), Odoo (your company's Odoo CRM) or Microsoft (your Microsoft account).

### Save number is missing

The number belongs to a colleague or is already in your contacts. During a call, the button shows once the call is connected, and never on a conference call.

### A speed dial code does not work

**Shortcut** is not saved, and editing a contact or its numbers removes its speed dial codes. Ask your administrator to add the speed dial again.
