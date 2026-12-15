---
title: Diagnostics
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [diagnostics, test your connection, no sound on calls, other side cannot hear me, one-way audio, copy report, run tests, services status]
legal: []
locale: en
---

## Run the diagnostic tests

Do this when a call has no sound, or before you contact your administrator.

1. End any call first: a call stops the tests.
2. Select the gear icon at the right end of the top bar, then **Diagnostics** near the bottom left of the Settings window.
3. Select **Run tests**, the filled button at the top right.
4. If Voxbi asks for access to your microphone, allow it.
5. Wait until the headline reads **Everything checks out** or **Something needs attention**.
6. Select **Test call**, the last tile under **Call checks**, then **Place test call** in its details. **Looks good** means audio came back to you; otherwise, or after **Something needs attention**, see [Fix a problem the tests found](#fix-a-problem-the-tests-found).

The test call opens no window and you hear nothing, but it appears in your call history. It needs **SIP registration**, the tile that checks that Voxbi is connected to the phone system.

If you see no **Run tests**, your account does not make calls, for example a time-tracking-only account. You can still check [the status of Voxbi services](#check-the-status-of-voxbi-services).

Related: [Read the results](#read-the-results), [Microphone](../getting-started/permissions.md#microphone).

## Read the results

After a run, each tested tile reads **Looks good**, **Slow** or **Failed**. **Test call** stays **Ready to check** until you place one.

The headline (1) gives the verdict. Select a tile (2) to read what happened and why it matters. Slow and failed tiles are listed again under **Needs attention** (3).

![Diagnostics after a run: the verdict, a slow STUN reachability tile and the Needs attention list, numbered 1 to 3](images/diagnostics-orient.svg)

**STUN reachability** checks the server that helps call audio find its way through your router.

**Last call** rates the audio of your most recent call on this device as **Good**, **Degraded**, **Poor** or **Not rated**.

Related: [Fix a problem the tests found](#fix-a-problem-the-tests-found), [Open the details of a call](../history/open-a-call.md#open-the-details-of-a-call), [Read caller details and call quality](../main-interface/answer-and-manage-calls.md#read-caller-details-and-call-quality).

## Fix a problem the tests found

Select the tile that reads **Slow** or **Failed**. Its details may show a button for the fix, here **Place test call** (1).

![A slow STUN reachability tile with its details open and the Place test call button, numbered 1](images/diagnostics-tile-popover.svg)

If the details show a sentence with an info icon below **Why it matters**, select the icon and read **How to fix it**. Then follow the row for that tile:

| Tile | What to do |
|---|---|
| **Network quality** (**Failed**) or **SIP registration** | If the details show **Reconnect**, select it. The result shows under the button. If the tile says the phone system rejected the login, sign out and sign in again. If it says your line setup is missing, tell your administrator. |
| **Network quality** (**Slow**) | Calls take longer to connect. There is no fix button; select **Run again**. |
| **STUN reachability** | If the details show **Place test call** (**Test again** if you placed one), select it. If **Test call** does not read **Looks good**, select **Use Google's STUN server** under **What you can do**, below **Needs attention**. |
| **Microphone** | If access is blocked and the tile's details show **Open system settings**, select it and allow Voxbi. Without that button, follow [Microphone](../getting-started/permissions.md#microphone). If no microphone was found, connect one. Then select **Test audio** in the details. |
| **Speakers** | Connect a speaker or headset, then select **Audio settings** in the tile's details and choose it. |

**Use Google's STUN server** swaps Voxbi's STUN server for Google's public one, from your next call. To switch back, select **Use our server**, below the **Call checks** tiles.

After a fix, select **Run again**. If the problem stays, send a report to your administrator.

Related: [Copy a report for your administrator](#copy-a-report-for-support), [Sign out](../getting-started/sign-in.md#sign-out).

## Copy a report for your administrator {#copy-a-report-for-support}

The report holds the results on your screen, the number of your last call and the app's latest error and call connection messages.

1. Select the gear icon at the right end of the top bar, then **Diagnostics**.
2. Select **Run tests** or **Run again** and wait until it finishes. If you see neither, go to step 3.
3. Select **Copy report** at the top right. The button reads **Copied**.
4. Paste it into an email or chat to your administrator.

Related: [Run the diagnostic tests](#run-the-diagnostic-tests).

## Check the status of Voxbi services

Use this when contacts, call history, colleague statuses or your forwards do not load.

1. Select the gear icon at the right end of the top bar, then **Diagnostics**.
2. Scroll to **Services**.
3. Find the tile for what does not load:

   | Tile | Covers |
   |---|---|
   | **Signalling** | Conference invites and instant status updates |
   | **Authentication** | Your session with the Voxbi servers |
   | **HPP** | High Performance Poller for your account, contacts, extensions, preferences and colleague statuses |
   | **Cockpit** | Phone system management: your status, do not disturb and call forwarding |
   | **CDRS** | Call Detail Records Service for your call history and recordings |
   | **Tempus** | Time tracking, absences and schedules on the [Calendar](../calendar/view-your-calendar.md), [Attendance](../attendance/timepoints-and-corrections.md) and [Management](../management/team.md) pages, with **Tempus version** set to `v2`. Shows only if your account uses Tempus. |
   | **Integrations** | Sign-in with Microsoft, a code or a URL; opening Cockpit |

4. If the tile reads **Unreachable**, **Disconnected** or **Failed**, select it to read what stops working. **Connected** and **Reachable** mean it works.
5. Stay on Diagnostics for 1 minute: the tiles check again at least every 30 seconds. If the tile still reads one of those, or reads **Not configured**, tell your administrator.

Related: [Copy a report for your administrator](#copy-a-report-for-support).

## Open diagnostics from the header alert

When Voxbi's daily network check or your last call shows an audio problem, an icon appears in the top bar. Look for the icon (1) right of the do not disturb button.

![The header alert icon in the top bar, next to do not disturb, numbered 1](images/diagnostics-alert-locate.svg)

1. Move the pointer over the icon and read what Voxbi found.
2. Select the icon. The Settings window opens on **Diagnostics**, and the icon goes away.
3. Select **Run tests** to check again.

Related: [Fix a problem the tests found](#fix-a-problem-the-tests-found), [Read connection and call quality notices](../main-interface/notifications-and-desktop-app.md#read-connection-and-call-quality-notices).

## Troubleshooting

### Run tests does nothing, or the tests stop on their own

A call is in progress, or a call started during the tests. Voxbi shows no message.

1. End the call.
2. Select **Run tests** again.

### Customers cannot hear you, but every test looks good

**Run tests** places no call, and **Test call** checks that audio comes back to you, not that your microphone picks up your voice.

1. Select **Test call**, then **Place test call** (**Test again** if you placed one).
2. If it reads **Looks good**, select the **Microphone** tile, then **Test audio**, and speak: its input level moves.
3. If the problem stays, select **Copy report** and send the report to your administrator.
