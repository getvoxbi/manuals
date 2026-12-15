---
title: Answer and manage calls
manual: voxbi-desktop
section: main-interface
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [answer a call, reject a call, decline a call, put a call on hold, mute, hang up, second call, call waiting, deskphone, pick up a colleague's call, take over a call, keypad tones, share screen, call quality, cannot hear]
legal: []
locale: en
---

## Answer or reject an incoming call

On a ringing card, find **Answer** (1), the deskphone button (2) and **Reject** (3).

![A ringing call card with Answer (1), the deskphone button (2) and Reject (3)](images/answer-and-manage-calls-incoming-card.svg)

1. Find the card marked **Incoming call**, on the right of the window.
2. Select **Answer** (1) to talk in Voxbi, and the card turns to **Connected**. Or select **Reject** (3): the call stops ringing in this app, but your deskphone and other Voxbi apps keep ringing.

The deskphone button (2) is there only when your deskphone is online.

To pick up a call ringing at a colleague's phone, use the number field at the top of the sidebar, on the left. Type `*` and their extension, for example `*102`, and press Enter. If Voxbi says you cannot pick up calls for that extension, ask your administrator.

A card marked **Calling** appears, then turns to **Connected**. It shows the caller's name, or `*102` when Voxbi cannot tell who is calling. If nothing rings at their phone anymore, `*102` calls your colleague.

Related: [Control a call on your deskphone](#control-a-call-on-your-deskphone), [Respond to a missed-call notification](notifications-and-desktop-app.md#respond-to-a-missed-call-notification), [Set keyboard shortcuts](notifications-and-desktop-app.md#set-keyboard-shortcuts).

## Hold, mute and end a call

Once a call connects, its card reads **Connected**. On it, find the microphone button (1), the keypad button (2), the quality icon (3) and the gear button (4).

![A connected call card with the microphone button (1), the keypad button (2), the quality icon (3) and the gear button (4)](images/answer-and-manage-calls-connected-card.svg)

- To pause the call, select **Hold**. The card turns to **On hold**, and your microphone and sound are cut until you select **Resume**.
- To stop the other person hearing you, select the microphone button (1). Its microphone icon is now crossed out. Select it again to talk. A muted call stays muted after you resume it.
- To end the call, select **Hang up**.

Related: [Handle several calls at once](#handle-several-calls-at-once), [Transfer a call now](transfer-a-call.md#transfer-a-call-now).

## Handle several calls at once

1. When a second call rings, select **Answer** on its card. The card of your first call turns to **On hold**.
2. To switch back, select **Resume** on the card marked **On hold**. The other call goes on hold, so you talk to one person at a time.
3. When you are done with a call, select **Hang up** on its card.

After you hang up the second call, the first call resumes by itself. If several calls are on hold, or a new call is ringing, nothing resumes: select **Resume** on the call you want.

Related: [Merge all your calls](conference-calls.md#merge-all-your-calls), [A second call does not ring while you are on a call](#a-second-call-does-not-ring-while-you-are-on-a-call).

## Send keypad tones during a call

Use this to answer a phone menu, such as "press 1 for sales".

1. On the card of the connected call, select the keypad button (2).
2. Select the keys on the keypad that opens on the card. Each digit you press appears in the field above the keys.

The sidebar keypad also sends tones. Typing digits on your computer keyboard sends nothing to the call.

Related: [Use the keypad](make-calls.md#use-the-keypad).

## Choose the microphone and speaker for a call

1. On the card of the connected call, select the gear button (4).
2. In **Microphone** and **Speaker**, select the devices to use. The call switches to them at once.

To change how loud the other person sounds, select the speaker button, right of the microphone button (1), and move the slider. The slider sets one volume for all your calls.

Related: [Choose your microphone and speaker](../settings/audio-and-devices.md#choose-your-microphone-and-speaker), [Save a pair of devices](../settings/audio-and-devices.md#save-a-pair-of-devices), [Test your microphone and speakers](../settings/audio-and-devices.md#test-your-microphone-and-speakers).

## Control a call on your deskphone

Voxbi offers your deskphone on a ringing card only when the phone is online.

1. On the ringing card, select the deskphone button (2), between **Answer** and **Reject**. With several deskphones online, select the phone in the list that opens.
2. Talk on the deskphone. It answers the call by itself.
3. On the new card that replaces the ringing one, select what you need. Its top names the phone, or reads **Call from another device**.

   | Button | What it does |
   |---|---|
   | **Get call** | Moves the call into Voxbi, once the phone has answered. |
   | **Hang up** | Ends the call on every device. |
   | **Dismiss** | Hides the card. The call goes on at the phone. |

`###` does the same as **Get call**, even after **Dismiss**: type it in the number field at the top of the sidebar and press Enter.

A card marked **Calling** shows the other person's name, then turns to **Connected**. The card of the other device disappears. With calls on several devices, select **Get call** on the card you want instead.

Related: [Answer or reject an incoming call](#answer-or-reject-an-incoming-call), [The deskphone button is missing, or Get call is grayed out](#the-deskphone-button-is-missing-or-get-call-is-grayed-out).

## Share your camera or screen

This works on connected calls with a colleague, not with outside numbers. The camera button and the screen button are the first two in the row of buttons on the card.

1. To turn your camera on, select the camera button. The card shows the video.
2. To show your screen, select the screen button, then choose the screen or window to show. A **Screen share** badge appears below the caller's name, and the screen button fills with color.
3. To stop, select the same button again.

The camera icon at the right end of the card's top bar does something else. It moves the call to a Voxbi room, a video meeting.

For Voxbi to use your camera and screen, your computer must allow it. See [Permissions](../getting-started/permissions.md).

Related: [Move a call to a Voxbi room](conference-calls.md#move-a-call-to-a-voxbi-room).

## Read caller details and call quality

- **Show details** opens what Voxbi knows about the caller. Select **Hide details** to close it.
- To add a number you do not know yet to your contacts, select the person icon with a plus. It is in the card's top bar, left of the quality icon (3).
- A line that starts with **Via** names the shared team number or the colleague the call came through.
- To check the sound, point to the quality icon (3), three small bars, and wait a moment. A note next to it reads good, degraded or poor call quality.

If the label **Poor connection** or **No audio from the other side** stays below the timer on the card, hang up and call back.

## Troubleshooting

### The other person cannot hear you

1. On the card, look at the microphone button (1). If its microphone icon is crossed out, select it.
2. Select the gear button (4) and, in **Microphone**, choose the microphone you speak into.
3. If the other person still cannot hear you, look for the **Microphone access is blocked** banner under the top bar. See [Microphone](../getting-started/permissions.md#microphone).

### You cannot hear the other person

1. Select the speaker button, right of the microphone button (1). If the slider is at 0, move it up.
2. Select the gear button (4) and, in **Speaker**, choose the speaker or headset you listen on.

### A second call does not ring while you are on a call

Your account takes one call at a time, so the phone system treats you as busy. Ask your administrator to allow you several calls at the same time.

### The deskphone button is missing, or Get call is grayed out

Voxbi sees your deskphone as offline, or the phone has not answered the call yet.

1. Check that your deskphone is on and connected.
2. To see what Voxbi sees, select the arrow right of the deskphone icon, at the left end of the window's top bar. In the **Deskphones** list, an offline phone has a red dot and reads Never seen or Last seen.
3. If your phone stays offline, or there is no arrow, ask your administrator.
