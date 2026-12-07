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

1. Select the gear icon at the right end of the top bar, then **Phone** in the left sidebar.
2. In the **Call forwards** panel, select **Create new forward** at its top right.
3. In **Type**, the first field, select **Internal** for calls from colleagues. To forward all your calls, step 8 adds **External** forwards for calls from outside your company.
4. If you selected **External**, open **Caller ID** at the right of **Type** and select the work number your callers dial.
5. In **When**, select when the forward applies:

   | When | The forward applies |
   |---|---|
   | **Always** | As soon as a call comes in. Your phones do not ring. |
   | **When busy** | While you are on a call. |
   | **After 10 seconds** | When you have not answered after 10 seconds of ringing. |
   | **On DND** | While do not disturb is on. |

   Do not select **On timeout**: it never applies. Use **After 10 seconds** instead.
6. In **Action**, select where calls go and fill in the field that appears:

   | Send calls to | Action | Fill in |
   |---|---|---|
   | A number, such as your mobile | **Forward to number** | **Destination number**, with the country code, for example `+442079460912` |
   | A colleague | **Forward to user** | **User** |
   | An extension | **Forward to extension** | **Extension** |

   Do not select **Forward to voicemail**: it does not forward calls.
7. Select **Create forward** at the bottom right.
8. Repeat steps 2 to 7 with **Type** set to **External**, once for each number in **Caller ID**, with the same **When** and **Action**. If **Caller ID** lists no number, select **Cancel**: the Internal forward is enough.

Check the new forwards in the list. Then test them: have a colleague call you, and call your work number from an outside phone. The badges (1) repeat your Type and When, and the line below (2) shows where calls go. The switch (3) turns a forward off and the trash icon (4) deletes it.

![The Call forwards list with two forwards: badges, where calls go, switch and trash icon, numbered 1 to 4](images/call-forwards-list.svg)

The forwards keep working after you close Voxbi Desktop.

Related: [Turn a forward off or on](#turn-a-forward-off-or-on), [How forwards work](#how-forwards-work), [Your calls are not forwarded](#your-calls-are-not-forwarded), [Ring your mobile with your extension](phone.md#ring-your-mobile-with-your-extension).

## Turn a forward off or on

A forward stays on until you turn it off.

1. Select the gear icon at the right end of the top bar, then **Phone**.
2. In **Call forwards**, find the forward by its badges and by where it sends calls.
3. Turn off the switch at the right end of the forward. It turns gray.
4. If you made one forward per number, turn off each one.

The forward stays in the list: turn the switch on to use it again. Your administrator, the person who manages Voxbi in your company, can create forwards for you too. Turn them off the same way.

Related: [How forwards work](#how-forwards-work), [Change or delete a forward](#change-or-delete-a-forward). To stop calls from ringing without forwarding them, see [Turn do not disturb on or off](../main-interface/status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off).

## Change or delete a forward

You cannot edit a forward: delete it and create a new one. To stop it for some time, turn it off instead.

1. Select the gear icon at the right end of the top bar, then **Phone**.
2. In **Call forwards**, select the trash icon at the right end of the forward.
3. In the confirmation, select **Delete**. You cannot undo this.
4. Optional: To replace the forward, select **Create new forward** and fill in the form.

Related: [Create a forward](#create-a-forward), [Turn a forward off or on](#turn-a-forward-off-or-on).

## How forwards work

If **Caller ID** lists no number, every forward applies to all your calls, whatever its Type. With one number, that depends on a setting only your administrator sees. The forwards in step 8 of [Create a forward](#create-a-forward) work either way.

When several forwards are on, the phone system uses the first one that applies to the call. You cannot see or change that order, so turn off the forwards you do not need. For example, turn off an Always forward before you rely on a When busy forward.

## Troubleshooting

### You cannot select Create forward

1. If **Type** is set to **External**, select an entry in **Caller ID**.
2. Fill in the field that goes with your action.

### Your change is not saved

Voxbi Desktop shows no message when it fails to save a change.

1. If the form is still open, select **Create forward** again.
2. If the form is closed, reopen the **Phone** settings and check whether your change is there.
3. If it is not, select the gear icon at the right end of the top bar, then **Diagnostics** in the left sidebar. In the **Services** card, find the **Cockpit** tile, which saves your forwards.
4. When the tile reads **Reachable**, repeat your change. If it fails again, ask your administrator.
5. If the tile reads anything else, see [Check the status of Voxbi services](diagnostics.md#check-the-status-of-voxbi-services).

### Your calls are not forwarded

1. Check that the forward's switch is on.
2. Check where the forward sends calls. If that is wrong, delete the forward and create it again.
3. Delete any forward that reads On timeout or Forward to voicemail: neither forwards calls, and a voicemail forward can stop your other forwards.
4. Turn off the forwards you do not need, then test again.
5. If outside calls are not forwarded, create an External forward for the number those callers dial.

### Settings has no Phone section

Ask your administrator to check that phone calls are turned on for your account.
