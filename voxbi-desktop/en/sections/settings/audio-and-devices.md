---
title: Audio and devices
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [microphone, speaker, headset, audio devices, device pair, test call, Bluetooth headset, headset buttons, microphone detection, echo]
legal: []
locale: en
---

## Choose your microphone and speaker {#choose-your-microphone-and-speaker}

1. In the top bar, select **Settings** (the gear icon).
2. In the list on the left, select **Audio and devices**.
3. Under **Devices**, in the list at the right of **Microphone**, select your headset or microphone.
4. In the list at the right of **Speakers**, select where you want to hear your calls.

Your choice applies at once, also to a call in progress. If you unplug the device, calls go back to **Default**, the device set in your computer's sound settings.

Related: [Test your microphone and speakers](#test-your-microphone-and-speakers), [Save a pair of devices](#save-a-pair-of-devices), [Choose the microphone and speaker for a call](../main-interface/answer-and-manage-calls.md#choose-the-microphone-and-speaker-for-a-call), [Microphone](../getting-started/permissions.md#microphone).

## Test your microphone and speakers {#test-your-microphone-and-speakers}

1. In the top bar, select **Settings** (the gear icon), then **Audio and devices**.
2. Put on your headset or lower your speaker volume: the speaker test plays at full volume.
3. Select **Test microphone** and speak. A bar below **Microphone** moves as you talk, and you hear yourself.
4. Select **Stop test**, which replaced **Test microphone**.
5. Select **Test speakers**. Your ringtone plays until you select **Stop test**.
6. Optional: In the **Test call** row, select **Start test call**. The row then shows whether your voice got through the phone system and back.

The test call is silent and shows in your call history.

![Audio and devices, Devices group: Microphone and Speakers lists on Default with Test microphone and Test speakers, and Test call below them.](images/audio-and-devices-devices.svg)

Related: [Choose your microphone and speaker](#choose-your-microphone-and-speaker), [Choose where calls ring](alerts-and-sounds.md#choose-where-calls-ring), [Run the diagnostic tests](diagnostics.md#run-the-diagnostic-tests).

## Save a pair of devices {#save-a-pair-of-devices}

A pair saves a microphone and a speaker together, such as your office headset. When its devices are connected, Voxbi uses the first pair in the list that is on, marked **Active**.

1. In the top bar, select **Settings** (the gear icon), then **Audio and devices**.
2. Under **Device pairs**, select **Create pair**. The **New pair** form opens.
3. Optional: In **Pair name (optional)**, type a name, such as `Desk headset`.
4. Select the devices in **Microphone** and **Speaker**.
5. Select **Create pair**. The new pair is on and goes to the end of the list.

Related: [Change or turn off a pair](#change-or-turn-off-a-pair), [Choose your microphone and speaker](#choose-your-microphone-and-speaker).

## Change or turn off a pair

While a pair is active, the top of **Devices** shows its name, or its devices, next to **Disable pairs**, and the device lists are hidden.

1. In the top bar, select **Settings** (the gear icon), then **Audio and devices**.
2. Under **Device pairs**, find the pair and do what the table says.

| To | Do this |
|---|---|
| Turn a pair off or on | Select the switch (1) at the right of its row. The switch is grayed out while a device of the pair is unplugged. |
| Change a pair | Select the pencil icon (2), change the fields, then select **Save pair**. |
| Delete a pair | Select the trash can icon (3), then **Delete**. |
| Put a pair first | Drag its row by an empty spot to the top of the list. |
| Choose devices by hand again | At the top of **Devices**, select **Disable pairs**. It turns off every pair. |

![Device pairs with Desk headset Active: switch (1), pencil icon (2) and trash can icon (3) on the right of the row, and Create pair below it.](images/audio-and-devices-pair-row.svg)

Related: [Save a pair of devices](#save-a-pair-of-devices), [Choose your microphone and speaker](#choose-your-microphone-and-speaker).

## Control calls from a headset

1. In the top bar, select **Settings** (the gear icon), then **Audio and devices**.
2. Connect your headset by USB, or a Bluetooth headset by its USB dongle.
3. In a browser, under **Headset and microphone**, select **Connect headset**, then your headset and the connect button in the window that opens.
4. In the Mac app, turn on the switch at the right of **Headset call control**.
5. Check that your headset's name shows with a **Connected** badge.

Your headset's buttons then work as the table shows. To stop, turn off the switch.

| Button | What it does |
|---|---|
| Call | Answers a ringing call. Otherwise ends your call, if you have only one. |
| Mute | Turns mute on or off for your call. |
| Reject, on a Jabra headset in a browser | Declines a ringing call. |

Related: [The headset buttons do nothing](#the-headset-buttons-do-nothing), [Hold, mute and end a call](../main-interface/answer-and-manage-calls.md#hold-mute-and-end-a-call).

## Choose how Voxbi reacts when another app uses your microphone

When an app such as Zoom uses your microphone, the desktop app asks whether to set your status to in a call:

![The question Voxbi shows when Zoom uses the microphone, with the buttons Yes, Yes, always and Never](images/advanced-mic-prompt.svg)

The question appears in the Voxbi window, or in its own small window while Voxbi is closed. Select an answer:

| Answer | What Voxbi does |
|---|---|
| **Yes** | Shows you as **On a call** to colleagues this time. Asks again the next time this app uses the microphone. |
| **Yes, always** | Saves **Always set in a call** for this app, and shows you as on a call whenever it uses the microphone. |
| **Never** | Saves **Never ask** for this app. Stops asking and never shows you as on a call for it. |
| Close the question | Asks again the next time this app starts using the microphone. |

Related: [Reset a saved microphone answer](#reset-a-saved-microphone-answer), [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status), [Microphone](../getting-started/permissions.md#microphone).

## Reset a saved microphone answer

1. In the top bar, select **Settings** (the gear icon), then **Audio and devices**.
2. Under **Headset and microphone**, find the app in **Microphone detection**. The row appears after your first **Yes, always** or **Never**.
3. Select **Reset** (the X icon) at the right of the app's row. The app leaves the list.
4. Start a new call in that app. Within 10 seconds, Voxbi asks again.

Related: [Choose how Voxbi reacts when another app uses your microphone](#choose-how-voxbi-reacts-when-another-app-uses-your-microphone), [Voxbi never asks about an app](#voxbi-never-asks-about-an-app).

## Turn off microphone cleanup when your voice cuts out

1. In the top bar, select **Settings** (the gear icon), then **Audio and devices**.
2. Under **Headset and microphone**, at **Voice cutting out or muffled?**, select **Open diagnostics**. This row shows only in the Mac app and in Safari.
3. In **Diagnostics**, turn on **Force raw microphone capture**.

Related: [Turn on raw microphone capture](diagnostics.md#set-microphone-processing), [Callers hear an echo](#callers-hear-an-echo).

## Troubleshooting

### Audio and devices is missing from Settings {#audio-is-missing-from-settings}

Your account is not set up for calls. Ask your administrator to turn on calls for you.

### A microphone or speaker is missing from the list

Voxbi does not see the device, or it has no access to your microphone.

1. Connect the device, then return to the Voxbi window. The lists refresh.
2. If both lists show only **Default**, allow microphone access. See [Microphone](../getting-started/permissions.md#microphone).

### Callers cannot hear you

1. In **Settings** > **Audio and devices**, check that the **Microphone** list is set to the microphone you speak into.
2. Select **Test microphone** and speak. If the bar below **Microphone** does not move, select another microphone.

### You cannot hear the caller

1. In **Settings** > **Audio and devices**, select **Test speakers**.
2. If you hear nothing, select another entry in the **Speakers** list while the test runs. The test moves to that device.
3. When you hear your ringtone, select **Stop test**. Calls use that speaker at once.

### Callers hear an echo

1. Use a headset instead of your laptop speakers.
2. If **Force raw microphone capture** is on in **Diagnostics**, turn it off.

### The headset buttons do nothing

1. In **Settings** > **Audio and devices**, check that the **Headset call control** switch is on and your headset shows **Connected**. If not, select **Connect headset**.
2. Connect a Bluetooth headset through its USB dongle.
3. Turn off call control in Jabra Direct, Teams or Zoom.
4. If a message replaces the switch, open Voxbi in Chrome or Edge.

### Voxbi never asks about an app

Only the desktop app asks, and never about Voxbi itself.

If the app is listed under **Microphone detection**, select **Reset** (the X icon) at the right of its row to be asked again.
