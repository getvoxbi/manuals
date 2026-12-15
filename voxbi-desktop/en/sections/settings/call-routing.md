---
title: Call routing
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [call routing, call forwarding, forward calls, divert, redirect calls, send calls to mobile, turn off call forwarding, edit a forward, which forward applies, mobile twinning, ring my mobile, right to disconnect]
legal: []
locale: en
---

## Create a forward

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Call routing**.
2. At the right of **Call forwards**, select **Add forward**. The **New forward** form opens.
3. In **Type**, select **Internal** for calls from colleagues or **External** for calls from outside numbers.
4. If you selected **External**, select the work number your callers dial in **Caller ID**.
5. In **When**, select when the forward applies:

   | When | The forward applies |
   |---|---|
   | **Always** | As soon as a call comes in, before your phones ring. |
   | **When busy** | While you are on a call. |
   | **On timeout** | Never. The phone system ignores this choice. |
   | **On DND** | While do not disturb is on. If the top bar has no do not disturb button, your administrator has not allowed it for you. |
   | **On logout** | While none of your deskphones or apps is connected to the phone system. |
   | **After 10 seconds** | When you have not answered after 10 seconds of ringing. A call that rings for 10 seconds or less is not forwarded. |

6. In **Action**, select where calls go, and fill in the field that appears:

   | Send calls to | Action | Fill in |
   |---|---|---|
   | A number, such as your mobile | **Forward to number** | **Destination number**, with the country code, for example `+442079460912` |
   | An extension | **Forward to extension** | **Extension** |
   | A colleague | **Forward to user** | **User** |
   | Nowhere. The phone system ignores this action, and while the forward is on, it can stop your other forwards. | **Forward to voicemail** | **Voicemail user** and **Voicemail greeting** |
   | Nobody, the call ends | **Hangup** | Nothing |

7. Select **Create forward**.

To forward all your calls, create one **Internal** forward and one **External** forward for each number in **Caller ID**.

Related: [Turn a forward off or on](#turn-a-forward-off-or-on), [How forwards work](#how-forwards-work), [Your calls are not forwarded](#your-calls-are-not-forwarded), [Ring your mobile with your extension](#ring-your-mobile-with-your-extension).

## Turn a forward off or on

A forward has no end date and keeps working after you close Voxbi Desktop. Nothing in the sidebar or the top bar shows that it is on.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Call routing**.
2. In **Call forwards**, find the forward by its **When** choice (1) and by where it sends calls (2).
3. Select the switch (3) on the forward's row.
4. If you made one **External** forward for each number in **Caller ID**, turn off each of them. The rows do not show which number each one is for.
5. Select the switch again to turn the forward back on.

![Call forwards shows Internal (Anna Becker) and External (+442079460912) forwards: When title and badge (1), target (2), switch (3) and trash icon (4).](images/call-routing-forwards-list.svg)

Related: [How forwards work](#how-forwards-work), [Change or delete a forward](#change-or-delete-a-forward), [Turn do not disturb on or off](../main-interface/status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off).

## Change or delete a forward

You cannot edit a forward, so to change one, delete it and create a new one. To stop a forward without losing it, turn it off instead.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Call routing**.
2. In **Call forwards**, select the trash icon on the forward's row. The **Delete forward** dialog says that you cannot undo this.
3. Select **Delete**.

Related: [Create a forward](#create-a-forward), [Turn a forward off or on](#turn-a-forward-off-or-on).

## Ring your mobile with your extension

A mobile twinning rings your mobile along with your phones when someone calls your extension. To ring only your mobile, [create a forward](#create-a-forward) instead.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Call routing**.
2. At the right of **Mobile twinnings**, select **Add twinning**. A card titled **New twinning** opens.
3. In **Dial strategy** (1), select **GSM only**, a normal call to your mobile. Leave **FMC** off.
4. In **Phone number** (2), type your mobile number with the country code, for example `+442079460913`. Spaces are fine.
5. In **Delay**, select **Simultaneously with extension**, or **After a delay of** (3) and 5 to 30 seconds to answer at your desk first.
6. Select **Create twinning** (4).
7. Ask your administrator to apply phone system changes.

![New twinning card in Call routing: FMC off, Dial strategy GSM only (1), mobile number (2), After a delay of 10 seconds (3) and Create twinning (4).](images/call-routing-twinning-form.svg)

Related: [Turn off, change or delete a twinning](#turn-off-change-or-delete-a-twinning), [Your mobile does not ring](#your-mobile-does-not-ring).

## Turn off, change or delete a twinning

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Call routing**.
2. In **Mobile twinnings**, find the twinning by its number.
3. Use the switch or the three-dot icon at the right of the twinning:

   | To | Do this |
   |---|---|
   | Turn it off or on | Turn the switch off or on. The change reaches the phone system within seconds. |
   | Change it | Select the three-dot icon, then **Edit twinning**. Change the form, then select **Update twinning**. The change works once your administrator applies phone system changes. |
   | Delete it | Select the three-dot icon, then **Delete twinning**, then **Delete**. You cannot undo this. |

If a twinning reads "This twinning is managed by your administrator and can't be changed or deleted.", you can only turn it off or on.

Related: [Ring your mobile with your extension](#ring-your-mobile-with-your-extension), [A twinning is not saved](#a-twinning-is-not-saved).

## Turn right to disconnect on or off

Right to disconnect stops your twinnings, on your mobile or in Teams, from ringing with your extension. It acts while your status is one your administrator marked as unavailable, unless they set that status to ring anyway.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Call routing**.
2. Turn **Right to disconnect** on or off. If the switch moves back, the change was not saved.

Related: [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status), [Ring your mobile with your extension](#ring-your-mobile-with-your-extension).

## How forwards work

When several forwards match a call, the first one that applies at once wins, even over **After 10 seconds**. You cannot see or change the order.

Related: [Create a forward](#create-a-forward), [Turn a forward off or on](#turn-a-forward-off-or-on).

## Troubleshooting

### You cannot select Create forward

**Create forward** stays disabled until the form has what the forward needs.

1. If **Type** is **External**, select a number in **Caller ID**. If **Caller ID** lists no number, set **Type** to **Internal** instead.
2. Fill in every field that appears for the **Action** you selected.

### Call forwards has no Add forward button

Your administrator manages your forwards, and the list reads **Set by your administrator**. Ask them to add, change or turn off a forward.

### Your change is not saved

Voxbi Desktop shows no message when it cannot save a change. The form or dialog stays open, or the switch stays where it was.

1. In the list on the left of Settings, select **Diagnostics**.
2. If the **Status and forwarding** tile reads **Reachable**, make your change again. Otherwise, follow [Check the status of Voxbi services](diagnostics.md#check-the-status-of-voxbi-services).

### Your calls are not forwarded

A new or changed forward takes about 10 seconds to reach the phone system.

1. In **Call forwards**, check that the forward's switch is on.
2. Check where the forward sends calls. If that is wrong, delete the forward and create it again.
3. If outside calls are not forwarded, create an **External** forward for each number in **Caller ID**.

### Your mobile does not ring

1. In **Mobile twinnings**, check that the twinning's switch is on and the number is right.
2. Turn off do not disturb and any **Always** forward. See [Turn do not disturb on or off](../main-interface/status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off).
3. If **Right to disconnect** is on, check that your status is not an unavailable one.
4. If your mobile does not ring for team calls or your company's main number, ask your administrator.

### A twinning is not saved

1. If the form reads "Enter a valid phone number with country code." although the number is right, another of your twinnings uses it. Change or delete that twinning first.
2. If the form stays open with no message, open **Diagnostics**. When the **Account and contacts** and **Status and forwarding** tiles read **Reachable**, select **Call routing** and add the twinning again.

### You do not see Right to disconnect

Your administrator has not allowed it for your account. Ask them to turn it on.

### Settings has no Call routing entry

Phone calls are turned off for your account. Ask your administrator to turn them on.
