---
title: Search and the Voxbi assistant
manual: voxbi-desktop
section: main-interface
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [search, find a colleague, keyboard shortcut Ctrl K, command palette, assistant, AI chat, web search, delete a chat]
legal: []
locale: en
---

## Search for a colleague, contact or call

1. In the middle of the top bar, select the search box, or press Ctrl+K (⌘K on a Mac).
2. Type at least 2 characters of a name or number.
3. Optional: To show only one group of results, select its button above the results. Colleagues are under **Extensions**, contacts under **Contacts** and calls under **History**, each shown only when it has results.
4. Select a result, or press Enter to open the first one. A call opens its details, and a colleague or contact opens a menu with **Call** and **Copy number**.

After **Call**, a call card marked **Calling** appears in the Calls panel at the top right of the app. With deskphone calls on (the deskphone button with an arrow, at the left end of the top bar), your deskphone dials instead.

Check the results: your text (1), the buttons that filter the groups (2), and a colleague's row under Extensions, which opens the menu (3).

![Search for reuter: the search box, the Extensions and History filter buttons, and Tom Reuter's row, numbered 1 to 3](images/search-and-assistant-search-results.svg)

To clear the search, press Escape.

Related: [Dial a number](make-calls.md#dial-a-number), [Call a colleague](../voxbi/colleague-actions.md#call-a-colleague), [Search your contacts](../contacts/find-contacts.md#search-your-contacts), [Open the details of a call](../history/open-a-call.md#open-the-details-of-a-call).

## Open a page, a setting or an action from search

1. In the top bar, select the search box, or press Ctrl+K (⌘K on a Mac).
2. Type what you want, for example `holiday`, `dark mode` or `forward`.
3. Select a row under **Actions**, **Settings** or **Pages**. A page opens, a setting opens highlighted in Settings, and an action runs or opens its form, such as the time-off form (**Request absence**).

**Toggle do not disturb** runs at once, without asking. Check the first round icon at the left of the top bar: it is red while do not disturb is on. It is a moon on a Mac and a circle with a line elsewhere.

Related: [Turn do not disturb on or off](status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off), [Ask for time off](../calendar/request-time-off.md#ask-for-time-off), [A page or setting is missing from the results](#a-page-or-setting-is-missing-from-the-results).

## Open the Voxbi assistant

The assistant is an experimental AI chat. Its answers can be wrong, and your messages go to the Voxbi AI service to get a reply.

1. At the right of the top bar, find the sparkle button, left of the gear icon at the far right.
2. If that button is missing, select the gear icon, then **Experimental** (a flask icon) in the Settings window's list, and turn on **Voxbi assistant chat**. No such switch means the assistant is not available for your account.
3. Select the sparkle button. The assistant window opens over the app, at the bottom right.

Drag the header or an edge to move or resize the window. To close it, select the X at its top right, press Escape while the cursor is in it, or select the sparkle button again.

Related: [Ask the assistant a question](#ask-the-assistant-a-question), [Manage your assistant chats](#manage-your-assistant-chats).

## Ask the assistant a question

1. In the message box at the bottom of the window, type your question. For a new line, press Shift+Enter.
2. Optional: For recent information from the web, select **Web search** (a globe icon) under the message box. It is filled while on, in this chat only; a new chat starts with it off.
3. Press Enter to send.
4. Optional: To end an answer early, select the square button at the right of the message box.
5. Under the answer, select **Copy** or **Regenerate**. To change your last question, point to it and select **Edit**.

You can also ask the assistant to act, for example `Call Tom Reuter`, `Show my missed calls` or `Create a contact`. Type `What can you do?` for the full list. It cannot control a call in progress: use the call card in the Calls panel (top right of the app) for that.

The assistant asks before it calls: nothing dials until you select Call on the card (2), which then reads **Called**. Web search is at (1), and your chats are on the left.

![The assistant window: the chat list on the left, a chat asking to call Tom Reuter, Web search (1) and the card's Call button (2)](images/search-and-assistant-assistant-window.svg)

A contact is saved only when you select **Save contact**. Do not disturb, the status colleagues see, and the theme change at once: select **Undo** on the card to change them back.

Related: [Dial a number](make-calls.md#dial-a-number), [Turn do not disturb on or off](status-and-do-not-disturb.md#turn-do-not-disturb-on-or-off), [Change the theme](../settings/appearance.md#change-the-theme).

## Ask the assistant about a call

1. Open the details of a call, for example by selecting it under **History** in search.
2. Select **Ask the assistant**. A new chat opens with the call attached.
3. Select a suggestion, for example **Summarize this call**, or type your own question.

Select **Show** on the card at the top of the chat to read the attached call. To leave it out, select the X on the card.

To ask about text in a call's details or a contact, highlight it, then select the **Ask the assistant** bubble above it.

No Ask the assistant button in the call details? Ask your administrator to turn on "Access own call recordings and transcriptions" for your user.

Related: [Open the details of a call](../history/open-a-call.md#open-the-details-of-a-call), [Read the AI summary of a call](../history/open-a-call.md#read-the-ai-summary-of-a-call).

## Manage your assistant chats

If the chat list is hidden, select the panel button at the top left of the window.

- To start a chat, select **New chat**.
- To find a chat, type in the search field at the top of the chat list. It looks in titles and messages.
- To pin, rename, copy or download a chat, right-click it, then select **Pin chat**, **Rename chat**, **Copy conversation** or **Download as Markdown** (a text file).
- To delete a chat, right-click it and select **Delete chat**, then select **Delete chat** again to confirm. You cannot undo this.

> [!WARNING]
> Chats are saved on this computer only, not in your account. Signing out deletes them.

Related: [Open the Voxbi assistant](#open-the-voxbi-assistant), [Ask the assistant a question](#ask-the-assistant-a-question).

## Troubleshooting

### A call is not in the search results

Search lists at most 50 calls. After you sign in, Voxbi Desktop also needs time to load your older calls.

1. Type more of the name, or the number.
2. If the call is still missing, wait 1 minute, then search again.

### The assistant could not reply

The line under the message says why.

1. If it asks you to wait or check your connection, do that, then select **Try again**.
2. If it asks you to sign out and in again, first save the chats you need with **Download as Markdown**. Then sign out and sign in.

### An old assistant chat is gone

Voxbi Desktop keeps only your 50 most recent chats, pinned or not. It deletes older ones without warning, and you cannot get them back. To keep a chat, right-click it and select **Download as Markdown**.

### A page or setting is missing from the results

Search lists only what your account and this device can use. If **Dashboard** is missing, select the gear icon, then **Experimental**, and turn on **Dashboard**. For other missing pages, ask your administrator.

Related: [Open a page, a setting or an action from search](#open-a-page-a-setting-or-an-action-from-search).
