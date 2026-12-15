---
title: Take queue calls
manual: voxbi-desktop
section: queues
roles: [queue agent]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [queue, queue call, call queue, queue agent, take queue calls, stop queue calls, Via]
legal: []
locale: en
---

## Choose a status that takes queue calls

A queue holds callers in line and rings the colleagues who are its members. Your administrator can set a queue to ring you only while you have one of the statuses they chose.

1. In the sidebar, select **Queues**, marked **Beta**. On your queue's card, read **Statuses that ring**. It reads **Any status** when your administrator chose none.
2. In the status changer at the bottom of the sidebar, select one of those statuses.
3. If a row of sub-status buttons opens, select one your administrator named. If they named none, any one works.
4. Check that the bottom of the sidebar shows your new status.

On the **Queues** page, **Agents** on the card then no longer lists you under **Unavailable**. If no queue call comes, see [You get no queue calls](#you-get-no-queue-calls).

To stop taking queue calls, select a status that is not under **Statuses that ring**. The queue then skips you, and **Agents** lists you under **Unavailable**.

Related: [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status), [Choose a sub-status](../main-interface/status-and-do-not-disturb.md#choose-a-sub-status), [You get queue calls in every status](#you-get-queue-calls-in-every-status).

## Answer a queue call

The **Via** line under the caller's name can name the way a call reached you. Ask your administrator once which Via names stand for your queues.

1. On the ringing call card, find that line. It starts with a route icon and **Via**.
2. Optional: Match the name after **Via** to those names to see which queue the call came from.
3. Select **Answer**. The card keeps the Via line and starts a call clock.

A queue call can also ring your deskphone or other devices, and the one you answer first takes it.

Related: [Answer or reject an incoming call](../main-interface/answer-and-manage-calls.md#answer-or-reject-an-incoming-call), [Hold, mute and end a call](../main-interface/answer-and-manage-calls.md#hold-mute-and-end-a-call), [The call card shows no Via line](#the-call-card-shows-no-via-line), [A queue call stops ringing before you answer](#a-queue-call-stops-ringing-before-you-answer).

## Troubleshooting

### You get no queue calls

1. Check that your status is one under **Statuses that ring** on the queue's card on the **Queues** page.
2. Turn off do not disturb. For how, see [Turn do not disturb on or off](../main-interface/status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off).
3. Turn off any Always forward: it sends queue calls to its target instead of you. For how, see [Turn a forward off or on](../settings/call-routing.md#turn-a-forward-off-or-on).
4. If you still get no queue calls, ask your administrator to check that you are a member of the queue.

### You get queue calls in every status

The queue's card reads **Any status** under **Statuses that ring**, because your administrator has chosen no statuses for this queue. Ask your administrator to choose some, or to take you out of the queue.

### The call card shows no Via line

Your administrator has set no Via name for the way this call reached you. Ask your administrator to set Via names for your queues.

### A queue call stops ringing before you answer

Another agent answered, the caller hung up, or your ring time (the seconds the queue rings you each time) ran out. If calls often stop before you can answer, ask your administrator for a longer ring time.
