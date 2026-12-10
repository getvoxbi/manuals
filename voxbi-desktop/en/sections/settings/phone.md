---
title: Phone
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [ringtone, call alert, second call sound, mobile twinning, ring my mobile, phone buttons, programmable keys, speed dial key, latest calls, call details panel, phone links, tel links, default phone app]
legal: []
locale: en
---

## Change how incoming calls sound

1. Select the gear icon at the right end of the top bar. The Settings window opens.
2. Under **Calls**, select **Phone**.
3. In **Ringtone**, select a sound. It plays once.
4. Optional: To hear it again, select **Preview**.
5. Optional: To get two short beeps every 4 seconds instead of your ringtone for a second call during a call, turn on **Call alert**.

Your choices save by themselves and apply on every computer where you sign in to Voxbi.

Related: [Ring your mobile with your extension](#ring-your-mobile-with-your-extension). To change how loud calls ring, see [Choose where calls ring](audio.md#choose-where-calls-ring).

## Ring your mobile with your extension

A mobile twinning rings your mobile along with your phones when someone calls your extension, until you turn it off. The first phone you answer takes the call. To ring only your mobile, use a forward, see [Create a forward](call-forwards.md#create-a-forward).

1. Select the gear icon at the right end of the top bar, then **Phone**.
2. Select **Create new twinning**, the plus button at the right of the **Mobile twinnings** title.
3. In **Dial strategy**, select **GSM only**, a normal call to your mobile.
4. In **Phone number**, type your mobile number with the country code, for example `+442079460913`. Spaces are fine.
5. In **Delay**, select **Simultaneously with extension**, or **After a delay of** and 5 to 30 seconds to answer at your desk first. The form starts at 5 seconds.
6. Select **Create twinning**.

The twinning appears in the list with its number and its switch on. It rings once your administrator applies phone system changes. Then call your extension from another phone.

The finished form, with callouts 1 to 4 for steps 3 to 6:

![The New twinning form with GSM only, a mobile number, a 10-second delay and the Create twinning button, numbered 1 to 4](images/phone-twinning-form.svg)

Related: [Turn off, change or delete a twinning](#turn-off-change-or-delete-a-twinning), [Your mobile does not ring](#your-mobile-does-not-ring).

## Turn off, change or delete a twinning

1. Select the gear icon at the right end of the top bar, then **Phone**.
2. In **Mobile twinnings**, find the twinning by its number.
3. Use the switch and the icons at the top of the twinning:

   | To | Do this |
   |---|---|
   | Turn it off or on | Turn the switch off or on. The change applies at once. |
   | Change it | Select the pencil icon beside the switch, change the form, then select **Update twinning**. |
   | Delete it | Select the trash icon, then **Delete**. You cannot undo this. |

If a twinning reads "This twinning is managed by your administrator and can't be changed or deleted.", you can only turn it off or on.

Related: [Ring your mobile with your extension](#ring-your-mobile-with-your-extension), [A twinning is not saved](#a-twinning-is-not-saved).

## Program your phone buttons

A phone button is a programmable key on your deskphone. If you have no deskphone, skip this topic.

1. Select the gear icon at the right end of the top bar, then **Phone**.
2. In **Phone buttons**, select **Add**.
3. Optional: In **Position**, select another free key. Numbers continue after the keys under **Lines (auto-assigned)**.
4. In **Type**, select **Extension** to call a colleague or **Speed dial** to call an outside number.
5. In **Label**, type a name for the key.
6. Pick the colleague in **Extension**, or type the number in **Phone number**.
7. Select **Add**.

The button then shows in the list. Your deskphone gets the change about 2 minutes after your last edit.

In the list of buttons, each row starts with its position number (2).

![The Phone buttons card with one line key, three buttons, the Add button, the edit and trash icons and a lock icon, numbered 1 to 4](images/phone-phone-buttons-list.svg)

To change one of your buttons, point to its row, select **Edit** (3, the pencil icon), then **Save**. To delete it, select **Delete** (the trash icon), then **Delete** again. Drag the row from any point to move it.

A company or group row without a lock icon has a pencil-in-a-square icon at its right. To replace that button with your own, select the icon, fill in the form, then select **Add**.

A row with a lock icon (4) cannot be changed. A warning icon marks your button that a lock replaced: it does nothing, so delete it.

Related: [A phone button does nothing](#a-phone-button-does-nothing).

## Show your latest calls in the sidebar

1. Select the gear icon at the right end of the top bar, then **Phone**.
2. Turn on **Latest calls**.

The left sidebar now shows your 3 most recent calls, with the time or date. Select one, then **Call** to call back or **Open call detail** to open it in your history. If the list is missing, make the window taller or expand the sidebar, see [Collapse or expand the sidebar](../main-interface/get-around.md#collapse-or-expand-the-sidebar).

Related: [Open call details automatically](#open-call-details-automatically). To read a call's details, see [Open the details of a call](../history/open-a-call.md#open-the-details-of-a-call).

## Open call details automatically

This setting opens the call details panel beside the call card, the card of a ringing or active call. It opens when the other person is a colleague, a saved contact or a number in your call history.

1. Select the gear icon at the right end of the top bar, then **Phone**.
2. Turn **Auto show call details** on or off.
3. Optional: **Call information** shows only if your company uses Smart IVR, a voice-routed phone menu, or Odoo, a customer records app. Turn off a source to remove its tab from the panel: the Smart IVR summary or the Odoo customer record.

To check, call a colleague: the panel opens by itself. With the setting off, open the panel with **Show details** on the call card.

Related: [Answer or reject an incoming call](../main-interface/answer-and-manage-calls.md#answer-or-reject-an-incoming-call), [Show your latest calls in the sidebar](#show-your-latest-calls-in-the-sidebar).

## Open phone links in Voxbi

1. Select the gear icon at the right end of the top bar, then **Phone**.
2. If the card is **Use Voxbi for tel: links** (phone number links on web pages), select **Register as handler** and allow it if asked. If it is **Phone links**, select **Make Voxbi the default**, which then reads **Voxbi is the default**.
3. If macOS says it kept another app for phone links, open FaceTime, go to Settings > General, and choose Voxbi under Default for calls.

To check, select a phone number link on a web page: Voxbi calls it.

Related: [Phone links do nothing in your browser](#phone-links-do-nothing-in-your-browser). For other ways to call, see [Dial a number](../main-interface/make-calls.md#dial-a-number).

## Troubleshooting

### Your mobile does not ring

1. In **Mobile twinnings**, check that the twinning's switch is on and the number is right.
2. Turn off do not disturb, see [Turn do not disturb on or off](../main-interface/status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off). Turn off any Always forward in **Call forwards**, the card above **Mobile twinnings**.
3. If your mobile does not ring for team calls or your company's main number, ask your administrator. They decide which calls ring mobiles.

### A twinning is not saved

1. If the form reads "Enter a valid phone number with country code." although the number is right, another of your twinnings uses it. Change or delete that twinning first.
2. If the form stays open with no message, check the services that save twinnings, **HPP** (High Performance Poller) and **Cockpit**, on the **Diagnostics** page. See [Check the status of Voxbi services](diagnostics.md#check-the-status-of-voxbi-services).
3. When both read **Reachable**, select **Create twinning** again. If they do not, ask your administrator.

### A phone button does nothing

1. Wait 2 minutes after your last edit.
2. Ask your administrator which button types your deskphone supports.

### Phone links do nothing in your browser

If **Register as handler** does nothing, use the Mac app instead.
