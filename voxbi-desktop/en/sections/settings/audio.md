---
title: Audio
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [microphone, speaker, headset, audio devices, ringing volume, ringtone on laptop speakers, Bluetooth headset, echo]
legal: []
locale: en
---

## Choose your microphone and speaker

1. Select the gear icon at the right end of the top bar. The Settings window opens.
2. In the list on the left, select **Audio** (the headset icon).
3. In **Audio devices**, select your headset or microphone in the **Microphone** list.
4. In the **Speakers** list, select where you want to hear your calls.

Your choice applies at once, also to a call in progress. **Default** uses the device set in your computer's sound settings.

To find your headset in a list, unplug it and plug it in again: its entry leaves and comes back.

The test button above each list (1, 3) checks the device you pick in it (2, 4).

![The Audio devices card: Test microphone, the Microphone list, Test speakers and the Speakers list, numbered 1 to 4](images/audio-devices.svg)

Voxbi saves your choice on this computer only. If you unplug the device, calls go back to the default device. Select it again when you plug it back in, or save a pair, a microphone and speaker that Voxbi selects for you.

If the card shows **Preferred pair in use** instead of the lists, a saved pair chose your devices. See [Save a pair of devices](#save-a-pair-of-devices).

Related: [Test your microphone and speakers](#test-your-microphone-and-speakers), [Choose where calls ring](#choose-where-calls-ring), [Choose the microphone and speaker for a call](../main-interface/answer-and-manage-calls.md#choose-the-microphone-and-speaker-for-a-call), [Microphone](../getting-started/permissions.md#microphone).

## Choose where calls ring

Use this to hear calls ring on your laptop speakers while your headset is off. The ringtone then plays there only, not in your headset.

1. Select the gear icon at the right end of the top bar, then **Audio**.
2. In the **Ringing** card, below **Audio devices**, turn on **Ring on a different output**.
3. In **Ringing output**, select the device that rings.
4. Select **Test** at the right of the **Ringing output** heading, check that the ringtone plays there, then select **Stop** in its place.
5. Optional: Drag the **Ringing volume** slider. To hear the level, hold the pointer down on it.

When you answer, the call plays on the speaker you chose for calls.

Related: [Calls ring on the wrong device](#calls-ring-on-the-wrong-device), [Change how incoming calls sound](phone.md#change-how-incoming-calls-sound).

## Test your microphone and speakers

1. Select the gear icon at the right end of the top bar, then **Audio**.
2. Put on your headset or lower your speaker volume: the speaker test plays at full volume.
3. Select **Test microphone** and speak. A bar below the **Microphone** list moves as you talk, and you hear yourself.
4. Select **Stop test**, which replaced **Test microphone**.
5. Select **Test speakers**. Your ringtone plays until you select **Stop test**.

Related: [Choose your microphone and speaker](#choose-your-microphone-and-speaker), [Change how incoming calls sound](phone.md#change-how-incoming-calls-sound), [Run the diagnostic tests](diagnostics.md#run-the-diagnostic-tests).

## Save a pair of devices

A pair saves a microphone and a speaker together, such as your office headset. When you plug in its devices, Voxbi uses them for your next calls.

1. Select the gear icon at the right end of the top bar, then **Audio**.
2. Under **Device pairs**, select **Create pair**. The **New pair** form opens.
3. Optional: In **Pair name (optional)**, type a name, such as `Desk headset`.
4. Select the devices in **Microphone** and **Speaker**.
5. Select **Create pair**.

The new pair is on and goes to the end of the list. Voxbi uses the first pair that is on and has both devices connected, marked **Active**.

To reorder pairs, drag a card by an empty spot.

The **Enable** switch (1) turns a pair on or off. It is grayed out while a device of the pair is unplugged.

To change a pair, select the pencil icon (2), then **Save pair**. To delete it, select the trash can icon (3), then **Delete**.

![A saved pair with its Active badge, its Enable switch, the pencil icon and the trash can icon, numbered 1 to 3](images/audio-pair-card.svg)

To choose devices by hand again, select **Disable pairs** in the **Preferred pair in use** banner at the top of **Audio devices**. It turns off every pair. To use a pair again, turn its switch back on.

Related: [Choose your microphone and speaker](#choose-your-microphone-and-speaker).

## Control calls from a headset

1. Select the gear icon at the right end of the top bar, then **Audio**.
2. In the **Headset call control** card, below **Ringing**, turn on **Use headset buttons for calls**.
3. Connect your headset by USB, or a Bluetooth headset by its USB dongle. Without the dongle, its buttons do not work in Voxbi: stop here.
4. Select **Connect headset** at the right of the card. In a browser, select your headset and the connect button in the window that opens; the Mac app takes the first headset it finds.
5. Check that your headset's name shows below the switch with a **Connected** badge.

The call button answers a ringing call and ends your call. The mute button turns mute on and off. In a browser, a Jabra reject button declines a ringing call.

If Jabra Direct, Teams or Zoom also controls the headset, both apps react to every press: turn call control off in that app.

To stop, select **Forget headset**, or turn off the switch.

If a message replaces the switch, your browser cannot reach the headset. Open Voxbi in a browser the message names, or use the Mac app.

Related: [The headset buttons do nothing](#the-headset-buttons-do-nothing), [Hold, mute and end a call](../main-interface/answer-and-manage-calls.md#hold-mute-and-end-a-call).

## Set microphone processing

Voxbi removes echo and background noise from most microphones and evens out your volume. **Force raw microphone capture** turns this cleanup off, for when callers say your voice cuts out or sounds muffled. It shows only on a Mac, in the Mac app or in Safari.

1. Select the gear icon at the right end of the top bar, then **Audio**.
2. In the last card, turn on **Force raw microphone capture**.
3. On your next call, not the current one, ask the other person how you sound.

Without the cleanup, laptop speakers can cause an echo, so use a headset. If your voice does not improve, turn the setting off again.

Related: [Choose your microphone and speaker](#choose-your-microphone-and-speaker).

## Troubleshooting

### Audio is missing from Settings

Your account is not set up for calls. Ask your administrator.

### A microphone or speaker is missing from the list

Voxbi does not see the device, or it has no access to your microphone.

1. Connect the device, then return to the Voxbi window. The lists refresh.
2. If both lists show only **Default**, allow microphone access. See [Microphone](../getting-started/permissions.md#microphone).

### Callers cannot hear you

1. In the Settings window, under **Audio**, check that the **Microphone** list is set to the microphone you speak into.
2. Select **Test microphone** and speak. If the bar below the list does not move, select another microphone.

### You cannot hear the caller

1. In the Settings window, under **Audio**, select **Test speakers**.
2. If you hear nothing, select another entry in the **Speakers** list while the test runs. The test moves to that device.
3. When you hear your ringtone, select **Stop test**. Calls use that speaker at once.

### Callers hear an echo

1. Use a headset instead of your laptop speakers.
2. If **Force raw microphone capture** is on, turn it off.

### The headset buttons do nothing

1. In the Settings window, under **Audio**, check that **Use headset buttons for calls** is on and your headset shows **Connected**. If not, select **Connect headset**.
2. Connect a Bluetooth headset through its USB dongle.
3. Turn off call control in Jabra Direct, Teams or Zoom.

### Calls ring on the wrong device

The ringing device is not connected, or you chose it on another computer. Voxbi then rings on your computer's default device.

1. In the Settings window, under **Audio**, check that **Ring on a different output** is on.
2. In **Ringing output**, select the device again.
3. Select **Test** to check it.
