---
title: Call forwards
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [call forwarding, forward calls, divert, redirect calls, send calls to mobile, turn off call forwarding, edit a forward, which forward applies]
legal: []
locale: en
---

## Create a forward

1. Select the gray gear icon at the right end of the top bar. The settings dialog opens.
2. In the sidebar of the settings dialog, select **Phone**.
3. Scroll to **Call forwards**, the third card in the content area. With no forwards, the card reads **No call forwards configured**.
4. Select **Create new forward** at the top right of the card. The **New forward** form replaces the list in the card.
5. In **Type**, the first field, select **Internal** for calls from colleagues or **External** for calls from outside numbers.
6. If you selected **External**, select the work number your callers dial in **Caller ID**, to the right of **Type**.
7. In **When**, the next field, select when the forward applies:

   | When | The forward applies |
   |---|---|
   | **Always** | As soon as a call comes in, before your phones ring. |
   | **When busy** | While you are on a call. |
   | **On DND** | While do not disturb is on. If the top bar has no do not disturb button, your administrator has not allowed it for you. |
   | **On logout** | While none of your deskphones or apps is connected to the phone system. |
   | **After 10 seconds** | When you have not answered after 10 seconds of ringing. A call that rings for 10 seconds or less is not forwarded. |

8. In **Action**, the field after **When**, select where calls go, and fill in the field that appears:

   | Send calls to | Action | Fill in |
   |---|---|---|
   | A number, such as your mobile | **Forward to number** | **Destination number**, with the country code, for example `+442079460912` |
   | An extension | **Forward to extension** | **Extension** |
   | A colleague | **Forward to user** | **User** |
   | Nobody, the call ends | **Hangup** | Nothing |

9. Optional: To save the forward turned off, turn off the **Enabled** switch at the bottom of the form.
10. Select **Create forward** at the bottom right of the form. The form closes and the new forward shows as a row in the card.

To forward all your calls, create one **Internal** forward and one **External** forward for each number in **Caller ID**. Each row shows its Type and When badges (1), where calls go (2), its switch (3) and its trash icon (4).

![A forward row in the Call forwards card: badges, where calls go, the switch and the trash icon, numbered 1 to 4](images/call-forwards-list.svg)

Related: [Turn a forward off or on](#turn-a-forward-off-or-on), [How forwards work](#how-forwards-work), [Your calls are not forwarded](#your-calls-are-not-forwarded), [Ring your mobile with your extension](phone.md#ring-your-mobile-with-your-extension).

## Turn a forward off or on

A forward has no end date and keeps working after you close Voxbi Desktop. Nothing in the sidebar or the top bar shows that it is on.

1. Select the gray gear icon at the right end of the top bar, then **Phone** in the sidebar of the settings dialog.
2. In the **Call forwards** card, find the forward by its badges and by where it sends calls. Forwards your administrator made for you are in the same list.
3. Select the switch to the left of the trash icon on the forward's row. The switch turns gray and the forward stays in the list.
4. If you made one **External** forward for each number in **Caller ID**, turn off each of them. The rows do not show which number each one is for.
5. Select the switch again to turn the forward back on. The switch turns to the accent color.

Related: [How forwards work](#how-forwards-work), [Change or delete a forward](#change-or-delete-a-forward), [Turn do not disturb on or off](../main-interface/status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off).

## Change or delete a forward

You cannot edit a forward, so to change one, delete it and create a new one. To stop a forward without losing it, turn it off instead.

1. Select the gray gear icon at the right end of the top bar, then **Phone** in the sidebar of the settings dialog.
2. In the **Call forwards** card, select the gray trash icon at the right end of the forward's row. The **Delete forward** dialog opens and says that you cannot undo this.
3. Select **Delete**, the red button at the bottom right of the dialog. The dialog closes and the row disappears from the list.
4. Optional: To replace the forward, select **Create new forward** and fill in the form as in [Create a forward](#create-a-forward).

Related: [Create a forward](#create-a-forward), [Turn a forward off or on](#turn-a-forward-off-or-on).

## How forwards work

If **Caller ID** lists no number, every forward applies to all your calls. With one number, a company setting decides whether **Type** applies. With two or more, **Internal** forwards apply to calls from colleagues, and each **External** forward to calls to its **Caller ID** number.

When several forwards match a call, the phone system checks them in an order you cannot see or change. The first one that applies at once wins, even over **After 10 seconds**.

Related: [Create a forward](#create-a-forward), [Turn a forward off or on](#turn-a-forward-off-or-on).

## Troubleshooting

### You cannot select Create forward

**Create forward** stays disabled until the form has what the forward needs.

1. If **Type** is **External**, select a number in **Caller ID**. If **Caller ID** lists no number, set **Type** to **Internal** instead.
2. If **Action** is **Forward to number**, **Forward to extension** or **Forward to user**, fill in the field that appears for it.

### Your change is not saved

Voxbi Desktop shows no message when it cannot save a change. The form or dialog stays open, or the switch stays where it was.

1. In the sidebar of the settings dialog, select **Diagnostics** near the bottom.
2. In the **Services** card, find the **Cockpit** tile.
3. If the tile reads **Reachable**, make your change again. If it fails again, ask your administrator.
4. If the tile reads anything else, follow [Check the status of Voxbi services](diagnostics.md#check-the-status-of-voxbi-services).

### Your calls are not forwarded

A new or changed forward takes about 10 seconds to reach the phone system.

1. In the **Call forwards** card, check that the forward's switch is on. An off switch is gray.
2. Check where the forward sends calls. If that is wrong, delete the forward and create it again.
3. Turn off the forwards you do not need, then have a colleague call you to test.
4. If outside calls are not forwarded, create an **External** forward for each number in **Caller ID**.

### Settings has no Phone section

Phone calls are turned off for your account. Ask your administrator to turn them on.
