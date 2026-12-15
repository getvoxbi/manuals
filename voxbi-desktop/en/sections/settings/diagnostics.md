---
title: Diagnostics
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [diagnostics, test your connection, no sound on calls, other side cannot hear me, one-way audio, copy report, run tests, services status, test call, raw microphone capture, voice cuts out, muffled voice]
legal: []
locale: en
---

## Run the diagnostic tests

1. End any call first: a call stops the tests.
2. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Diagnostics**.
3. Select **Run tests**, the filled button at the top right. If Voxbi asks for access to your microphone, allow it.
4. Wait until the headline reads **Everything checks out** or **Something needs attention** (1).
5. Select **Test call**, the last tile under **Call checks**, then **Place test call** in its details. The call is silent and shows in your call history.
6. If **Test call** does not read **Looks good**, or the headline reads **Something needs attention**, see [Fix a problem the tests found](#fix-a-problem-the-tests-found).

If you see no **Run tests**, your account does not make calls. You can still check [the status of Voxbi services](#check-the-status-of-voxbi-services).

Related: [Read the results](#read-the-results), [Microphone](../getting-started/permissions.md#microphone).

## Read the results

After a run, each tested tile reads **Looks good**, **Slow** (2) or **Failed**. **Test call** stays **Ready to check** until you place one.

Select a tile to read what happened. Slow and failed tiles are also listed under **Needs attention** (3).

**Call audio route** (2) checks the server that lets call audio cross your router.

**Last call** rates your most recent call on this device as **Good**, **Degraded**, **Poor** or **Not rated**. Select **Call detail** on that row to open the call.

![Settings > Diagnostics after a run: Something needs attention (1), Call checks with Call audio route reading Slow (2) and Needs attention (3).](images/diagnostics-results.svg)

Related: [Fix a problem the tests found](#fix-a-problem-the-tests-found), [Open the details of a call](../history/open-a-call.md#open-the-details-of-a-call), [Read caller details and call quality](../main-interface/answer-and-manage-calls.md#read-caller-details-and-call-quality).

## Fix a problem the tests found

Select the tile that reads **Slow** or **Failed**. If its details show a sentence with an info icon, select the icon and read **How to fix it**. Then follow the row for that tile:

| Tile | What to do |
|---|---|
| **Network quality** (**Failed**) or **SIP registration** | If the details show **Reconnect**, select it. The result shows under the button. If the tile says the phone system rejected the login, sign out and sign in again. If it says your line setup is missing, tell your administrator. |
| **Network quality** (**Slow**) | Calls take longer to connect. There is no fix button; select **Run again**. |
| **Call audio route** | If the details show **Place test call** (1) (**Test again** if you placed one), select it. If **Test call** does not read **Looks good**, select **Use Google's STUN server** under **What you can do**, below **Needs attention**. |
| **Microphone** | If access is blocked and the tile's details show **Open system settings**, select it and allow Voxbi. Without that button, follow [Microphone](../getting-started/permissions.md#microphone). If no microphone was found, connect one. Then select **Test audio** in the details. |
| **Speakers** | Connect a speaker or headset, then select **Audio settings** in the tile's details and choose it. |

**Use Google's STUN server** swaps Voxbi's STUN server for Google's public one, from your next call. To switch back, select **Use our server**, below the **Call checks** tiles. After a fix, select **Run again**.

![The Call audio route tile reading Slow with its details open, showing Why it matters, the server address and Place test call (1).](images/diagnostics-tile-details.svg)

Related: [Copy a report for your administrator](#copy-a-report-for-support), [Sign out](../getting-started/sign-in.md#sign-out).

## Copy a report for your administrator {#copy-a-report-for-support}

The report holds the results on your screen, the number of your last call and the app's latest error and call connection messages.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Diagnostics**.
2. Select **Run tests** or **Run again** and wait until it finishes. If you see neither, go to step 3.
3. Select **Copy report** at the top right. The button reads **Copied**.
4. Paste it into an email or chat to your administrator.

Related: [Run the diagnostic tests](#run-the-diagnostic-tests).

## Check the status of Voxbi services

Use this when contacts, call history, colleague statuses or your forwards do not load.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Diagnostics**.
2. Scroll to **Services**.
3. Find the tile for what does not load:

   | Tile | Covers |
   |---|---|
   | **Signaling** | Conference invites and instant status updates |
   | **Authentication** | Your session with the Voxbi servers |
   | **Account and contacts** | Your account, contacts, extensions, preferences and colleague statuses |
   | **Status and forwarding** | Phone system management: your status, do not disturb and call forwarding |
   | **Call history** | Your call history and recordings. Shows only if your account makes calls. |
   | **Tempus** | Time tracking, absences and schedules. Shows only if your account uses time tracking. |
   | **Integrations** | Sign-in options and opening Cockpit from Voxbi |

4. If the tile reads **Unreachable**, **Disconnected** or **Failed**, select it to read what stops working. **Connected** and **Reachable** mean it works.
5. Stay on Diagnostics for 1 minute: the tiles check again at least every 30 seconds. If the tile still reads one of those, or reads **Not configured**, tell your administrator.

Related: [Copy a report for your administrator](#copy-a-report-for-support).

## Turn on raw microphone capture {#set-microphone-processing}

**Force raw microphone capture** turns off echo cancellation, noise suppression and automatic gain, for when callers say your voice cuts out or sounds muffled. It shows only on a Mac, in the Mac app or in Safari.

1. In the top bar, select **Settings** (the gear icon). In the list on the left, select **Diagnostics**.
2. In the last card, below **Services**, turn on **Force raw microphone capture**.
3. On your next call, not the current one, use a headset and ask the other person how you sound. Speakers cause an echo.
4. If your voice does not improve, turn the switch off again.

Related: [Run the diagnostic tests](#run-the-diagnostic-tests), [Choose the microphone and speaker for a call](../main-interface/answer-and-manage-calls.md#choose-the-microphone-and-speaker-for-a-call).

## Troubleshooting

### Run tests does nothing, or the tests stop on their own

A call is in progress, or a call started during the tests. Voxbi shows no message.

1. End the call.
2. Select **Run tests** again.

### Customers cannot hear you, but every test looks good

**Run tests** places no call, and **Test call** checks that audio comes back to you, not that your microphone picks up your voice.

1. Select **Test call**, then **Place test call** (**Test again** if you placed one).
2. If it reads **Looks good**, select the **Microphone** tile, then **Test audio** and **Test microphone**, and speak: its input level moves.
3. On a Mac, if they hear your voice cut out, turn on [raw microphone capture](#set-microphone-processing).
4. If the problem stays, select **Copy report** and send the report to your administrator.
